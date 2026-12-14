# Projeto: Notting
verificado em: 2026-12-14
## Resumo
- Objetivo: app mobile para abrir um documento Word (.docx) do celular, visualizar, inserir texto e imagens no ponto escolhido e salvar de volta em .docx (abre no Word), sem precisar do Word.
- Repositorio: C:\Users\automatep\source\repos\Jlyonea\Notting (https://github.com/Jlyonea/Notting)
## Stack
- Linguagens/frameworks: React Native + Expo + TypeScript
- Plataforma inicial: Android
- Banco de dados: nenhum
## Arquitetura
- Padrao: feature folders (`src/features/...` + `src/shared/docx`)
- Estrutura de pastas: `src/features/document-viewer`, `src/features/insert-content`, `src/features/save-share`, `src/shared/docx`
- Navegacao: estado simples no `App.tsx` (sem lib de navegacao)
- Visualizacao: WebView com docx-preview (offline, scripts embutidos)
- Salvar: "Salvar como" em pasta escolhida (SAF) + botao Compartilhar
- Desenvolvimento: Expo Go no celular via QR (sem Android SDK)
- Edicao (MVP): insercao por ponto; o usuario toca em um paragrafo e insere texto/imagem antes ou depois; o restante do XML do .docx nao e alterado (preserva formatacao).
## Testes
- Framework: Jest (jest-expo)
- Convencao de nomes: frase `should ... when ...`
## Decisoes
| Data | Decisao | Motivo |
|---|---|---|
| 2026-12-14 | Stack React Native/Expo (TS) | Escolha do usuario; aproveita conhecimento de React/TSX |
| 2026-12-14 | Comecar pela versao Android | Escolha do usuario |
| 2026-12-14 | Edicao por insercao por ponto no MVP | Escolha do usuario; rapido e preserva a formatacao original do .docx |
| 2026-12-14 | Git local com autor jlyonea <jlyonea@hotmail.com> | Regra geral 16 (projeto pessoal) |
| 2026-12-14 | Visualizacao com WebView + docx-preview | Escolha do usuario; mais fiel ao Word |
| 2026-12-14 | Salvar como em pasta + Compartilhar | Escolha do usuario; Android nao permite sobrescrever o original vindo do document picker |
| 2026-12-14 | Expo Go via QR para desenvolvimento | Escolha do usuario; sem Android SDK/Java |
| 2026-12-14 | Estrutura por feature | Escolha do usuario |
| 2026-12-14 | Navegacao por estado no App.tsx | Escolha do usuario; sem lib nova |
| 2026-12-14 | Testes com Jest (jest-expo), nomes 'should ... when ...' | Escolha do usuario |
| 2026-12-14 | Node LTS portatil em %LOCALAPPDATA%\Programs\nodejs + PATH do usuario | Maquina sem winget; escolha do usuario |
| 2026-12-14 | Codigo escrito na maquina da ADP sem Node/npm; instalar, compilar e testar na maquina pessoal | Rede da ADP bloqueia downloads (SSL interceptado); escolha do usuario |
| 2026-12-14 | Expo SDK 58 (RN 0.88.2, React 19.3), deps: jszip, @xmldom/xmldom, docx-preview, expo-document-picker, expo-file-system (API nova File/Directory), expo-image-picker, expo-sharing, react-native-webview | Versoes do bundledNativeModules do SDK 58 |
| 2026-12-14 | Mapear toque -> bloco via bookmark `notting-block-<n>` numa copia de preview (docx-preview renderiza bookmark como span id) | Original nunca recebe os marcadores |
| 2026-12-14 | Scripts do WebView (jszip + docx-preview) embutidos via `scripts/generate-webview-vendor.js` no postinstall (arquivo gerado no .gitignore) | Funciona offline |
