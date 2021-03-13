<div align="center">
  <img src="https://i.pinimg.com/originals/b0/1d/b0/b01db07a2e196a4cee5cb18a0c1a86c6.png" />
  <p>Nessa seção você vai uma análise mais aprofundada sobre o cenário de negócio da aplicação</p>
  <br>
</div>

<a href="https://github.com/diandria/ddl-system/wiki" target="_blank">Home</a> > Entendendo o cenário de negócio da aplicação
## Entendendo o cenário de negócio da aplicação

### Analise do cenário
O principal problema que tínhamos era, nem todos gostariam de comprar um jogo de alto custo no qual irá utiliza-lo somente por um período de tempo e depois ficará sem uso. Para resolver esse problema foi pensado no projeto do Gameflix, onde você paga um determinado valor para um jogo e pode utiliza-lo por um período de tempo.

### Quais são as fronteiras
Definimos aqui quem e o quê pode ter interação com o negócio:

- **Clientes** → pessoas que vão utilizar do negócio para ter acesso aos jogos por um período de tempo.
- **Administrador** → vai ter acesso a parte de administrativa do negocio, por exemplo disponibilizar o jogo para o cliente.
- **Fornecedor de jogos** → vai disponibilizar os jogos que o administrador irá repassar para o cliente.

### Lista das atividades do negócio
Aqui foi definido uma lista das atividades de negócio que cada elemento participa:
- **Clientes**
    - _Solicitar jogo_ → Solicita o jogo para o administrador
    - _Receber solicitação de pagamento_ → Recebe do administrador a solicitação de pagamento para poder acessar o jogo
    - _Utilizar o jogo_ → Após o pagamento recebe o 'acesso' ao jogo por um determinado tempo

- **Administrador**
    - _Verificar disponibilidade do jogo_ → O administrador verifica se o jogo solicitado pelo é existente no catálogo
    - _Emitir solicitação de pagamento_ → Se o jogo existir é solicitado o pagamento do aluguel do jogo para o cliente
    - _Receber pagamento_ → O administrador recebe o pagamento do aluguel
    - _Enviar solicitação do jogo_ → Envia para o fornecedor de jogos a solicitação da credencial que da acesso ao jogo
    - _Receber jogo_ → Recebe do fornecedor a credencial de acesso do jogo
    - _Liberar acesso ao jogo_ → Envia para o cliente as credenciais de jogo que recebeu do fornecedor 
    - _Informar o não pagamento_ → Se não houver pagamento por parte do cliente é informado ao cliente sobre o não pagamento e disponibilizado a possibilidade de efetuar o pagamento novamente
    - _Restringir o cliente_ → Se o pagamento não for concluído é restringido o acesso do cliente ao negócio

- **Provedores/empresas de jogos**
    - _Receber solicitação do jogo_ → Recebe do administrador uma solicitação das credenciais de um jogo
    - _Enviar o jogo_ → Envia para o Administrador as credenciais do jogo solicitado

### Informações de entrada e saída de cada atividade de negócio
Abaixo temos um modelo de Diagrama de Atividade para ilustrar as informações de entrada e saída de cada atividade de negócio listas nos tópicos anteriores.

#### Diagrama do fluxo de atividade
<div align="center">
  <img src="https://github.com/diandria/ddl-system/blob/main/img/diagrama-de-atividades-v2.png"/>
</div>
