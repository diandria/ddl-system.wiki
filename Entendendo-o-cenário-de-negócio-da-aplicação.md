<div align="center">
  <img src="https://i.pinimg.com/originals/b0/1d/b0/b01db07a2e196a4cee5cb18a0c1a86c6.png" />
  <p>Nessa seção você vai uma análise mais aprofundada sobre o cenário de negócio da aplicação</p>
  <br>
</div>

<a href="https://github.com/diandria/ddl-system/wiki" target="_blank">Home</a> > Entendendo o cenário de negócio da aplicação
## Entendendo o cenário de negócio da aplicação

### Analise do cenário
O principal problema que tínhamos era, nem todos gostariam de comprar um jogo de alto custo no qual irá utiliza-lo somente por um período de tempo e depois ficará sem uso. Para resolver esse problema foi pensado o sistema do Gameflix, onde você paga uma mensalidade e de acordo com o plano escolhido você pode ter acesso a determinados jogos, durante o período da mensalidade.

### Quais são as fronteiras
Definimos aqui quem e o quê pode ter interação com o negócio:

- Usuários → pessoas que vão utilizar a plataforma para ter acesso aos jogos
- Administrador → vai ter acesso a parte de administração do site, por exemplo disponibilizar o jogo na plataforma
- Fornecedor de jogos → vai disponibilizar os jogos que o administrador irá inserir na plataforma

### Lista das atividades do negócio
Aqui foi definido uma lista das atividades de negócio que cada elemento participa:
- **Usuários**
    - Solicitar registro na plataforma
    - Receber solicitação de pagamento
    - Efetuar ou não pagamento
    - Acessar plataforma
    - Solicitar acesso ao jogo
    - Acessar o jogo

- **Administrador**
    - Receber solicitação de registro do usuário
    - Registrar o usuário na plataformar
    - Enviar solicitação de pagamento ao usuário
    - Não receber pagamento do usuário,
        - Bloquear o acesso
        - Enviar solicitação de pagamento
    - Receber o pagamento do usuário
        - Liberar acesso do usuário à plataforma
    - Receber solicitação de  liberação do jogo
    - Enviar ao fornecedor de jogos a solicitação do jogo
    - Receber o jogo do fornecedor
    - Liberar acesso ao jogo para o usuário

- **Provedores/empresas de jogos**
    - Receber solicitação do administrador para a liberação do jogo
    - Enviar o jogo para o administrador

### Informações de entrada e saída de cada atividade de negócio
A definir
#### Diagrama do fluxo de atividade
<div align="center">
  <img src="https://github.com/diandria/ddl-system/blob/main/img/diagrama-de-atividades.png"/>
</div>
