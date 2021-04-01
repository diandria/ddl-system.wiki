<div align="center">
  <img src="https://i.pinimg.com/originals/b0/1d/b0/b01db07a2e196a4cee5cb18a0c1a86c6.png" />
  <p>Nessa seção temos a especificação de cenário do Caso de Uso: UC003 <b>Fornecer Jogo</b></p>
  <br>
</div>
<a href="https://github.com/diandria/ddl-system/wiki" target="_blank">Home</a> > Especificação de Cenário de Caso de Uso > Fornecer Jogo


## Fornecer Jogo
<br>Nome : _**Leonardo Willers Alves Pinto**_
<br>TIA  : **_41949420_**
### Caso de Uso Fornecer Jogo - Visão Fornecedor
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

<br>

### Fluxo principal
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|  | 1. Sistema envia solicitação para o email do fornecedor. contendo os dados ( Nome do cliente e CPF , tempo de uso da credencial , numero identificação do contrato com a game). |
| 2.Fornecedor acessa a solicitação <br>3.Fornecedor verifica se o contrato ainda está ativo.<br>4.Fornecedor registra os dados do cliente em uma credencial.<br>                                               5.Fornecedor ativa a credencial pelo tempo de uso estipulado pelo cliente.                                         <br>6.Fornecedor envia a credencial para a Gameflix.  |7.Sistema recebe uma notificação , em que teve uma resposta do fornecedor.<br>                                                                                                 8.Sistema registra na base de dados que foram utilizadas mais uma credencial desse fornecedor<br>9.Sistema atualiza o perfil do cliente com a credencial. <br>10.Sistema notifica administrador que foi enviada a credencial e espera a ativação  |


<br>

### Fluxo alternativo - Passo 3: Contrato não está ativo
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
| 2.Fornecedor verifica que o contrato com a Gameflix não está mais ativo e a notifica. | 3.Sistema recebe notificação que o contrato não está ativo e não foi possivel efetuar o cadastro da credencial.<br>4.Sistema atualiza no banco de dados que o fornecedor não está mais ativo.<br>5.Sistema notifica administrador para entrar em contato com fornecedor e com o cliente , avisando que não foi possivel efetuar a credencial. |

### Fluxo alternativo - Passo 5: Solicitação com tempo invalido.
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
| 6.Fornecedor verifica que o tempo pedido pelo cliente é muito maior ou menor do que o permitido no contrato.<br>7.Fornecedor notifica Gameflix do ocorrido , solicitando um novo tempo de uso da credencial.| 8.Sistema recebe notificação que o tempo de uso é invalido.<br>9.Sistema contata administrador para que solicite ao cliente um prazo de utilização valido. |












