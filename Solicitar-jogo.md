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
| Nome | Solicitar afiliação |
| Atores | Cliente (principal) |
| Sumário | Permite que o cliente solicite a credencial de um jogo na plataforma Gameflix |
| Complexidade | Alto |
| Pré-condições | O cliente deve estar registrado e logado na plataforma |
| Pós-condição | Credenciais de acesso ao jogo; informações do tempo máximo de utilização do jogo |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |

<br>

### Fluxo principal
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
| 1. Cliente informa suas credenciais | 2. O sistema busca as credenciais no banco de dados validando as credenciais do cliente. <br>3. O sistema solicita o nome do jogo |
| 4. Cliente informa o nome do jogo | 5. Sistema busca do jogo informado no banco de dados<br> 6. Sistema exibe as opções de jogos encontrados<br> 7. Sistema pede para que o cliente escolha um dos jogos exibidos |
| 8. Cliente informa o jogo escolhido| 9. Sistema solicita a quantidade de tempo do aluguel|
| 10. Cliente informa o tempo que deseja alugar o jogo | 11. Sistema calcula do valor do aluguel com base na quantidade de dias informada pelo cliente<br>12. Sistema exibe para o cliente a informação do preço do aluguel do jogo |
| 13. Cliente aceita o valor | 14. Sistema armazena o pedido de aluguel no banco de dados<br> 15. Sistema exibe para o cliente um formulário solicitando informações de pagamento (Forma de pagamento, Nome, Número do cartão) |
| 16. Cliente preenche as informações de pagamento | 17. Sistema valida os dados<br> 18. Sistema envia uma notificação com a solicitação para o administrador  |

<br>

### Fluxo alternativo - Passo 5: _Jogo não encontrado_
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|  | 5. O sistema informa que o jogo informado pelo usuário não existe no catalogo<br> 6. Sistema pede para que o usuário verifique a ortografia<br> 7. Sistema volta a partir do passo 3 |

### Fluxo alternativo - Passo 6: _Dados incorretos ou inválidos_
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|  | 6. O sistema informa que os dados estão incorretos<br> 7. Sistema volta para passo 3 |

### Fluxo alternativo - Passo 11: _O cliente não dá o aceite no valor do aluguel_
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
| 11. O usuário não da aceite no valor | 12. Sistema irá volta a partir passo 7 |

### Fluxo alternativo - Passo 15: _Dados incorretos ou inválidos_
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|  | 15. O sistema sistema informa que os dados estão incorretos<br> 6. Sistema volta para passo 13 |

### Fluxo alternativo - Passo 17: _Pagamento não é concluído_
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|  | 17. Sistema reconhece que pagamento não foi efetivado<br> 18. Sistema exibe a informação para o usuário "Transação não autorizada"<br> 19. Sistema volta a partir do passo 13 |