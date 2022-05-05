# CAMAAR Grupo 6

Sistema para avaliação de atividades acadêmicas remotas do CIC

Grupo responsável por implementar um sistema de cadastro de usuários no sistema do SIGAA

## Objetivos do projeto:

* Registrar novos usuários no sistema quando eles existirem no banco de membros da instituição

## Kanban

### Roles:

#### Scrum Master
* Lucas de Sena - 13/0121894

#### Project Manager
* Gabriel Rodrigues Pacheco - 17/0058280

#### Project Owner
* Professor Marcus Vinicius Lamar

#### Developers

* Gabriel Rodrigues Pacheco - 17/0058280
* Lucas de Sena - 13/0121894
* Rodrigo Silva - Zedes 18/0139380
* Luca Delpino Barbabella - 18/0125559
* João Victor Alves - 18/0033760

### Issues:

* **Alterações para concluir botão na página de registro**
  > Foi necessário mudarmos o arquivo LoginCard.vue para concluirmos um botão na página com o intuito de registrar o usuário
  >
  > Responsável: Gabriel  
  > Revisor: João

* **Criar página de Cadastro**
  > Criamos o arquivo CadastrarPage.vue com o intuito de fornecer um formulário ao usuário para que possamos registrar o usuário a partir das informações fornecidas
  >
  > Responsável: Rodrigo  
  > Revisor: Luca

* **Incluir novas rotas do front-end**
  > Modificamos o arquivo routes.js para incluir as rotas das páginas do front end
  >
  > Responsável: Rodrigo  
  > Revisor: Lucas

* **Comunicação do front-end com o back-end para registro**
  > Criamos o arquivo user_controller.rb para fazer o cadastro do usuário no banco de dados quando o front end faz a requisição
  >
  > Responsável: Gabriel  
  > Revisor: Rodrigo

* **Adição de novas rotas no back-end**
  > Modificamos o arquivo routes.rb para adicionar as novas rotas que utilizamos no back end
  >
  > Responsável: Rodrigo  
  > Revisor: Luca


## Testes

### ABC Score
Usando a gema RubyCritic (https://github.com/whitesmith/rubycritic) obtivemos o seguinte resultado:

app/controllers/users_controller.rb: 6.7 complexity/method


### RSpec
Já ao executar a gema SimpleCov (https://github.com/colszowka/simplecov) foi relatado o seguinte cenário:
Cobertura de 100% para os seguintes arquivos app/controllers/application_controller.rb, app/controllers/users_controller.rb, app/models/application_record.rb, app/models/jwt_denylist.rb, app/models/member.rb e app/models/user.rb

### Cucumber

```
Funcionalidade: Cadastrar Usuarios no SIGAA

  Contexto:
    Dado que eu estou na pagina de registro

  Cenario: Testando a Pagina de Registro
    Entao eu deveria ver o campo "email"
    E eu deveria ver o campo "senha"
    E eu deveria ver o botão "register"
    E eu deveria ver o botão "voltar"

  Cenário:  Registrar com campos invalidos: senha (sad path)
    E eu escrever "meuemail@mail.com" no campo "email"
    Quando eu clicar em "register"
    Então eu devo ver uma notificação no formulario de Senha Obrigatoria e o conteudo no campo da "senha" tem que ser vazio

  Cenário:  Registrar com campos invalidos: email (sad path)
    E eu escrever "batatinha123" no campo "senha"
    Quando eu clicar em "register"
    Então eu devo ver uma notificação no formulario de E-Mail Obrigatório e o conteudo no campo do "email" tem que ser vazio

  Cenario: Testando Registro com campos válidos não estando o email presente no banco de dados "members"(sad path)
    Quando eu escrever "meuemail@mail.com" no campo "email"
    E eu escrever "batatinha123" no campo "senha"
    E eu clicar em "register"
    E se em members nao existe nenhum membro com o email "meuemail@mail.com" escrito no campo email
    Então eu devo ver uma notificação de "Error ao cadastrar usuario"

  Cenario: Testando Registro com campos válidos estando o email presente no banco de dados "users"(sad path)
    Quando eu escrever "meuteste@mail.com" no campo "email"
    E eu escrever "batatinha123" no campo "senha"
    E se em users existe algum user com o email "meuteste@mail.com" escrito no campo email
    E eu clicar em "register"
    Então eu devo ver uma notificação de "Error ao cadastrar usuario"

  Cenario: Testando Registro com campos válidos não estando o email presente no banco de dados "users" e estando presente no banco de dados "member" (happy path)
    Quando eu escrever "andre.acm97@outlook.com" no campo "email"
    E eu escrever "batatinha123" no campo "senha"
    E se em members existe algum member e nenhum user com o email "andre.acm97@outlook.com" escrito no campo email
    E eu clicar em "register"
    Então eu devo ver uma notificação de "Cadastrado com sucesso"
```

### Resultado

Os testes unitários do front end retornaram o seguinte resultado:

```
Test Suites: 2 passed, 2 total
Tests: 11 passed, 11 total
Snapshots:   0 total
Time: 29.624 s
Ran all test suites.
Done in 37.72s.
```

## Documentação do código com RDoc
Usando a gema RDoc (https://github.com/ruby/rdoc) foi possível gerar a documentação dos métodos implementados. Tal documentação está disponível na pasta /frontend/doc
