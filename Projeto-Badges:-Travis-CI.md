Para adicionar a badge do Travis CI foi preciso executar dois passos: 
- A configuração da integração com o repositório peteka no github.
- Adição do script travis.yml para o travis executar os testes do projeto.

## Configurando a integração com o Travis CI

Após cadastrar minha conta no [Travis CI](https://travis-ci.org) e autoriar o github. O travis fornece um painel
de configuração para sincronizar os repositórios em que a integração irá ser implementada. Essa opção só é possível para o usuário que é proprietário do repositório no github. Sendo assim, clicando no botão de ativação a integração com o repositório Peteka foi realizada.

![Travis Switch](http://i.imgur.com/HRVoVntl.png)

Após realizar autorizar a integração foi necessário adicionar o script de configuração dos testes.

## Adcionando o script travis.yml 

Adicionando o [script](https://github.com/JoabMendes/peteka/blob/master/.travis.yml) do travis o ambiente de teste é capaz de realizar configurações espcíficas e realizar os testes específicos em relação a aplicação. Abaixo o script é explicado

```yml
language: java # Especificando a linguagem

jdk:
  - oraclejdk8  #Especificando o kit de desenvolvimento
script:
  #Definindo os testes a serem executados
  - mvn -Pcheck-checkstyle,check-cycles,check-pmd-cpd,check-findbugs verify && mvn -Pcheck-cobertura-integration-test,attach-integration-test cobertura:check-integration-test
after_success:
  # Configuração dos testes de cobertura
  - mvn -Pattach-integration-test cobertura:cobertura-integration-test org.eluder.coveralls:coveralls-maven-plugin:4.2.0:report
cache:
  #Configurando o cache de depedências (Acelera a execução dos testes)
  directories:
- $HOME/.m2
```

Após adicionar o script, acessar a página de detalhe do repositório dentro do travis (https://travis-ci.org/JoabMendes/peteka) e clicar na badge que mostra o atual estado do projeto. O travis fornece as opções de embed da badge.

Tendo o código da imagem da badge em mãos, foi possível adicioná-la no README.md do projeto:

[![Build Status](https://travis-ci.org/JoabMendes/peteka.svg?branch=master)](https://travis-ci.org/JoabMendes/peteka)