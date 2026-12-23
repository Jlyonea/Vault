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
- Estrutura de pastas: `src/features/document-library`, `src/features/document-viewer`, `src/features/insert-content`, `src/features/save-share`, `src/features/search`, `src/features/versions`, `src/features/export-pdf`, `src/features/settings`, `src/shared/docx`, `src/shared/ui`
- Navegacao: estado simples no `App.tsx` (sem lib de navegacao)
- Visualizacao: WebView com docx-preview (offline, scripts embutidos)
- Salvar: "Salvar" grava a copia interna; "Salvar como" exporta para pasta escolhida (SAF) e tambem grava a copia interna; "Compartilhar" so exporta
- Biblioteca: documentos enviados ficam em `<documents>/notting-library` (`<id>.docx` + `index.json`); lista na tela inicial (abrir/excluir) e modal "Documentos" no editor (abrir/enviar)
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
| 2026-12-14 | Biblioteca local: pasta interna do app + indice JSON (sem lib nova) | Escolha do usuario |
| 2026-12-14 | Trocar documento: lista na tela inicial + modal "Documentos" no editor (RN Modal) | Escolha do usuario |
| 2026-12-14 | Alteracoes nao salvas ao trocar/fechar: perguntar Salvar/Descartar/Cancelar; salvar grava so a copia interna | Escolha do usuario |
| 2026-12-14 | Botao Salvar explicito, sem autosave; Salvar como tambem salva internamente (so se a exportacao concluir) | Escolha do usuario |
| 2026-12-14 | Desfazer (Ctrl+Z) com ate 20 passos em memoria; zera ao trocar de documento | Escolha do usuario |
| 2026-12-14 | Upload com nome repetido: perguntar Substituir/Manter os dois ("Nome (2).docx") | Escolha do usuario |
| 2026-12-14 | Lista: excluir com confirmacao (so na tela inicial) | Escolha do usuario |
| 2026-12-14 | Barra do editor: linha 1 nome + Desfazer + Documentos; linha 2 Salvar, Salvar como, Compartilhar, Fechar | Escolha do usuario (Desfazer na linha 1 para nao lotar a linha 2) |
| 2026-12-14 | Feature desenvolvida na branch feature/initial-setup | Escolha do usuario |
| 2026-12-14 | Copia de recuperacao automatica ao ir para segundo plano (AppState background), arquivo `<id>-recovery.docx` + campo `recovery` no index.json | Escolha do usuario; Android nao avisa quando vai encerrar o app |
| 2026-12-14 | Copia agrupada sob o original na lista (bloco amarelo "Copia nao salva" + "Versao anterior" com data) | Escolha do usuario; evitar confusao entre copia e original |
| 2026-12-14 | Salvar a copia substitui a versao anterior (confirma antes) e apaga a copia | Escolha do usuario |
| 2026-12-14 | So uma copia de recuperacao por documento (a mais recente) | Escolha do usuario |
| 2026-12-14 | Icones com emoji/Unicode, sem lib nova; cores: verde = positivo, amarelo = aviso, vermelho = negativo | Escolha do usuario |
| 2026-12-14 | Data da ultima atualizacao na lista e no banner de status do editor | Pedido do usuario |
| 2026-12-14 | Pacote de features: formatacao, ajuste de foto, editar/excluir bloco, busca, versoes, PDF, busca/favoritos na lista, design system, refazer, rascunho no ponto, miniatura, modo escuro, icone/splash, mensagens de carregamento | Escolha do usuario |
| 2026-12-14 | Formatacao das anotacoes: so negrito, cor do texto e marca-texto | Escolha do usuario |
| 2026-12-14 | Editar paragrafo mantem o estilo e a formatacao do primeiro trecho; excluir qualquer bloco, menos o paragrafo com quebra de secao (sectPr) | Escolha do usuario; preserva o layout |
| 2026-12-14 | Historico de versoes: guarda as 10 ultimas a cada Salvar; restaurar tambem gera versao | Escolha do usuario |
| 2026-12-14 | Miniatura real da primeira pagina via react-native-view-shot (fallback icone se a captura falhar) | Escolha do usuario |
| 2026-12-14 | Modo escuro segue o sistema com troca manual (Sistema/Claro/Escuro); pagina do documento continua branca | Escolha do usuario |
| 2026-12-14 | Foto: recorte nativo do picker + girar 90 graus + tamanho P/M/G (expo-image-manipulator, max 1600 px) | Escolha do usuario |
| 2026-12-14 | PDF via expo-print a partir das paginas renderizadas no WebView | Sem lib nova alem do SDK |
| 2026-12-14 | Icone: quadrado preto arredondado com bloco de notas branco; splash preta; gerados por script PowerShell (System.Drawing) | Escolha do usuario |
| 2026-12-14 | Barra do editor: linha 1 nome + Desfazer/Refazer/Buscar/Documentos; linha 2 Salvar + menu "Mais" (Salvar como, Compartilhar, PDF, Versoes, Tema, Fechar) | Caber tudo sem lotar a barra |
| 2026-12-15 | Ler o documento escolhido direto do `content://` (copyToCacheDirectory: false); PDF e miniatura via base64 | No Expo Go o app so le as proprias pastas; arquivos gravados no cache real (picker, expo-print, view-shot) davam "missing read permission" |
| 2026-12-15 | Tela de boas-vindas no primeiro uso pedindo camera e fotos (flag hasSeenPermissionsIntro nas configuracoes) | Pedido do usuario; documentos Word nao precisam de permissao (seletor do Android) |
| 2026-12-15 | Janela de erro estilizada com mensagem amigavel, detalhes tecnicos recolhidos e botao "Abrir configuracoes" para erros de permissao | Pedido do usuario; erros tecnicos viram mensagens que o usuario entende |
| 2026-12-15 | Documento abre ajustado a largura da tela (mede a pagina real; margens auto em vez do centro do flexbox, que cortava a esquerda) + zoom proprio 100%-400% por pinca e botoes flutuantes (− % +), zoom nativo do WebView desligado | Pedido do usuario; pagina aparecia cortada |
| 2026-12-15 | Zoom minimo 20% (100% = largura da tela); botoes − e + param em 100% no caminho | Pedido do usuario; ver a pagina inteira menor |
| 2026-12-15 | Toque em linha em branco ou area vazia da pagina abre "Escrever aqui" (sem escolher Inserir/Antes/Depois); texto escrito numa linha em branco ocupa o lugar dela (replaceBlank), linha com quebra de pagina/linha nunca e substituida | Pedido do usuario; experiencia de editor de texto |
| 2026-12-15 | Cor e marca-texto escondidos atras de um botao 🎨 Aa (recolhido por padrao); negrito continua visivel | Pedido do usuario; painel mais minimalista |
| 2026-12-15 | Previa da edicao: o paragrafo novo copia o estilo do original sem as classes de marcacao (notting-draft-replaced deixava a previa riscada) | Bug relatado pelo usuario |
| 2026-12-15 | Confirmacoes (excluir, alteracoes nao salvas, versoes, PDF, avisos de sucesso) usam dialogo estilizado (showDialog + DialogHost) em vez do Alert nativo; cabecalho com cor do status e nome do documento | Pedido do usuario; Alert era um quadrado branco |
| 2026-12-15 | Botao de tema com 2 estados: mostra o tema de destino (☀️ no escuro, 🌙 no claro) e sempre troca para o oposto; "system" so como padrao inicial | Bug: ciclo system/claro/escuro precisava de 2 toques com o celular no modo escuro |
| 2026-12-15 | Zoom minimo alterado de 20% para 40% | Pedido do usuario |
| 2026-12-15 | Painel de inserir mais baixo: B, 🎨 Aa e 📎 Anexar na mesma linha; 📎 abre menu inferior com Camera/Galeria; cartao da imagem compacto (miniatura + P/M/G + girar/remover numa coluna) | Pedido do usuario; linha de estilo tinha espaco vazio e a linha Galeria/Camera ocupava altura |
| 2026-12-15 | Tamanho da imagem por barra deslizante (10%-100% da largura da pagina, passo 1%) no lugar de P/M/G; Slider proprio com PanResponder (sem dependencia nova) | Pedido do usuario; P/M/G era vago |
| 2026-12-15 | Alinhamento da imagem (esquerda/centro/direita, padrao centro) e do texto (botao que alterna centro/direita/esquerda; sem toque segue o estilo do documento) gravados como w:jc; texto acima ou abaixo da imagem (padrao abaixo). Texto ao lado da imagem (quebra automatica) ficou fora: exige imagem flutuante (wp:anchor) | Pedido do usuario |
| 2026-12-15 | Texto ao lado da imagem: um paragrafo com imagem flutuante (wp:anchor, wrapSquare, esquerda/direita; centro vira esquerda) + quebra final w:clear="all" para o resto do documento comecar abaixo; ao escolher "Ao lado" imagem acima de 60% cai para 40%; editar o paragrafo mantem imagem e quebra. Na previa, o script do visualizador aplica margem na imagem flutuante e limpa o float (docx-preview ignora distL/distR e w:clear) | Pedido do usuario |
| 2026-12-15 | Teclado fecha ao anexar imagem; dica "toque em uma linha..." e avisos de status fecham com ✕ ou deslizando para a direita (componente Dismissible); dica fechada fica salva (hasDismissedTapHint), aviso volta quando o texto muda | Pedido do usuario |
| 2026-12-15 | Editar paragrafo com as mesmas ferramentas do inserir (negrito, cor, marca-texto, alinhamento, imagem acima/abaixo/ao lado) via editParagraph; estilo e alinhamento so sao regravados se o usuario mudar (mantem formatacao mista); imagens existentes ficam no lugar. Substitui a regra "mantem a formatacao do primeiro trecho" | Pedido do usuario |
| 2026-12-15 | Imagem anexada comeca com 50% da largura da pagina | Pedido do usuario |
| 2026-12-15 | Com teclado aberto: painel usa no maximo 40% do espaco acima do teclado (min 140), campo ate 88 px, esconde seletores Inserir/Editar/Excluir e Antes/Depois e os avisos de status; o documento mantem a previa visivel ao redimensionar | Pedido do usuario; visualizacao ficava muito pequena |
| 2026-12-15 | Barra do editor em uma linha: nome (… e bolha com nome completo ao tocar), Salvar com icone de cartao de memoria (desenhado com Views, sem emoji), Desfazer, Refazer, Documentos e menu ☰ (Buscar, Salvar como, Compartilhar, PDF, Versoes, Tema, Fechar) em dropdown; lupa e linha de baixo removidas. Substitui a barra de 2 linhas | Pedido do usuario; ganhar espaco de tela |
| 2026-12-15 | Painel inserir/editar/excluir: ✕ e botao de confirmar pequenos na linha do texto selecionado, sem rodape; "Escrever aqui" (paragrafo novo) mantem Cancelar/Inserir grandes | Pedido do usuario |
| 2026-12-15 | Tocar numa imagem do documento abre o modo Editar com as ferramentas de imagem (tamanho, alinhamento, girar, trocar, remover) e o texto atrelado; imagem = paragrafo so com 1 figura; texto atrelado = texto ao lado (wp:anchor) ou paragrafo abaixo/acima ligado por keepNext ou estilo Caption/Legenda. Notting grava keepNext ao inserir imagem + texto em 2 paragrafos; imagens de versoes antigas nao tem ligacao | Pedido do usuario |
| 2026-12-15 | Revertido o painel com teclado aberto (panelLayout removido): caixa completa sempre visivel, ScrollView max 340 e campo max 140; avisos de status continuam ocultos com teclado. Substitui a regra "Com teclado aberto: painel usa no maximo 40%..." | Pedido do usuario; nao gostou de ocultar a caixa |
| 2026-12-15 | Antes/Depois viram botoes pequenos ⬆/⬇ na linha de formatacao (B, alinhamento, 🎨, 📎); nesse caso 📎 mostra so o icone para caber | Pedido do usuario; ganhar espaco |
| 2026-12-15 | Caixa de inserir/editar/excluir redimensionavel: alca no topo, arrastar para cima aumenta e para baixo diminui; min 120 px, max 75% do espaco acima do teclado, padrao 340; altura salva nas configuracoes (actionPanelHeight); toque sem arrastar nao altera. Substitui o max fixo de 340 | Pedido do usuario |
| 2026-12-15 | Copia nao salva: lista e documento aberto atualizam apos gravar a copia em segundo plano; tocar num documento com copia pergunta qual versao abrir; Salvar na versao anterior com copia pendente fica habilitado e pergunta (abrir copia, apagar, salvar e apagar/manter) | Pedido do usuario (bug: lista sem a versao anterior e Salvar parecendo salvo) |
| 2026-12-23 | Caixa de inserir/editar comeca em 100% do espaco acima do teclado (max 100%, era 75% com padrao 340); altura salva pelo usuario continua valendo. Substitui o max/padrao da regra de 2026-12-15 da caixa redimensionavel | Pedido do usuario; caixa abria pequena e era preciso puxar para anexar |
