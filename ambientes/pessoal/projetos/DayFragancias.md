# Projeto: DayFragancias
verificado em: 2026-11-04
## Resumo
- Objetivo: site catalogo para vendedora autonoma de perfumes (vitrine com design caprichado + CRUD administrativo de perfumes).
- Repositorio: C:/Users/automatep/source/repos/DayFragancias (branch protegida: main)
## Stack
- Linguagens/frameworks: C# .NET 10 LTS, ASP.NET Core MVC (Razor), HTML, CSS, JavaScript puro, Bootstrap + CSS customizado. Sem React.
- Banco de dados: SQL Server com Entity Framework Core Code First.
## Arquitetura
- Padrao: projeto unico, dividido em camadas por pastas (MVC, Application, Services, Domain, repositorio).
- Estrutura de pastas: a definir em detalhe (em discussao).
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
