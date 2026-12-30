## Criação do nosso projeto na área de trabalho
Abra o terminal e utilize o comando:

`cd Desktop/`


## Instalação do CLI do NestJS:
` i -g @nestjs/cli@11npm`

### Observação: 
Caso ao tentar executar o comando acima e dá erro, sugiro que tente executar esse comando: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` e logo após executar novamente o comando para instalação do CLI.

## Criando e configurando o projeto
Com a CLI instalada, é possível criar um novo projeto. Executamos o `nest new` e definimos um nome para o projeto.

Exemplo:
`nest new code-connect-graphql`

### Observação: 
Durante a criação do projeto, o terminal/powershell irá perguntar qual package manager você prefere utilizar. Optei por utilizar npm, que já padrão do Node, mas fique a vontade para escolher.

Após a conclusão deste processo, abra o projeto com o comando:

`cd code-connect-graphql`


## Configurando o ambiente de desenvolvimento

No ambiente de desenvolvimento/editor de código, abra o terminal e execute:
`npm run start:dev`

Este comando inicia um ambiente de desenvolvimento que não requer build. Por padrão, ele já possui um endpoint que entrega o servidor na porta 3000. 

Acesse esse endereço: http://localhost:3000/

Ao acessar, ele retorna um "Hello World", indicando assim que está funcionando corretamente.


## Criando módulos e serviços no NestJS

Para gerar um módulo de usuário, utilize o comando:
`nest g module user`

Ele cria o módulo em `src/user/user.module`. O `app.module` é atualizado automaticamente com o novo import, demonstrando a inteligência do sistema.

Para criar um serviço:

`nest g service user`


---

<p align="center">
  ✿ ˚ ⋆<br>
  <i>escrito linha por linha por</i><br>
  <a href="https://www.linkedin.com/in/mariaeduardaandradee/"><b>Maria Eduarda Andrade</b></a><br>
  ⋆ ˚ ✿
</p>