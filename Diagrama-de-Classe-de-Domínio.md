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

### Diagrama de Classe de Domínio
<div align="center">
  <img src="https://github.com/diandria/ddl-system/blob/main/img/desenho-gameflix-Page-6.png"/>
</div>

### Dicionário - Identidade Conceitual das Classes

- <b> Jogo </b>
    -A classe Jogo representa o jogo que irá ser alugado por um cliente, onde terá os atributos: Nome, Quantidade, Fornecedores; 
| Identificador | UC003 |
| ------------ | ------------            |
| Nome | Fornecer Credencial             |
| Atores |Fornecedor de Jogos (Principal)|
| Sumário | Permitir que as credencias dos jogos sejam liberadas para serem utilizadas na plataforma Gameflix|
| Complexidade | Media |
| Pré-condições | O fornecedor precisa ter um contrato com a Gameflix.  |
| Pós-condição | O fornecedor entrega a credencial registrada. |
| Pontos de Inclusão | Não ha  |
| Pontos de Extensão |  Não ha |

| Atributos | Descrição |
| Nome | Nome do jogo que será alugado |
| Quantidade | Um jogo pode ter várias copias, sendo assim este atributo representa a quantidade de jogos disponíveis ainda para ser alugado|
|Fornecedores | Um jogo pode ter diferentes fornecedores, este atributo é uma lista dos possíveis fornecedores que estão disponíveis para solicitar a credencial do jogo.|
<br>
    - <b> <i> Multiplicidade </i> </b>  
         - O jogo pode,  por ter várias copias, pertencer a vários alugueis diferentes, porém um aluguel so tem um jogo; ;
         - O mesmo precisa de uma credencial para ser ativada. Um jogo, por ter várias copias, pode ter várias credenciais, porém uma credencial é única para cada cópia do jogo.

- <b> Aluguel </b>
    - O aluguel é a solicitação do cliente, onde terá um  valor a ser pago e o cliente que solicitou; 
    - Para cada solicitação de jogo feita pelo cliente terá um aluguel diferente, porém um jogo pode solicitar vários alugueis.

- <b> Credencial </b>
    - A credencial terá como atributos, um token de acesso, duração da ativação do jogo, o cliente que irá receber o jogo, e o fornecedor que forneceu esse jogo; 
    - A credencial será referente a um e somente uma cópia do jogo;
    - Um jogo, por ter várias copias, poderá ter varias credenciais;

