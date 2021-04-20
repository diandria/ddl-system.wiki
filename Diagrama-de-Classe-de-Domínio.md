<div align="center">
  <img src="https://i.pinimg.com/originals/b0/1d/b0/b01db07a2e196a4cee5cb18a0c1a86c6.png" />
  <p>Nessa seção temos o Diagrama de Classe de Domínio</p>
  <br>
</div>

<a href="https://github.com/diandria/ddl-system/wiki" target="_blank">Home</a> > Diagrama de Classe de Domínio

## Diagrama de Classe de Domínio

### Substantivos utilizados
Para a criação das classes analisamos o nosso cenário de negócio e separamos os substantivos:
- jogo
- aluguel
- quantidade de jogos
- preço do aluguel
- tempo máximo e mínimo de aluguel
- credencial do jogo/chave de acesso
- cliente
- fornecedor

### Diagrama de Classe de Domínio
<div align="center">
  <img src="https://github.com/diandria/ddl-system/blob/main/img/diagrama-de-classe.png"/>
</div>

## Dicionário - Identidade Conceitual das Classes

<h3><b> Jogo </b></h3>

  - A classe Jogo representa o jogo que irá ser alugado por um cliente, onde terá os atributos: Nome e Quantidade; 
<h4>  Descrição dos Atributos da Classe Jogo </h4>

| Atributos | Descrição |
| ------------- | ------------- |
| Nome | Nome do jogo que será alugado |
| Quantidade | Um jogo pode ter várias copias, sendo assim este atributo representa a quantidade de jogos disponíveis ainda para ser alugado|


<h3><b> Aluguel </b></h3>

  - A classe aluguel representa a reserva do cliente de um jogo,  onde terá os atributos: Valor e Data de Criação; 
<h4>  Descrição dos Atributos da Classe Aluguel </h4>

| Atributos | Descrição |
| ------------- | ------------- |
| Valor | O aluguel tem um valor que deve ser pago pelo cliente, este atributo representa este valor. |
| Data de Criação| Um aluguel quando gerado é armazenado o dia que foi feita a solicitação de aluguel. |


<h3><b> Credencial </b></h3>

  - A classe credencial representa a chave de acesso para liberar uma cópia de um jogo,  onde terá os atributos: Token, Duração e Data de Ativação;
<h4>  Descrição dos Atributos da Classe Credencial </h4>

| Atributos | Descrição |
| ------------- | ------------- |
| Token | Para liberar o jogo é necessário uma chave de acesso que será registrada na plataforma. Este  atributo representa esta chave. |
| Duração  | A liberação do jogo terá uma duração especifica, solicitada pelo cliente. Este atributo representa quanto tempo o jogo ficará ativo para o cliente que fez o aluguel.  |
| Data de Ativação | Quando o administrador libera o jogo ao cliente vinculando a credencial, é gerado uma data de ativação |



<h3><b> Fornecedor </b></h3>

  - A classe fornecedor representa os fornecedores de jogos que o sistema tem parceria para gerar as chaves de ativação, onde terá os atributos: Nome, Email  e Contrato;
<h4>  Descrição dos Atributos da Classe Credencial </h4>

| Atributos | Descrição |
| ------------- | ------------- |
| Nome| Nome do fornecedor |
| Email| Endereço eletrônico do fornecedor para entrar em contato quanto necessário|
| Contrato | Número do contrato ativo de parceria entre a Gameflix e o fornecedor|


<h3><b> Cliente </b></h3>

  - A classe cliente representa os clientes que solicitam acesso aos jogos para a Gameflix, onde terá os atributos: Nome, CPF, Email e Senha;
<h4>  Descrição dos Atributos da Classe Credencial </h4>

| Atributos | Descrição |
| ------------- | ------------- |
| Nome| Nome do cliente|
| CPF| Numero de CPF do cliente|
| Email | Endereço eletrônico do cliente logar na plataforma e entrar em contato caso necessário|
|Senha| Senha eletrônica para o cliente logar na plataforma |

<h2> Multiplicidades </h2>

  - O jogo pode,  por ter várias copias, pertencer a vários alugueis diferentes, porém um aluguel só tem um jogo; 
  - O mesmo precisa de uma credencial para ser ativada. Um jogo, por ter várias copias, pode ter várias credenciais, porém uma credencial é única para cada cópia do jogo;
  - Um jogo esta vinculado a um ou mais fornecedores, que podem liberar o acesso. E os fornecedores por sua vez, podem dar acesso a vários jogos;
  - Um fornecedor pode gerar várias credencias diferentes, para diferentes copias dos jogos, porém cada credencial gerada esta vinculada a apenas um fornecedor especifico.
  
<br>
 
  - Para cada solicitação de jogo feita pelo cliente terá um aluguel diferente, porém um jogo, por ter diferentes copias, pode ter vinculado a ele vários alugueis de diferentes clientes;
  - Um aluguel sempre é referente a um único jogo, porém um jogo, por ter várias copias diferentes, pode estar vinculado a diferentes alugueis;
  - Um aluguel gera uma credencial para ativação do jogo escolhido, e cada credencial gerada estará atrelada somente a aquele aluguel;

