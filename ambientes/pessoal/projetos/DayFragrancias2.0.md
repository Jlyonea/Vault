# Projeto: DayFragrancias2.0
verificado em: 2026-12-03
## Resumo
- Objetivo: mesmo catalogo de perfumes do DayFragrancias (loja em /store, hub do vendedor com PIN em /admin, atualizacao por planilha .xlsx e fotos em /admin/catalogo), reescrito para a stack Vercel + Supabase sem servidor C#.
- Repositorio: C:/Users/automatep/source/repos/Jlyonea/DayFragrancias2.0 (remoto https://github.com/Jlyonea/DayFragrancias2.0; branch protegida: main; trabalho em feature/vercel-supabase-port)
- Projeto de origem: C:/Users/automatep/source/repos/DayFragancias (ver nota DayFragrancias.md).
## Stack
- Linguagens/frameworks: front-end Vite + React + TypeScript (SPA, react-router, Bootstrap + CSS do original) publicado na Vercel; backend Supabase Edge Functions (Deno + TypeScript).
- Banco de dados: Supabase Postgres (catalogo versionado em tabelas); fotos no Supabase Storage acessado pelo protocolo S3 (@aws-sdk/client-s3).
## Arquitetura
- Padrao: SPA estatica + funcoes serverless; regras de negocio puras em supabase/functions/_shared (testaveis), I/O separado (db.ts, s3.ts).
- Estrutura de pastas: web/ (SPA; Root Directory na Vercel; vercel.json com rewrite para index.html); supabase/config.toml; supabase/migrations (tabelas, RLS, RPCs publish_catalog/undo_catalog); supabase/functions (catalog publica, seller-auth login por PIN, catalog-admin protegida; _shared); docs/api.md (contrato da API); docs/catalogo/planilha-modelo-catalogo.xlsx.
## Testes
- Framework: Vitest (web) e deno test (functions, com node:assert).
- Convencao de nomes: descricao em ingles do comportamento (it/Deno.test "parses price with comma").
## Ferramentas locais
- Node, npm e Deno portateis em %LOCALAPPDATA%/dayfrag-tools (sem alterar o PATH): node/package/bin/node.exe, npm/package/bin/npm-cli.js, deno/deno.exe.
- Rede da maquina: so registry.npmjs.org e GitHub acessiveis (jsr.io, deno.land, esm.sh, nodejs.org bloqueados). Nas functions, usar apenas imports npm:.
## Decisoes
| Data | Decisao | Motivo |
|---|---|---|
| 2026-12-03 | Backend C# reescrito como Supabase Edge Functions (Deno) | Pedido do usuario: stack Vercel + Supabase. |
| 2026-12-03 | Front-end Vite + React + TypeScript (SPA) na Vercel, mantendo as URLs e o CSS do original | Escolha do usuario. |
| 2026-12-03 | Bucket acessado pelo protocolo S3 (chaves S3 do Supabase) | Escolha do usuario. |
| 2026-12-03 | Catalogo em tabelas Postgres versionadas (versao atual + anterior para desfazer), publicacao e desfazer em RPC transacional | Escolha do usuario (tabelas); RPC para atomicidade. |
| 2026-12-03 | RLS ligado sem policies: so as functions (service role) acessam o banco | Seguranca. |
| 2026-12-03 | Login do vendedor por PIN gera token HS256 (30 dias) guardado no localStorage e enviado como Bearer; servidor valida em toda chamada; guarda de rota no SPA nao renderiza o layout protegido sem token valido | Decisao tecnica; evita o bug de acesso pela logo do original. |
| 2026-12-03 | Limite de 5 tentativas de PIN por minuto por IP na tabela login_attempts | Functions sao stateless. |
| 2026-12-03 | Leitura de .xlsx portada a mao com fflate (sem o pacote xlsx/SheetJS do npm) | Versao do npm antiga e vulneravel. |
| 2026-12-03 | Area antiga Areas/Admin (login e-mail/senha e CRUD) nao portada | Nao estava ligada nas rotas do original. |
| 2026-12-03 | Testes: Vitest no web e deno test nas functions | Escolha do usuario. |
| 2026-12-03 | Comandos deno a partir da raiz precisam de --config supabase/functions/deno.json | Nao ha deno.json na raiz. |
| 2026-12-03 | Associacoes de fotos salvas pela RPC save_photo_links (uma transacao); resposta {message, warnings} | Atomicidade; desvio do original (mensagem unica). |
| 2026-12-03 | API aceita .csv alem de .xlsx na previa; a tela continua aceitando so .xlsx | Desvio tecnico do port. |
| 2026-12-03 | Campo de produto das fotos e um combobox proprio (input editavel + lista), nao datalist | Comportamento consistente entre navegadores. |
| 2026-12-03 | Migration com grant explicito das tabelas para service_role (20261203170000_service_role_grants.sql) | Projeto novo sem exposicao automatica de tabelas deu 42501 permission denied nas functions. |
| 2026-12-03 | Vitest grava dica de desempenho no stderr: no PowerShell 5 com 2>&1 o exit code parece 1; conferir $LASTEXITCODE | Licao aprendida. |
| 2026-12-03 | Genero Unisex (planilha "Unissex"): aparece nos catalogos Masculino e Feminino com selo "Unissex"; na fila do vendedor mantem o tema da pagina; similares aceitam unissex com qualquer genero. Migration 20261203190000_unisex_gender.sql troca o check de genero (DROP CONSTRAINT autorizado pelo usuario) | Escolha do usuario. |
