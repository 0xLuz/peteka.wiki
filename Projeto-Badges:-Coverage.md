A badge de cobertura dos testes é fornecida pela aplicação [https://coveralls.io](https://coveralls.io). Após o cadastro da conta o coveralls fornece uma página para selecionarmos os repositórios do github que desejamos realizar a verificação. 

![Coveralls switch](http://i.imgur.com/7tleugO.png)

Depois disso também deve ser feita também a configuração no [pom.xml](https://github.com/JoabMendes/peteka/blob/master/pom.xml) e no [travis.yml](https://github.com/JoabMendes/peteka/blob/master/.travis.yml) para adicionarmos as configurações dos scripts e dependências de verificações de conbertura.

**Configuração do pom.xml:**

```xml
<plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>cobertura-maven-plugin</artifactId>
                <configuration>
                    <instrumentation>
                        <ignores>
                            <ignore>br.edu.ifrn.peteka.dominio.Q*</ignore>
                        </ignores>
                        <excludes>
                            <exclude>br/edu/ifrn/peteka/dominio/QProject.class</exclude>
                            <exclude>br/edu/ifrn/peteka/dominio/QRole.class</exclude>
                            <exclude>br/edu/ifrn/peteka/dominio/QStatus.class</exclude>
                            <exclude>br/edu/ifrn/peteka/dominio/QTask.class</exclude>
                            <exclude>br/edu/ifrn/peteka/dominio/QUsers.class</exclude>
                        </excludes>
                    </instrumentation>
                </configuration>            
</plugin>
```

*Configuração do travis.yml:*

```yml
after_success:
- mvn -Pattach-integration-test cobertura:cobertura-integration-test org.eluder.coveralls:coveralls-maven-plugin:4.2.0:report 
```
*Também existe outra linha que faz a verificação de cobertura com* **mvn -Pcheck-cobertura-integration-test,attach-integration-test cobertura:check-integration-test** 

Na página de configuração do projeto dentro do coveralls, o dashboard oferece a opção de embed da badge:

![Coveralls dashboard](http://i.imgur.com/Mf8uMeU.png)

Com isso foi possível adicionar a badge de no README.md do projeto:

[![Coverage Status](https://coveralls.io/repos/github/JoabMendes/peteka/badge.svg?branch=master)](https://coveralls.io/github/JoabMendes/peteka?branch=master)
