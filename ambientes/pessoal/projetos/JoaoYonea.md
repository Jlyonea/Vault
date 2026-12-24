# Projeto: JoaoYonea
verificado em: 2026-12-24
## Resumo
- Objetivo: portfolio pessoal (pagina unica) com servicos, projetos selecionados, experiencia e stack.
- Repositorio: Jlyonea/JoaoYonea (pasta `source\repos\JoaoYonea`); conectado ao Lovable (nao reescrever historico publicado).
## Stack
- Linguagens/frameworks: React 19 + TypeScript, TanStack Start/Router, Vite, Tailwind CSS 4, componentes shadcn/ui (Radix), Embla carousel.
- Banco de dados: nenhum.
## Arquitetura
- Padrao: pagina unica em `src/routes/index.tsx`; conteudo em `src/lib/portfolio.ts`; animacoes em `src/components/portfolio-motion.tsx`; estilos em `src/styles.css`.
- Estrutura de pastas: `src/routes`, `src/components` (`ui/` = design system), `src/lib`, `src/assets`, `src/test`.
## Testes
- Framework: Vitest + Testing Library (jsdom).
- Convencao de nomes: `describe` por area + `it` descrevendo o comportamento em frase.
## Decisoes
| Data | Decisao | Motivo |
|---|---|---|
| 2026-12-24 | Nota do projeto criada a partir do repositorio e do `AGENTS.md` do projeto | Pedido do usuario |
| 2026-12-24 | Animacoes sem biblioteca nova: CSS (transform/opacity) + IntersectionObserver (`data-reveal` / `is-revealed`) via `PageMotion` em `portfolio-motion.tsx`; parallax com CSS scroll-driven animations (`animation-timeline`, so onde houver suporte); sempre respeitando `prefers-reduced-motion` | Usuario pediu movimento suave e sem travar; agente escolheu com o aval do usuario |
| 2026-12-24 | Fundo do hero em `src/components/hero-backdrop.tsx`: brilhos radiais, grade e logos das ferramentas (SVGs do Simple Icons, licenca CC0, copiados em `src/assets/tools/`) desenhados como mascara CSS; nenhuma dependencia nova | Usuario pediu o hero menos vazio, com iluminacao e icones das ferramentas |
| 2026-12-24 | Fundo do site todo so com CSS: pseudo-elementos fixos em `.site-main` (malha de pontos + aurora que gira com a rolagem via `scroll(root)`), linha de luz e brilho por `.section-band` (`overflow-x: clip` evita rolagem lateral), grade com brilho no rodape e brilho no hover dos cards | Usuario pediu o resto do site mais bonito e dinamico, no estilo do hero |
