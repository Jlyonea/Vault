# Estrutura dos robos ADP (padrao Instructions / Worksteps)

verificado em: 2026-11-18

## TL;DR
- `Instructions/` so orquestra: um `while` + `switch` sobre o enum de etapas; cada `case` chama varios metodos pequenos, cada um com UMA responsabilidade, e define a proxima etapa.
- Toda a logica fica nas classes `Worksteps/<Contexto>Operations`. Quando o projeto tiver laço por item (depende do projeto; nem todos tem), ele fica na classe de operacoes do contexto, com um sub-`switch` proprio.
- Prefira varios metodos pequenos a um metodo grande, tanto no `switch` quanto dentro das classes de operacoes.

## Regras
1. Etapas em enums em `Models/Steps.cs` (padrao): `Worksteps` (fluxo principal) e um enum de sub-etapas (ex.: `ItemWorksteps`).
2. `Instructions/<Robo>Instruction.cs`:
   - Inicializa driver e as classes de operacoes no `#region Initialization`.
   - `while` + `switch (step)`; cada `case` so chama metodos das `Operations` e faz `step = <proxima etapa>`.
   - Nao deixa metodos privados com regra de negocio na instruction.
   - No `catch`, so fecha a tarefa como falha para `BusinessException`; nao ampliar o `catch` sem pedido.
3. `Worksteps/<Contexto>Operations` (ex.: `FactoryOperations`, `DatabaseOperations`, `FileOperations`, `<Plataforma>Operations`):
   - Construtor primario recebendo `WorkflowData` (e o `IWebDriver` quando for operacao de site).
   - Cada classe cria as suas dependencias (`new DatabaseOperations(workflowData)`, `new FileOperations(workflowData)`).
   - Metodos publicos pequenos, um por acao do fluxo (ler, validar, registrar, salvar). Detalhes em metodos privados menores.
   - Quando metodos pequenos precisam compartilhar dados (ex.: linhas lidas de um arquivo), guardar em campos da classe e reinicializar no primeiro metodo de cada item.
4. Laço por item: DEPENDE DO PROJETO (nem todo robo tem esse contexto). Seguir o que o projeto atual faz; na duvida, perguntar. Quando existir (ex.: varios registros de um cliente):
   - Fica na classe de operacoes do contexto (`Process<Itens>()` + `Process<Item>()` com sub-`switch`), nao na instruction.
   - Item com sucesso ou `BusinessException`: atualiza o status do item no banco e nao reprocessa.
   - Item com excecao de sistema: fica PENDENTE (nao conta como finalizado). A tarefa nao e fechada como falha por causa dele.
5. Fechamento na Fabrica:
   - Sucesso: mensagem de sucesso conforme o tipo de processo/BU, montada em metodos pequenos.
   - Falha (`BusinessException`): motivo da excecao no comentario.
   - Comentario final limitado a 250 caracteres; se passar, cortar e terminar com `...` (aplicar no comentario final, ja com textos adicionais).
6. Mensagens:
   - Codigo, nomes, logs e comentarios em ingles; mensagens para a Fabrica em espanhol.
   - Mensagens fixas e textos de negocio em `Models/Constants.cs`, agrupadas por classe (ex.: `SuccesMessage`, `ErrorMessage`, `ProcessTypes`, elementos por tela).
   - Corrigir erros de digitacao do PDD so com confirmacao do usuario.
7. Seletores (XPath) de telas novas: criar as constantes vazias com TODO; o usuario preenche manualmente.
8. Esperas longas (ex.: arquivo ser gerado no site): polling com intervalo fixo e timeout; no timeout lancar `SystemExceptions`.
9. Regra de negocio ambigua no PDD: perguntar ao usuario antes de implementar.
10. `Models/Constants.cs` pode estar em ANSI (Windows-1252) por causa de acentos: nao editar com ferramentas que regravam em UTF-8; editar preservando a codificacao e conferir o diff.

## Exemplo
Certo:
```csharp
case Steps.ItemWorksteps.FilesComparison:
	fileOperations.ReadCsv(item);
	fileOperations.ReadPdfs();

	if (!fileOperations.FilesMatch())
	{
		fileOperations.ReportMissingPdfs(item);
		fileOperations.AddMissingCsvLines();
		fileOperations.SaveCsv();
	}

	finishItem = true;
	break;
```
Errado:
```csharp
case Steps.ItemWorksteps.FilesComparison:
	fileOperations.FilesComparison(item); // one big method doing read + validate + report + write
	finishItem = true;
	break;
```
