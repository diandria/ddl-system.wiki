<div align="center">
  <img src="https://i.pinimg.com/originals/b0/1d/b0/b01db07a2e196a4cee5cb18a0c1a86c6.png" />
  <p>Nessa seção temos a especificação de cenário do Caso de Uso: UC002 <b>Solicitar Credencial</b></p>
  <br>
</div>

<a href="https://github.com/diandria/ddl-system/wiki" target="_blank">Home</a> > Especificação de Cenário de Caso de Uso > Solicitar Credencial
## Solicitar Credencial

_**Nome: Daiane da Silva Urias Pereira**_ <br>
_**TIA: 4199227-1**_

### Caso de Uso Solicitar Credencial - Visão Administrador
| Identificador | UC002 |
| ------------ | ------------ |
| Nome |  Solicitar Credencial |
| Atores |  Administrador da Gameflix (principal) |
| Sumário | Permitir aprovação na plataforma Gameflix. da solicitação do jogo feita pelo cliente |
| Complexidade | Media  |
| Pré-condições | Usuário que acessar deve estar devidamente cadastrado no sistema como administrador |
| Pós-condição |Enviar solicitação de credencial ao fornecedor |
| Pontos de Inclusão |  Não Há |
| Pontos de Extensão |  Não Há |

<br>

### Fluxo principal
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
| 1. Administrador acessa a plataforma <br> 2. Administrador busca na plataforma as solicitações pendentes | 3. Sistema mostra todas as solicitações pendentes para o administrador |
| 4. Administrador acessa uma das solicitações com status de pagamento aprovado  |5. Sistema mostra as informações da solicitação (nome do cliente, CPF, nome do jogo, duração do aluguel, fornecedores disponíveis) <br>6. Sistema mostra opção para escolher um dos fornecedores disponíveis|
|7. Administrador seleciona um fornecedor e submete|8. Sistema exibe os dados do fornecedor escolhido <br>  |
 9.Adminstrador confirma e submete|10. Sistema preenche os dados de solicitação de credencial(nome do cliente, CPF, nome do jogo, duração do aluguel, fornecedor escolhido)<br>11. SIstema armazena o pedido de solicitação no banco de dados <br> 12.Sistema solicita confirmação de solicitação <br> 13.Sistema envia para o fornecedor escolhido uma solicitação contendo os dados <br> 14. Sistema avisa que foi enviado com sucesso a solicitação ao fornecedor |

<br>

### Fluxo alternativo - Passo 2: Não contém solicitações pendentes
| Ações do ator | Ações do sistema |
| ------------  | ------------ |
|  2. Administrador busca na plataforma as solicitações pendentes | 3. Sistema informa que não contém nenhuma solicitação pendente | 
|4. Administrador sai da plataforma||

### Fluxo alternativo - Passo 4: Não contem solicitações com status de pagamento aprovado
| Ações do ator | Ações do sistema |
| ------------  | ------------ |
|  4. Administrador não encontra solicitações com status de pagamento aprovado <br> 5. Administrador sai da plataforma| |

