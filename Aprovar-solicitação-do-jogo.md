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
| Pré-condições | Administrador devidamente logado na plataforma na aba de administração do sistema  |
| Pós-condição | Credencial entregue ao administrador, Estado de ativação da credencial |
| Pontos de Inclusão |  Não Há |
| Pontos de Extensão |  Não Há |

<br>

### Fluxo principal
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
| 1. Administrador acessa a plataforma <br> 2. Administrador busca na plataforma as solicitações pendentes | 3. Sistema mostra todas as solicitações pendentes para o administrador |
| 4. Administrador acessa uma das solicitações com status de pagamento aprovado  |5. Sistema mostra as informações da solicitação (nome do cliente, nome do jogo, duração do aluguel, fornecedores disponíveis) <br> 6. Sistema mostra opção para escolher qual fornecedor escolher|
|7. Administrador seleciona um fornecedor e submete| 8. Sistema solicita o nome do jogo, tempo de uso da credencial, nome e  CPF  do cliente que solicita o jogo e numero de identificação do contrato com o fornecedor.|
| 9. Administrador preenche e submete| 10. Sistema envia para o fornecedor escolhido uma solicitação contendo os dados submetidos <br> 11. Sistema avisa que foi enviado com sucesso ao fornecedor |
|12. Administrador recebe uma notificação que foi enviada com sucesso, a solicitação| 13. Sistema espera a resposta do fornecedor <br> 14. Sistema notifica para o administrador que o fornecedor enviou uma resposta  |
|15. Administrador acessa a resposta do fornecedor <br> |


<br>

### Fluxo alternativo - Passo 3: Fornecedor sem credenciais disponíveis
| Ações do ator | Ações do sistema |
| ------------  | ------------ |
|               | 2. Sistema informa que todas as credenciais possíveis ja está em uso, e que não será possivel fornecer uma nova <br> 3. Sistema pede para que o administrador entre em contato com os fornecedores solicitando maior número de credenciais disponíveis <br> 4. Sistema volta para a tela de pesquisa de fornecedor |


### Fluxo alternativo - Passo 8: Dados inválidos ou faltantes
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|              | 5. Sistema informa ao administrador que os dados estão inválidos<br>6. Sistema continua no passo 7 |
