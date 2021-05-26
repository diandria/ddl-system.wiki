<div align="center">
  <img src="https://i.pinimg.com/originals/b0/1d/b0/b01db07a2e196a4cee5cb18a0c1a86c6.png" />
  <p>Nessa seção temos a especificação de cenário do Caso de Uso: UC003 <b>Disponibilizar jogo para o cliente</b></p>
  <br>
</div>
<a href="https://github.com/diandria/ddl-system/wiki" target="_blank">Home</a> > Especificação de Cenário de Caso de Uso > Disponibilizar jogo para o cliente


## Disponibilizar jogo para o cliente
<br>Nome : _**Leonardo Willers Alves Pinto**_
<br>TIA  : **_41949420_**
### Caso de Uso Disponibilizar jogo para o cliente - Visão Administrador
| Identificador | UC003 |
| ------------ | ------------            |
| Nome | Disponibilizar jogo ao cliente|
| Atores | Administrador (Principal) |
| Sumário |Administrador Verifica credencial e libera o jogo para o cliente |
| Complexidade | Media |
| Pré-condições | Fornecedor enviar credencial  |
| Pós-condição | Liberar acesso ao cliente |
| Pontos de Inclusão | Não ha  |
| Pontos de Extensão |  Não ha |

<br>

### Fluxo principal
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|1.Administrador verifica que há notificação, enviada pelo sistema, que uma nova credencial foi gerada <br> 2. Administrador busca na plataforma as solicitações feitas  para o fornecedor com credencial gerada|3.Sistema mostra, para o administrador, todas as solicitações feita para o fornecedor com status de credenciais geradas. |
|4. Administrador acessa uma das solicitações esperando liberação. |5.Sistema mostra informações(nome e ano do jogo, numero do pedido, fornecedor, periodo e preço de aluguel e a credencial de liberação ) da solicitação de credencial selecionada.|
|6.Administrador verifica se os dados estão corretos <br> 7.Administrador acessa a opção para registrar a credencial|8. Sistema registra no banco de dados que a credencial está sendo usada e qual seu tempo de duração<br>9. Sistema atualiza status da solicitação feita pelo cliente para concluído <br>10. Sistema notifica o cliente que a jogo está ativo e mostra o seu tempo de duração <br>11. Sistema notifica administrador que a credencial foi registrada com sucesso|


<br>

### Fluxo alternativo - Passo 6: Administrador verifica que a credencial está incorreta
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|6.Administrador verifica que a credencial está incorreta <br> 7.Administrador acessa a opção de entrar em contato com o fornecedor  |8.Sistema solicita para o administrador quais informações estão incorretas <br>|
|9.Administrador submete |10.Sistema envia uma notificação para o fornecedor sobre os dados incorretos <br> 11.Sistema notifica para administrador que entrou em contato com o fornecedor |














