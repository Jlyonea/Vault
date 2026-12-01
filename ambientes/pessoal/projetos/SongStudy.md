# Projeto: SongStudy
verificado em: 2026-11-30
## Resumo
- Objetivo: site para estudar letras de musicas: links para a letra oficial e a traducao, 1 ou 2 trechos comentados (original, traducao, explicacao de expressoes) e interpretacao detalhada propria.
- Repositorio: C:/Users/automatep/source/repos/Jlyonea/SongStudy (remoto https://github.com/Jlyonea/SongStudy; branch protegida: main)
## Stack
- Linguagens/frameworks: C# .NET 10, ASP.NET Core MVC (Razor), HTML, CSS, JavaScript puro, Bootstrap + CSS customizado proprio. Sem React.
- Banco de dados: nenhum por enquanto (dados hardcoded em Data/songs.json).
## Arquitetura
- Padrao: mesma estrutura do DayFragrancias (projeto unico com camadas em pastas), sem trazer o visual dele.
- Estrutura de pastas: SongStudy.sln na raiz (pasta de solucao src); src/SongStudy com Application/Interfaces (ISongCatalog), Infrastructure/Catalog (JsonSongCatalog), Data/songs.json, Controllers (Home, Songs), Models (ViewModels), Views, wwwroot (css/site.css, js/song.js).
## Testes
- Framework: nenhum por enquanto (decisao do usuario).
- Convencao de nomes: a definir.
## Decisoes
| Data | Decisao | Motivo |
|---|---|---|
| 2026-11-30 | Estrutura igual ao DayFragrancias, visual proprio | Escolha do usuario. |
| 2026-11-30 | .NET 10, MVC, solucao .sln com pasta src | Mesmo padrao do DayFragrancias. |
| 2026-11-30 | Musicas hardcoded em Data/songs.json lidas por ISongCatalog/JsonSongCatalog com recarga automatica ao salvar | Escolha do usuario ("hardcoded, json ou como achar melhor"). |
| 2026-11-30 | Bootstrap + CSS customizado proprio (paleta tinta/verde-azulado/papel, serifa nas letras) | Escolha do usuario. |
| 2026-11-30 | Sem projeto de testes por enquanto | Escolha do usuario. |
| 2026-11-30 | Rota da musica: /musica/{slug} (SongsController.Details) | Decisao tecnica. |
| 2026-11-30 | Letra em estrofes com pares de linhas (original/traducao) para alinhar lado a lado | SUBSTITUIDA pela decisao de trechos comentados abaixo. |
| 2026-11-30 | Todas as musicas usam o mesmo formato: link da letra oficial (Genius), link da traducao (Letras.mus.br), 1 ou 2 trechos em destaque (original, traducao, explicacao, expressoes) e interpretacao propria. LyricStanzaViewModel/LyricLineViewModel removidos | Sem permissao para publicar letras completas; escolha do usuario. |
| 2026-11-30 | Links lyricsUrl/translationUrl passam por ToSafeUrl (so http/https absolutos) e abrem em nova aba com rel=noopener noreferrer | Seguranca. |
| 2026-11-30 | Links do Genius/Letras.mus.br nao verificados automaticamente (os sites retornam 403 para scripts); o usuario confere no navegador | Limitacao tecnica. |
| 2026-11-30 | Futuro: seletor de idioma com mais de 2 linguas (nao implementado) | Plano do usuario. |
| 2026-11-30 | Interpretacao em painel flutuante nao modal, arrastavel e redimensionavel (song.js); no mobile fica preso na parte de baixo da tela; fecha com Esc | Pedido do usuario: ver a letra e a interpretacao ao mesmo tempo. |
| 2026-11-30 | Letras e traducoes nao sao escritas pelo agente: no trecho em destaque, os campos original/translation ficam vazios para o usuario preencher; explicacao e interpretacao escritas com palavras proprias. | Sem permissao para publicar letras; escolha do usuario. |
| 2026-11-30 | Pagina Privacy do template removida | Escolha do usuario. |
| 2026-11-30 | Em Razor, nunca nomear variavel de loop como `section` (`@section.X` vira a diretiva @section e quebra o build) | Licao aprendida. |
| 2026-11-30 | A ferramenta de substituicao truncou um atributo ([ResponseCache(...)]) ao remover codigo vizinho; conferir o arquivo no disco e rodar dotnet build apos cada edicao | Licao aprendida. |
