<div align="center">
  <img src="https://i.pinimg.com/originals/b0/1d/b0/b01db07a2e196a4cee5cb18a0c1a86c6.png" />
  <p>Nessa seção temos a especificação de cenário do Caso de Uso: UC001 <b>Solicitar jogo</b></p>
  <br>
</div>

<a href="https://github.com/diandria/ddl-system/wiki" target="_blank">Home</a> > Especificação de Cenário de Caso de Uso > Solicitar jogo
## Solicitar jogo

_**Nome: Diandria Xavier Ferreira**_ <br>
_**TIA: 3190751-2**_

### Caso de Uso Solicitar jogo - Visão _cliente_
| Identificador | UC001 |
| ------------ | ------------ |
| Nome | Solicitar jogo |
| Atores | Cliente (principal) |
| Sumário | Permite que o cliente solicite o aluguel de um jogo na plataforma Gameflix |
| Complexidade | Alto |
| Pré-condições | O cliente deve estar logado na plataforma |
| Pós-condição | Solicitação de aluguel do jogo gerada |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |

<br>

### Fluxo principal
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|  | 1. O sistema solicita o nome do jogo |
| 2. Cliente informa o nome do jogo | 3. Sistema busca do jogo informado no banco de dados<br> 4. Sistema exibe as opções de jogos encontrados<br> 5. Sistema pede para que o cliente escolha um dos jogos exibidos |
| 6. Cliente informa o jogo escolhido| 7. Sistema solicita a quantidade de tempo do aluguel|
| 8. Cliente informa o tempo que deseja alugar o jogo | 9. Sistema calcula do valor do aluguel com base na quantidade de dias informada pelo cliente<br>10. Sistema exibe para o cliente a informação do preço do aluguel do jogo |
| 11. Cliente aceita o valor | 12. Sistema armazena o pedido de aluguel no banco de dados<br> 13. Sistema exibe para o cliente um formulário solicitando informações de pagamento (Forma de pagamento, Nome, Número do cartão) |
| 14. Cliente preenche as informações de pagamento | 15. Sistema valida os dados<br> 16. Sistema envia uma notificação com a solicitação para o administrador  |

<br>

### Fluxo alternativo - Passo 3: _Jogo não encontrado_
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|  | 4. O sistema informa que o jogo informado pelo usuário não existe no catalogo<br> 5. Sistema pede para que o usuário verifique a ortografia<br> 6. Sistema volta a partir do passo 2 |

### Fluxo alternativo - Passo 11: _O cliente não dá o aceite no valor do aluguel_
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
| 11. O usuário não da aceite no valor | 12. Sistema irá volta a partir passo 8 |

### Fluxo alternativo - Passo 15: _Dados incorretos ou inválidos_
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|  | 15. O sistema sistema informa que os dados estão incorretos<br> 16. Sistema volta para passo 13 |