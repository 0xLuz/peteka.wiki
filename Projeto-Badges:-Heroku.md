Para adicionar a badge do heroku foram realizadas as seguintes etapas:

- Criar conta e app no heroku.
- Configurar deploy no heroku.
- Adicionar o arquivo Procfile no projeto e realizar o deploy.


## Configurando deploy no heroku

Após criar a conta e criar o app no heroku, acessando a aba de Deploy do app é possível definir algumas configurações de deploy. Uma delas é a origem do código fonte:

![Herooku deploy options](http://i.imgur.com/vJwoWsE.png)

O deploy automático na aba de deploy também foi selecionado para o branch master
Escolhendo o github com a origem do código fonte foi necessário também definir o buildback que seria usado. 
Selecionando a aba de configurações (Settings) o campo de buildpack foi definido como `heroku/java`.

![Buildpack field](http://i.imgur.com/M4dFVYV.png)

## Adicionando o arquivo Procfile no projeto e realizando o deploy.

Dentro do projeto foi definido o arquivo de configuração de deploy do heroku. Esse arquivo define algumas variáveis que serão usadas pela aplicação dentro do ambiente de produção do heroku. O [arquivo](https://github.com/JoabMendes/peteka/blob/master/Procfile) possui a seguinte configuração:

```
web: java -Dserver.port=$PORT -Dspring.datasource.url=${JDBC_DATABASE_URL} -Dspring.datasource.username=${JDBC_DATABASE_USERNAME} -Dspring.datasource.password=${JDBC_DATABASE_PASSWORD} -jar target/Peteka-0.0.1-SNAPSHOT.jar
```
Após realizar o merge no branch `master` com essa modificação no projeto, o deploy foi feito automaticamente.


A badge do heroku é fornecida pelo `https://heroku-badge.herokuapp.com/` onde o `app` deve ser informado como parâmetro, assim como a página raiz (`root`) da aplicação (Caso necessário):

 - [https://heroku-badge.herokuapp.com/?app=peteka&root=task.jsf](https://heroku-badge.herokuapp.com/)

Com isso foi possível adicionar a badge do status de deploy do Heroku no README.md:

[![Heroku](https://heroku-badge.herokuapp.com/?app=peteka&root=task.jsf)](http://peteka.herokuapp.com/task.jsf)