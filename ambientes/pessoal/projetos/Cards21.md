# Projeto: Cards21
verificado em: 2026-12-24
## Resumo
- Objetivo: site para jogar o jogo de cartas 21 localmente (todos os jogadores no mesmo computador), com mesa verde, baralho na mesa e HUD de pontuacao.
- Repositorio: `source/repos/Cards21` (GitHub `Jlyonea/Cards21`)
## Stack
- Linguagens/frameworks: React + TypeScript com Vite (sem bibliotecas extras de estado/UI).
- Banco de dados: nenhum.
- Node.js: >= 22.18 (type stripping nativo, usado pelos testes). Nao estava instalado na maquina em 2026-12-24; o usuario instala depois.
## Arquitetura
- Padrao: logica do jogo pura (sem React) em `src/game/`; componentes visuais em `src/components/`; `App.tsx` alterna entre configuracao e mesa.
- Estrutura de pastas: `src/game/` (types, deck, game + testes), `src/components/` (SetupScreen, GameTable, Scoreboard, PlayerSeat, PlayingCard, DeckPile, RoundResult, FinalResult).
- Imports dentro de `src/game/` usam extensao `.ts` (exigido pelo Node para rodar os testes sem build).
## Testes
- Framework: Node test runner (`node:test` + `node:assert/strict`), sem dependencias; `npm test`.
- Convencao de nomes: descricao em frase, ex.: `calculateHandValue returns 10 for face cards`.
## Decisoes
| Data | Decisao | Motivo |
|---|---|---|
| 2026-12-24 | React + TypeScript com Vite | Escolha do usuario |
| 2026-12-24 | Testes da logica com Node test runner, nomes em frase | Escolha do usuario |
| 2026-12-24 | 2 a 6 jogadores; 1, 2 ou 3 baralhos; 1 a 5 partidas | Escolha do usuario / requisito |
