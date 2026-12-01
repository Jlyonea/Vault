# Projeto: DayFragrancias
verificado em: 2026-11-30
## Resumo
- Objetivo: site catalogo para vendedora autonoma de perfumes (vitrine com design caprichado + CRUD administrativo de perfumes).
- Repositorio: C:/Users/automatep/source/repos/DayFragrancias (branch protegida: main)
## Stack
- Linguagens/frameworks: C# .NET 10 LTS, ASP.NET Core MVC (Razor), HTML, CSS, JavaScript puro, Bootstrap + CSS customizado. Sem React.
- Banco de dados: SQL Server com Entity Framework Core Code First.
## Arquitetura
- Padrao: projeto unico, dividido em camadas por pastas (MVC, Application, Services, Domain, repositorio).
- Estrutura de pastas: Domain/Entities, Application/Interfaces, Application/Dtos, Services, Infrastructure (Data, Repositories, Migrations, ImageStorage), Areas/Admin, Controllers/Models/Views (vitrine).
## Testes
- Framework: NUnit.
- Convencao de nomes: a definir.
## Decisoes
| Data | Decisao | Motivo |
|---|---|---|
| 2026-11-04 | .NET 10 LTS | Suporte ate nov/2028; SDK ja instalado. |
| 2026-11-04 | Projeto unico com camadas em pastas (Services em pasta propria) | Escolha do usuario. |
| 2026-11-04 | Bootstrap + CSS customizado | Escolha do usuario. |
| 2026-11-04 | EF Core Code First + SQL Server; front com HTML/CSS/JS puro, sem React | Escolha do usuario. |
| 2026-11-04 | Autenticacao do admin: Cookie Authentication + tabela Users no SQL Server (senha com hash) | JWT nao combina com MVC renderizado no servidor; cookie e nativo, logout simples e antiforgery integrado. JWT pode ser adicionado depois so para uma API. |
| 2026-11-04 | DbContext e implementacao dos repositorios na pasta Infrastructure | Escolha do usuario. |
| 2026-11-04 | Testes com NUnit | Escolha do usuario. |
| 2026-11-04 | Notas olfativas como entidade Note + tabela de ligacao PerfumeNotes (Layer: Top/Heart/Base) | Evita duplicidade/erros de digitacao, permite filtro por nota e piramide olfativa visual. |
| 2026-11-04 | Imagens salvas em disco em wwwroot/uploads com caminho no banco, upload pela area Admin, atras de IImageStorage | Vendedora faz upload pelo navegador; permite trocar por armazenamento em nuvem depois. |
| 2026-11-04 | Banco de desenvolvimento: SQL Server Express local (.\SQLEXPRESS); connection string em user-secrets | Escolha do usuario; mesmo motor do ambiente de producao. |
| 2026-11-28 | Vitrine inicial com dados mock em lista fixa no CatalogController (ViewModels em Models), temporario ate o banco | Escolha do usuario. |
| 2026-11-28 | Rotas: CatalogController (Male/Female) + HomeController (Contact); raiz (/) e landing com escolha Masc/Fem | Escolha do usuario. |
| 2026-11-28 | Imagens mock: SVGs locais em wwwroot/images/perfumes | Escolha do usuario. |
| 2026-11-30 | Fotos por produto: frasco (obrigatoria) + caixa (opcional); JPG/PNG/WEBP ate 5 MB cada | Escolha do usuario. |
| 2026-11-30 | Primeiro admin criado na inicializacao a partir de user-secrets Admin:Email/Admin:Password | Escolha do usuario. |
| 2026-11-30 | dotnet-ef como ferramenta local do repo; migrations aplicadas automaticamente na inicializacao em todos os ambientes | Escolha do usuario. |
| 2026-11-30 | Ocasioes como entidade Occasion + tabela de ligacao; familia olfativa, concentracao e fixacao como texto | Escolha do usuario. |
| 2026-11-30 | Mocks mantidos como fallback quando o banco estiver vazio | Escolha do usuario. |
| 2026-11-30 | Formulario admin com um campo por atributo (notas/ocasioes separadas por virgula, reaproveitando existentes pelo nome) | Escolha do usuario. |
| 2026-11-30 | Card mostra frasco e troca suave para caixa no hover; modal com miniaturas | Escolha do usuario. |
| 2026-11-30 | Hover dos cards so com transform/opacity (sombra em pseudo-elemento, sem filter animado) | Fluidez em maquinas fracas (VM). |
| 2026-11-30 | Carrinho no localStorage do navegador, painel lateral (offcanvas) aberto por icone no header | Escolha do usuario. |
| 2026-11-30 | Envio do carrinho via wa.me com mensagem "Ola, tenho interesse nestes produtos:" + linhas "2x Nome - R$ X" + total; numero em appsettings WhatsApp:PhoneNumber | Escolha do usuario. |
| 2026-11-30 | Home: fundo em degrade suave dourado/rosa + vitrine compacta 'Em destaque' acima da escolha de genero (2 masculinos a esquerda, 2 femininos a direita, botao + de carrinho), para manter o foco na escolha de genero | Escolha do usuario. |
| 2026-11-30 | Catalogo em Data/perfumes.json (fora do wwwroot) lido por IPerfumeCatalog/JsonPerfumeCatalog com recarga automatica ao salvar; sem CRUD por login por enquanto, produtos atualizados manualmente a partir de planilhas enviadas pelo usuario | Escolha do usuario. |
| 2026-11-30 | Tamanhos/decants por produto (rotulo, preco, estoque); estoque por tamanho, "ultimas unidades" quando <= 3; carrinho limita quantidade ao estoque | Escolha do usuario. |
| 2026-11-30 | Campo Marca no card e nos detalhes; busca no topo do catalogo + filtros marca/familia/disponiveis/favoritos + ordenacao | Escolha do usuario. |
| 2026-11-30 | Favoritos no localStorage (dayfragrancias-favorites), coracao no card + filtro Favoritos | Escolha do usuario. |
| 2026-11-30 | "Voce tambem pode gostar": 4 similares do mesmo genero por familia (x3), notas (x1) e marca (x1), disponiveis primeiro | Decisao tecnica. |
| 2026-11-30 | Mensagem do WhatsApp numerada com marca, tamanho, quantidade, subtotal e total; botao flutuante do WhatsApp escondido com carrinho/modal abertos | Escolha do usuario. |
| 2026-11-30 | Markup novo sempre junto com o CSS correspondente (SVG sem estilo ocupa a largura toda e quebra o layout) | Licao aprendida. |
| 2026-11-30 | Footer fixo no rodape (body flex + .site-main flex-grow); pagina Contato com fundo da Home (theme-landing) + vitrine "Em destaque" via partial _FeaturedPerfumes reaproveitada pela Home | Escolha do usuario. |
| 2026-11-30 | Contato reestilizado: painel em 2 colunas (apresentacao escura com CTA do WhatsApp + lista de canais clicaveis), atalhos para os catalogos; destaques removidos do Contato (ficam so na Home). Canais lidos de appsettings (WhatsApp:PhoneNumber, Contact:Instagram, Contact:Email) via ContactViewModel | Decisao tecnica a pedido do usuario: pagina de contato focada em conversao. |
| 2026-11-30 | Footer em 3 colunas (marca + frase + icones WhatsApp/Instagram/E-mail; Colecoes; Atendimento) + barra inferior com copyright (ano automatico) e credito LinkedIn; canais lidos de appsettings no _Layout | Escolha do usuario. |
| 2026-11-30 | Edicoes em linhas muito longas (paths de SVG) feitas por PowerShell [IO.File] e conferidas no disco: a ferramenta de substituicao truncou essas linhas | Licao aprendida. |

- Filtros do catálogo no mobile (<=767.98px): a busca fica sempre visível e o botão 'Filtros' (data-filters-toggle, aria-expanded) abre e fecha .catalog-filters (grid de 2 colunas; ordenação ocupa a linha inteira). Começa fechado e mostra um badge com a quantidade de filtros ativos. No desktop .catalog-filters usa display:contents, então o layout não muda.
- Lição: replace_string_in_file truncou de novo linhas em catalog.js quando o trecho terminava no meio da linha ('const countLabel', 'const terms'). Sempre terminar o oldString/newString em linha completa.
- Cards Masculino/Feminino da home no desktop: altura mínima de 420px para 250px, padding menor, grid limitado a 1080px e centralizado. Visual moderno com anel decorativo (::before) que cresce no hover e CTA em pílula translúcida (blur) que fica branca no hover. Título e intro menores para reduzir o scroll. Regras do mobile mantidas.
- Grid do catálogo no celular: row-cols-2 (2 produtos por linha) abaixo de 576px, com gutter g-3 (0.75rem). O conteúdo do card fica compacto em @media (max-width:575.98px): imagem 1:1, fontes menores, nome com no máximo 2 linhas, botão menor, sem translateY no hover. Coração e badge de estoque foram reduzidos com o escopo .catalog-grid, para não afetar o botão grande do modal.
- Carrinho no mobile (<=767.98px): ao adicionar um item o offcanvas NÃO abre. Só o badge do ícone do carrinho no header é atualizado, com a animação is-bumped. Implementado com window.matchMedia em openPanelForButton (cart.js). O painel abre apenas pelo botão do carrinho. No desktop continua abrindo automaticamente.
- PendÃªncia conhecida: o projeto de testes nunca fez restore, porque NUnit e Microsoft.NET.Test.Sdk nÃ£o estÃ£o no cache e o nuget.org estÃ¡ bloqueado por SSL. NÃ£o tem relaÃ§Ã£o com a renomeaÃ§Ã£o.
- Renomeação: o projeto foi criado com o nome errado 'DayFragancias'. Corrigido para DayFragrancias no código (namespaces, .sln, .csproj, pastas src/DayFragrancias e tests/DayFragrancias.Tests, bundle DayFragrancias.styles.css, chaves de localStorage, repositório GitHub e pasta local) e para DayFragrâncias nos textos visíveis (title, logo do header e do footer, copyright, saudações do WhatsApp). Contato: contato@dayfragrancias.com e @dayfragrancias. As chaves antigas dayfragancias-cart e dayfragancias-favorites são migradas uma única vez (migrateLegacyKey em cart.js e catalog.js).
- Pendência conhecida: o projeto de testes nunca fez restore, porque NUnit e Microsoft.NET.Test.Sdk não estão no cache e o nuget.org está bloqueado por SSL. Não tem relação com a renomeação.
