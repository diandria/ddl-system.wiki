<div align="center">
  <img src="https://i.pinimg.com/originals/b0/1d/b0/b01db07a2e196a4cee5cb18a0c1a86c6.png" />
  <p>Nessa seção temos a especificação de cenário do Caso de Uso: UC003 <b>Verificar Solicitação</b></p>
  <br>
</div>
<a href="https://github.com/diandria/ddl-system/wiki" target="_blank">Home</a> > Especificação de Cenário de Caso de Uso > Fornecer Jogo


## Fornecer Jogo
<br>Nome : _**Leonardo Willers Alves Pinto**_
<br>TIA  : **_41949420_**
### Caso de Uso Verificar Solicitação - Visão Administrador
| Identificador | UC003 |
| ------------ | ------------            |
| Nome | Disponibilizar jogo ao cliente|
| Atores | Administrador (Principal) |
| Sumário | - |
| Complexidade | Media |
| Pré-condições | Fornecedor enviar credencial  |
| Pós-condição | Liberar acesso ao cliente |
| Pontos de Inclusão | Não ha  |
| Pontos de Extensão |  Não ha |

<br>

### Fluxo principal
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|1.Administrador acessa notificação enviada pelo sistema que uma nova credencial foi gerada |2.Sistema mostra o cliente que efetuou a compra da credencial , chave de acesso , nome do jogo e tempo de liberação.<br> 3.sistema da a opçao de acessar o perfil do cliente para cadastrar a credencial a um pedido |
| 4.Administrador Acessa perfil do cliente | 5.Sistema mostra perfil do cliente com as solicitações pendentes dos jogos alugados |
| 6.Administrador acessa solicitação para registrar credencial | 7. Sistema solicita credencial e tempo de aluguel |
| 8.Administrador informa e submete | 9. Sistema registra no banco de dados que a credencial está sendo usada e qual seu tempo de duração<br>10. Sistema atualiza status da solicitação feita pelo cliente para concluido <br>11. Sistema notifica o cliente que a jogo está ativo e mostra o seu tempo de duração <br>12. Sistema notifica administrador que a credencial foi registrada com sucesso|





<br>

### Fluxo alternativo - Passo 2: Contrato não está ativo
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
| 2.Fornecedor verifica que o contrato com a Gameflix não está mais ativo e a notifica. | 3.Sistema recebe notificação que o contrato não está ativo e não foi possivel efetuar o cadastro da credencial.<br>4.Sistema atualiza no banco de dados que o fornecedor não está mais ativo.<br>5.Sistema notifica administrador para entrar em contato com fornecedor e com o cliente , avisando que não foi possivel efetuar a credencial. |

### Fluxo alternativo - Passo 4: Solicitação com tempo invalido.
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
| 6.Fornecedor verifica que o tempo pedido pelo cliente é muito maior ou menor do que o permitido no contrato.<br>7.Fornecedor notifica Gameflix do ocorrido , solicitando um novo tempo de uso da credencial.| 8.Sistema recebe notificação que o tempo de uso é invalido.<br>9.Sistema contata administrador para que solicite ao cliente um prazo de utilização valido. |












