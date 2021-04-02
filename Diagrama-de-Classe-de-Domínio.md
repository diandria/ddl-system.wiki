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
  <img src="https://github.com/diandria/ddl-system/blob/main/img/desenho-gameflix-Page-6.png"/>
</div>

## Dicionário - Identidade Conceitual das Classes

<h3><b> Jogo </b></h3>

  - A classe Jogo representa o jogo que irá ser alugado por um cliente, onde terá os atributos: Nome, Quantidade, Fornecedores; 
<h4>  Descrição dos Atributos da Classe Jogo </h4>

| Atributos | Descrição |
| ------------- | ------------- |
| Nome | Nome do jogo que será alugado |
| Quantidade | Um jogo pode ter várias copias, sendo assim este atributo representa a quantidade de jogos disponíveis ainda para ser alugado|
|Fornecedores | Um jogo pode ter diferentes fornecedores, este atributo é uma lista dos possíveis fornecedores que estão disponíveis para solicitar a credencial do jogo.|
<h4>  Multiplicidade da Classe Jogo </h4>

  - O jogo pode,  por ter várias copias, pertencer a vários alugueis diferentes, porém um aluguel só tem um jogo; 
  - O mesmo precisa de uma credencial para ser ativada. Um jogo, por ter várias copias, pode ter várias credenciais, porém uma credencial é única para cada cópia do jogo.


<h3><b> Aluguel </b></h3>

  - A classe aluguel representa a reserva do cliente de um jogo,  onde terá os atributos: Valor, Cliente; 
<h4>  Descrição dos Atributos da Classe Aluguel </h4>

| Atributos | Descrição |
| ------------- | ------------- |
| Valor | O aluguel tem um valor que deve ser pago pelo cliente, este atributo representa este valor. |
| Cliente | Um aluguel está atrelado a um cliente, que deseja reservar um jogo,  este atributo representa o nome do cliente. |

<h4>  Multiplicidade da Classe Aluguel </h4>

  - Para cada solicitação de jogo feita pelo cliente terá um aluguel diferente, porém um jogo, por ter diferentes copias, pode solicitar vários alugueis.


<h3><b> Credencial </b></h3>

  - A classe credencial representa a chave de acesso para liberar uma cópia de um jogo,  onde terá os atributos: Token, Duração, Cliente, Fornecedor;
<h4>  Descrição dos Atributos da Classe Credencial </h4>

| Atributos | Descrição |
| ------------- | ------------- |
| Token | Para liberar o jogo é necessário uma chave de acesso que será registrada na plataforma. Este  atributo representa esta chave. |
| Duração  | A liberação do jogo terá uma duração especifica, solicitada pelo cliente. Este atributo representa quanto tempo o jogo ficará ativo para o cliente que fez o aluguel.  |
| Cliente | O jogo será liberado para um cliente especifico que fez a solicitação do aluguel, na credencial temos a identificação deste cliente, representado por este atributo.  |
|Fornecedor   | Por um jogo ter vários fornecedores diferentes, a credencial que ativara uma copia do jogo deve ter especificado qual fornecedor liberou aquela chave de acesso, este atributo representa a identificação do fornecedor |

<h4>  Multiplicidade da Classe Credencial </h4>

  - A credencial será referente a um e somente uma cópia do jogo
  - Um jogo, por ter várias copias,  poderá ter varias credenciais

