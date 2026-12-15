# NAO USAR — repositorio desativado

Este repositorio foi neutralizado em 15/12/2026 por decisao de Andre.

Ele contem uma copia antiga do backend do Appetito, **anterior as 5
correcoes de seguranca** aplicadas no nucleo oficial. Subir este codigo
contorna as tabelas fechadas, as views publicas do cardapio e as protecoes
de pedido/pagamento/tracking, e pode processar webhook em dobro.

## Onde fica o codigo oficial

- Nucleo da plataforma: `app-appetito-backend`
  (FastAPI corrigido + migrations do Supabase na main).
- `restaurants` e a fonte oficial; `tenants` esta congelado.
- Leitura publica do cardapio: views `public_*` no Supabase.

## Papel futuro deste repositorio

Somente pos-MVP, como porta publica/BFF do cardapio (slug/QR, cache,
validacao de pedido), **sem regra de negocio propria**, sem duplicar
tabela, Pix ou webhook. Ate la, permanece desativado: `main.py`,
`Dockerfile` e `docker-compose.yml` foram substituidos por stubs que
falham de proposito. O historico antigo segue no Git para consulta.
