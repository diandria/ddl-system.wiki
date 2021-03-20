<div align="center">
  <img src="https://i.pinimg.com/originals/b0/1d/b0/b01db07a2e196a4cee5cb18a0c1a86c6.png" />
  <p>Nessa seção temos a especificação de cenário do Caso de Uso: UC002 <b>Aprovar Solicitação do Jogo</b></p>
  <br>
</div>

<a href="https://github.com/diandria/ddl-system/wiki" target="_blank">Home</a> > Especificação de Cenário de Caso de Uso > Aprovar solicitação do jogo
## Aprovar solicitação do jogo

_**Nome: Daiane da Silva Urias Pereira**_ <br>
_**TIA: 4199227-1**_

### Caso de Uso Aprovar solicitação do jogo - Visão Administrador
| Identificador | UC002 |
| ------------ | ------------ |
| Nome |  Aprovar Solicitação |
| Atores |  Administrador da Gameflix (principal) |
| Sumário | Permitir aprovação na plataforma Gameflix. da solicitação do jogo feita pelo cliente |
| Complexidade | Media  |
| Pré-condições | Administrador devidamente logado na plataforma na aba de administração do sistema  |
| Pós-condição | Credencial entregue ao administrador, Estado de ativação da credencial |
| Pontos de Inclusão |  Não Há |
| Pontos de Extensão |  Não Há |

<br>

### Fluxo principal
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|  |  1. Sistema envia notificação que foi feita uma solicitação de uso de um novo jogo por um cliente|
|2. Administrador acessa a solicitação <br> 3. Administrador busca na plataforma quem é o fornecedor do jogo solicitado| 4. Sistema busca na base de dados os fornecedores, e a quantidade de credenciais que pode ser solicitada para cada fornecedor <br> 5. Sistema envia uma tabela para o administrador com as informações coletadas |
| 6. Administrador seleciona um fornecedor e submete | 7. Sistema irá exibir uma tela pedindo nome do jogo, tempo de uso da credencial, nome e  CPF  do cliente que solicita o jogo e numero de identificação do contrato com o fornecedor. |
| 8. Administrador preenche os campos solicitados e submete| 9. Sistema envia para o fornecedor escolhido uma solicitação contendo os dados submetidos <br> 10. Sistema avisa que foi enviado com sucesso ao fornecedor |
|11. Administrador recebe uma notificação que foi enviada com sucesso, a solicitação| 12. Sistema espera a resposta do fornecedor <br> 13. Sistema notifica para o administrador que o fornecedor enviou uma resposta  |
|14. Administrador acessa a resposta do fornecedor <br> 15. Administrador acessa perfil do cliente para vincular credencial  |16. Sistema exibe perfil do cliente, e exibe campo solicitando o tempo que a credencial irá ficar ativa  |
| 17. Administrador preenche os campos e submete |18. Sistema ativa a credencial para o cliente durante o tempo fornecido <br> 19. Sistema avisa o administrador e o cliente que foi registrado a credencial com sucesso.  | 

<br>

### Fluxo alternativo - Passo 4: Fornecedor sem credenciais disponíveis
| Ações do ator | Ações do sistema |
| ------------  | ------------ |
|               | 2. Sistema informa que todas as credenciais possíveis ja está em uso, e que não será possivel fornecer uma nova <br> 3. Sistema pede para que o administrador entre em contato com os fornecedores solicitando maior número de credenciais disponíveis <br> 4. Sistema volta para a tela de pesquisa de fornecedor |


### Fluxo alternativo - Passo 9: Dados inválidos ou faltantes
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|              | 5. Sistema informa ao administrador que os dados estão inválidos<br>6. Sistema continua no passo 8 |
