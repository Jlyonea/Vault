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

## Versao vendedor (branch CatalogVersion, 2026-12-01)
- Loja inteira movida para /store (rota convencional store/{controller=Home}/{action=Index}/{id?}); raiz (/) passa a ser o hub do vendedor (SellerController com rotas por atributo: /, /male, /female, /login, /logout). Escolha do usuario.
- Hub do vendedor sem vendas (sem carrinho/WhatsApp), layout proprio _SellerLayout (noindex), separado em Masculino/Feminino, modal central com tabela Tamanho/Preco/Estoque, notas, ocasioes e alternativas parecidas. Escolha do usuario.
- Acesso por PIN: Cookie Authentication (cookie DayFragrancias.Seller, 30 dias deslizante) + rate limit 5 tentativas/min por IP; PIN em Seller:Pin (user-secrets no dev, variavel de ambiente Seller__Pin em producao), comparado por hash SHA256 em tempo constante. Escolha do usuario.
- Foco em tablet 2112x1320 em retrato (uso em pe): seller.css com media query (orientation: portrait) and (min-width: 600px) and (max-width: 1199.98px) escopada em body.seller-app: toolbar fixa, filtros sempre abertos em 3 colunas, grade de 3 colunas, alvos de toque maiores, modal em 1 coluna. lg e mobile seguem os estilos da loja. Decisao tecnica.
- Detalhes extras dos produtos para o vendedor: pendente, o usuario vai enviar depois.
- Filtros do catalogo centralizados na partial Views/Shared/_CatalogToolbar.cshtml (loja e vendedor). Marca, familia e ocasiao com selecao multipla (dropdown details/summary com checkboxes). Checkbox "Filtro composto" (desligado por padrao): ligado = OU entre todas as caracteristicas escolhidas; desligado = E entre todas, exceto marcas, que sao sempre OU entre si. Ocasioes no item via data-occasions separado por |. Escolha do usuario (2026-12-01).

## 2026-12-01 - Tablet retrato sem scroll lateral
- Media query do tablet no seller.css: portrait, 600 a 1439.98px (cobre 660/880/1320 conforme o DPR). Em 1000px+ o html do seller sobe para 20px (tudo escala em rem); container fluido.
- Filtros do tablet: 3.75rem de altura, fonte 1.2rem.
- Causa do scroll lateral: header do vendedor estourava em ~660px; agora o header quebra linha.
- Guarda global: html/body overflow-x clip (hidden de fallback) no storefront.css. Dropdown de filtro abre para a esquerda (is-align-end) se passar da borda.

## 2026-12-01 - Filtros recolhiveis e escala de texto
- Ordem dos filtros: marca, familia, ocasiao, ordenacao, favoritos, e por ultimo os checkboxes (Filtro composto, So disponiveis).
- Botao 'Filtros' recolhe a secao em todos os tamanhos. Padrao: aberta (fechada no mobile <768px); a escolha fica em localStorage 'dayfragrancias-filters-open'.
- Texto: variavel --sf-text-scale (1.0625) em site.css multiplica o font-size do html; titulos (catalog/landing/contact/detail/login) dividem pela escala para manter o tamanho. Logo .site-brand 1.5rem -> 1.75rem. Vale para loja e vendedor.

## 2026-12-01 - Detalhes do produto, notas e troca de genero
- Detalhe do perfume: ficha (_PerfumeFacts) com genero, categoria, concentracao, projecao, fixacao, melhor momento e melhor epoca; campos projection/seasons/timesOfDay no perfumes.json (valores preenchidos por mim, revisar).
- Notas (_PerfumeNotes): camadas Entrada (saida/topo) / Coracao (corpo) / Fundo (base) com tempo; azulejos com icone SVG (images/notes/notes.svg) + familia; container query para preencher a largura.
- Foto real opcional: wwwroot/images/notes/{slug}.jpg|png|webp (ex.: uva.jpg) substitui o SVG; requer reiniciar (cache).
- Botao flutuante Masculino/Feminino (_GenderSwitch) no vendedor e na loja, aparece apos o titulo sair da tela.
- Admin atualizado com os novos campos, mas continua sem ligacao (sem DbContext/rotas).

## 2026-12-01 - Ocasioes em destaque
- Camada de topo voltou a se chamar 'Saida' (alias 'Notas de topo ou cabeca').
- Ocasioes recomendadas viraram partial _PerfumeOccasions: painel destacado logo apos a ficha, cartoes com icone por ocasiao (ui-occ-* no notes.svg, mapa em PerfumeProfile.GetOccasionIcon).
- Ocasioes nao podem conter epoca (Primavera/Verao/Outono/Inverno) nem momento (Dia/Noite): removidas do perfumes.json e filtradas no JsonPerfumeCatalog (PerfumeProfile.IsSeasonOrTimeOfDay).
- Detalhe do vendedor: ordem agora e ficha > ocasioes > notas olfativas > preco e estoque > favoritar.
- Catalogo do vendedor sem titulo/subtitulo visiveis (h1 visually-hidden); botao flutuante de genero usa [data-gender-switch-anchor] no vendedor e .catalog-hero na loja.
- Vendedor: .catalog-toolbar com margin-top 1rem (espaco minimo apos o header, ja que o titulo saiu).

## Fila de apresentacao do vendedor (selecao por toque longo)
- Somente no vendedor (/male, /female). Segurar card 1s ativa modo selecao (body.queue-selecting); toques alternam selecao via listener de click em capture; barra inferior com 'Adicionar a fila'.
- Fila unica (masculino+feminino) em localStorage 'dayfragrancias-seller-queue'; botao flutuante 'Fila' com contador + gaveta editavel (segurar item 250ms ou pegar a alca para arrastar; remover; limpar com confirmacao).
- 'Ver fila' abre o modal no 1o item em modo apresentacao (body.queue-viewing): swipe horizontal (segue o dedo, limiar 20% ou velocidade, resistencia nas pontas, animacao WAAPI), setas do teclado, tema do body segue o genero do item e volta ao fechar.
- Navegador no topo esquerdo (pill 'Fila n/N' com anterior/proximo) expande lista para pular itens e 'Sair da fila'.
- Seller/Catalog renderiza templates de TODOS os perfumes (CatalogViewModel.QueuePerfumes = GetAll, similares para todos) via partial Views/Seller/_SellerPerfumeDetail.cshtml (SellerPerfumeDetailViewModel). Markup em Views/Seller/_SellerQueue.cshtml; JS em wwwroot/js/seller-queue.js; estilos no fim de seller.css.
- catalog.js expoe window.DayCatalog { panel, content, open(id, origin), show(id), close, isOpen }.


## Ajustes fila + detalhe (notebook)
- Navegador da fila: removidas as setas anterior/proximo; so o botao com miniatura, 'Fila n/N' e seta de dropdown (troca por swipe, teclado ou lista).
- Detalhe do produto em 2 colunas (>=768px, loja e vendedor fora do tablet vertical): coluna da foto alinhada ao topo e galeria sticky (top 2.5rem), imagem max-height min(380px, 100vh - 14rem). Tablet vertical continua 1 coluna.


- Fix: seller-queue.js had 2 truncated lines (const navExit / navExit.addEventListener) from the edit tool -> SyntaxError killed queue selection. Restored. Always verify edits in JS.
- Detail modal notebook layout (min-width 992px landscape or >=1440px): .perfume-detail-info split into .perfume-detail-header (name, description, facts; beside photo) and .perfume-detail-body (occasions, notes, sizes/stock; full width). Info uses display:contents; photo column fixed 340px, image box 300px tall object-fit contain. md/mobile/tablet portrait unchanged.

- Fix: _SellerQueue.cshtml nav toggle button and progress div were truncated by the edit tool (missing '>' and data-queue-nav-toggle / data-queue-nav-progress). Browser merged the broken tags so the hidden nav showed always and toggle was null. Restored markup; stopViewing hides nav first. Check: every querySelector data-* in seller-queue.js must exist in rendered /male HTML.

- Queue viewer swipe: replaced sequential out/fade/in with carousel. go() clones panel as .is-queue-ghost (theme vars frozen inline, ids/names removed, inert), swaps content, then animates ghost out and panel in simultaneously (420ms, gap 24px). Drag can grab an in-flight slide (baseX = computed translate). Tablet portrait gallery img max-height 300->420px. Removed backdrop-filter of .seller-queue-nav for perf.
- Detail image heights +20%: base 456px, md min(456px,100vh-12rem), notebook 360px, mobile 264px, seller tablet portrait 504px.
- Commit 61bc216 on CatalogVersion (seller hub, queue viewer, detail redesign) pushed to new origin/CatalogVersion.
- Similar perfumes section enlarged (cards minmax 230px, image 76px, bigger fonts; seller tablet portrait 260px/92px). Detail modal always opens at top: openModal sets panel.scrollTop=0 and focus preventScroll; switchDetail scrolls to top instantly.
- Mobile modal cut at top: 100vh is taller than the visible area on mobile browsers (address bar). Added 100dvh after every 100vh max-height (modal panel, seller modal, queue viewer, gallery img, cart panel) and .perfume-modal place-items: safe center (never overflows above the top).
- Seller header on phone (<576px): container becomes 2-col grid; brand 1.4rem row 1, VENDEDOR badge under brand row 2, hamburger col 2 spanning both rows, collapse full width below; navbar padding 0.6rem.
- Seller hub moved to /admin: [Route("admin")] on SellerController (/admin, /admin/male, /admin/female, /admin/login, /admin/logout); cookie LoginPath/LogoutPath /admin/login|logout; root / redirects (302) to /admin; store stays at /store. Old /male, /login now 404.

- 2026-12-02: commit 38241d7 (CatalogVersion, pushed) - catalogo via Google Sheets (Catalog:Sheet PerfumesUrl/SizesUrl, CSV export, sync 10 min + botao /admin, imagens do Drive em Data/sheet-cache -> /catalog-images, fallback Data/perfumes.json). Pendente: modelo .xlsx (Excel COM: Range.Value2 com object[,] falha no PowerShell -> escrever celula a celula) e teste runtime. Restore do projeto de testes falha NU1301 (SSL UntrustedRoot nuget.org).
- 2026-12-02: commits 2653cbc + f19c577 (CatalogVersion, pushed; f19c577 = 6 perfumes de teste IDs 6-11 na planilha) fonte local .xlsx: Catalog:Sheet:LocalPath (appsettings.json, prioridade sobre os links Google) aponta para docs/catalogo/planilha-modelo-catalogo.xlsx; leitor proprio XlsxWorkbook (ZipArchive+XDocument, sem NuGet, le com o arquivo aberto no Excel); imagens: URL, nome em wwwroot/images/perfumes ou caminho relativo a pasta da planilha. Vendedor: 3 alternativas (SimilarCount=3), 1 linha em LG (>=992px). Pendente: erro do VS "Browser refresh server config provider" (SDK 11 sem SDK 10) - usuario ainda nao escolheu a correcao.

## 2026-12-03 - Catalogo publicado pelo /admin/catalogo (commit 8173b4a)
- Hospedagem planejada: Azure App Service F1 + Supabase Storage (bucket publico "catalogo"). Codigo primeiro, testado local; Azure depois. Escolha do usuario.
- Fim da leitura automatica (Google Sheets / arquivo local). Cliente edita o .xlsx no Excel e envia em /admin/catalogo (mesmo PIN): Ver previa (incluidos/alterados/removidos + avisos) -> Publicar; "Desfazer ultima publicacao" volta 1 versao (catalog/current.json e catalog/previous.json no store). A planilha e a fonte da verdade: o que nao esta nela sai do site.
- Store: ICatalogFileStore (Local em dev: {DataDir}/store, fotos servidas em /catalog-images; Supabase em producao). Config Catalog:DataDirectory e Catalog:Storage:Provider|SupabaseUrl|SupabaseBucket|SupabaseSecretKey (chave so em user-secrets / app settings). Copia local publicada em {DataDir}/cache/current.json; fallback Data/perfumes.json. Data/catalog no .gitignore.
- Fotos: upload em Catalogo > Fotos (varias, reduzidas no navegador para 1400px / qualidade 0.85), nome normalizado (minusculas, sem acento, espaco -> "-").
- Associacao foto -> produto: combobox (datalist "Nome - Marca", aceita digitar) + Frasco/Caixa por foto, botao unico "Salvar associacoes"; salva em catalog/photo-links.json; vence a celula Imagem frasco/caixa; 1 foto por perfume e slot (a anterior e desassociada com aviso). Escolha do usuario.
- Fix: .xlsx corrompido dava HTTP 500 (ZipArchive sobre o stream do IFormFile); upload copiado para MemoryStream + catch amplo em XlsxWorkbook.ReadTables.
- Azure F1: app settings Seller__Pin, Catalog__Storage__*, Catalog__DataDirectory (D:\home\data\dayfragrancias no Windows, /home/data/dayfragrancias no Linux). Pendente: criar projeto Supabase e App Service; conferir limites dos planos gratuitos (pausa do Supabase, cota de CPU do F1).
- Licao: dotnet run aberto no terminal do VS trava bin\Debug\net10.0\DayFragrancias.exe (MSB3027/MSB3021) e parece erro de compilacao; parar o app ou validar com dotnet build -p:OutDir=<pasta temp>.
