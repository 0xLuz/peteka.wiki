## Objetivo

## Fluxo de trabalho

- Inserção de license header em cada arquivo. Uso de plugin **licensechanger** para automação. Adaptação da regex do arquivo `checkstyle-header.txt` também.

- Dificuldades iniciais:
	- Constantemente *tabs* eram transformadas em espaços.
	- Netbeans não oferecia ferramentas para formatação em massa.
	- Dificuldades em ordenar corretamente os imports.

- Solução: Procurar adaptar a IDE ao nosso estilo.

## Adaptando a IDE

- O cabeçalho de cada classe possui a descrição da classe e o @autor.

- No editor, foi definido que tabs seria o padrão utilizado (não espaços).

	- Preferences -> Editor -> Formatting -> Tabs and Indents
	- Desmarcar opção `Expand Tabs to Spaces
	- Especificar as seguintes opções:
		- Number of spaces per Indent: 4
		- Tab size: 4

- Foi definido uma ordenação para imports, que segue: 

|	Pacote					|
|:-------------------------:|
|	`java` 					|
|	`javax` 				|
|	`br` 					|
|	`org.testng` 			|
|	`org` 					|
|	`<all other imports>` 	|

- Essa configuração foi exportada para um arquivo `peteka-formatting.zip`, para que todos os membros do grupo pudessem seguir o mesmo estilo.

## Incluindo na integração contínua

- O primeiro teste realizado no travis eh o de estilo: `check-checkstyle`

## Rotina de trabalho

- Após realizada a configuração descrita na seção anterior, foi possível formatar cada arquivo através da operação Format do NetBeans.
