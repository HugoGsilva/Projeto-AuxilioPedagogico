# Deploy

Dois stacks para o Portainer/Swarm, com propósitos diferentes:

| Stack | Arquivo | Para quê | Fixtures |
| --- | --- | --- | --- |
| Teste / homologação | [`deploy/portainer-stack.yml`](../deploy/portainer-stack.yml) | Demonstrar o sistema com dados descartáveis | **Sim** (usuários `seed_*`, alunos Ana Clara/Bruno, escola de exemplo) |
| **Produção (escola)** | [`deploy/portainer-stack.prod.yml`](../deploy/portainer-stack.prod.yml) | Deploy real da escola | **Não** |

## O que existe num deploy real (#76)

O sistema nasce contendo **apenas**:

- a conta "mãe" de diretora, criada via `BOOTSTRAP_DIRECTOR_*` ([#71](https://github.com/HugoGsilva/Projeto-AuxilioPedagogico/issues/71));
- as **19 perguntas padrão** do estudo de caso (seed universal, `seed-questions.ts`).

Não há usuários fictícios, alunos de exemplo nem `pdf_settings` de amostra. A diferença é o entrypoint: as perguntas e o bootstrap da diretora rodam sempre; as **fixtures de dev** (`seed-dev.ts`) só rodam quando `ALLOW_SEED=true` — e o stack de produção não define essa variável.

- A diretora cria os demais usuários por **convite** ([#68](https://github.com/HugoGsilva/Projeto-AuxilioPedagogico/issues/68)) e cadastra os alunos pela UI.
- O **nome da escola** no PDF é definido pela diretora em `/pdf-settings` (upsert idempotente do singleton). Enquanto não for configurado, o PDF usa `"Escola"` como fallback — não é preciso semear nada.

## Passo a passo (produção)

1. No Portainer, crie uma stack colando `deploy/portainer-stack.prod.yml`.
2. Substitua **todos** os placeholders `TROCAR_*`:
   - `POSTGRES_PASSWORD` e o mesmo valor no `DATABASE_URL` da `api`;
   - `BETTER_AUTH_SECRET` → `openssl rand -base64 32` (mínimo 32 caracteres);
   - o domínio `TROCAR_DOMINIO` em `BETTER_AUTH_URL`, `CORS_ORIGIN` e nas regras `Host(...)` do Traefik (api e web);
   - `BOOTSTRAP_DIRECTOR_EMAIL` / `_NAME` / `_PASSWORD` (senha forte, ≥ 8);
   - a seção `backup` — ver [`docs/backup.md`](backup.md).
   Os scripts recusam placeholders `TROCAR_*` e senhas curtas: o deploy falha de propósito se algo ficar por preencher.
3. Suba a stack. No log da `api` você deve ver, em ordem: migrations aplicadas → "Perguntas padrão do estudo de caso criadas." → "Conta de diretora criada: …".

## Checklist de validação (banco novo)

Após o primeiro deploy real, confirme:

- [ ] **Login da diretora** funciona com o e-mail/senha de `BOOTSTRAP_DIRECTOR_*`.
- [ ] Há **19 perguntas ativas** no estudo de caso (6 seções).
- [ ] **Zero usuários fictícios**: nenhum `seed_*` / `@escola.local`.
- [ ] **Zero alunos de exemplo**: nada de Ana Clara Souza ou Bruno Lima.
- [ ] O PDF gera com "Escola" no cabeçalho até a diretora configurar `/pdf-settings`.

Conferência rápida por SQL (dentro do container `postgres`):

```sh
psql -U postgres -d auxilio_pedagogico -c \
  "select (select count(*) from question where active) as perguntas_ativas,
          (select count(*) from \"user\" where id like 'seed_%') as usuarios_ficticios,
          (select count(*) from student) as alunos;"
# esperado: perguntas_ativas = 19 | usuarios_ficticios = 0 | alunos = 0
```

## Reprocessar (subir de novo)

Todos os scripts do start são idempotentes: `seed-questions` só popula com a tabela vazia; `bootstrap-director` nunca altera uma conta já existente (não troca senha por env). Trocas posteriores de senha/papel são feitas pela UI.
