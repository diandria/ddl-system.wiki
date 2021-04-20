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
|1.Administrador acessa notificação enviada pelo sistema que uma nova credencial foi gerada |2.Sistema mostra o cliente que efetuou a compra da credencial , chave de acesso , nome do jogo e tempo de liberação.<br> 3.Sistema da a opçao de acessar o perfil do cliente para cadastrar a credencial a um pedido <br>4.sistema da opção para entrar em contato com o fornecedor|
|5.Administrador verifica se os dados estão corretos <br> 6.Administrador acessa a opção para entrar no perfil do cliente para cadrastar uma credencial a um pedido  | 7.Sistema mostra perfil do cliente com as solicitações pendentes dos jogos alugados |
| 8.Administrador acessa solicitação para registrar credencial | 9. Sistema solicita credencial e tempo de aluguel |
| 10.Administrador informa e submete | 11. Sistema registra no banco de dados que a credencial está sendo usada e qual seu tempo de duração<br>10. Sistema atualiza status da solicitação feita pelo cliente para concluido <br>12. Sistema notifica o cliente que a jogo está ativo e mostra o seu tempo de duração <br>13. Sistema notifica administrador que a credencial foi registrada com sucesso|





<br>

### Fluxo alternativo - Passo 5: Administrador verifica que a credencial está incorreta
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|5.Administrador verifica que a credencial está incorreta <br> 6.Administrador acessa a opção de entrar em contato com o fornecedor  |7.Sistema solicita para o administrador quais informações estão incorretas <br>|
|8.Administrador submete |9.Sistema envia uma notificação para o fornecedor sobre os dados incorretos <br> 10.Sistema notifica para administrador que entrou em contato com o fornecedor |














