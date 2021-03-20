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
| 1. Cliente informa seu email e senha e loga na plataforma | 2. O sistema busca por email e senha no banco de dados a fim de buscar o cadastro do cliente. <br>3. O sistema exibe na tela um campo perguntando o nome do jogo |
| 4. Cliente preenche o campo e clica no botão 'Avançar' | 5. Sistema irá fazer a busca do jogo no banco de dados<br> 6. Sistemas ira fazer a validação dos dados<br> 7. Sistema irá exibir para o cliente uma tela perguntando a quantidade de tempo que deseja alugar o jogo |
| 8. Cliente preenche o campo e clica no botão 'Avançar' | 9. Sistema ira realizar o calculo do valor do aluguel com base na quantidade de dias informada pelo usuário<br>10. Sistema irá exibir para o cliente a informação do preço do aluguel do jogo |
| 11. Cliente irá dar o aceito no valor | 12. Sistema irá armazenar o pedido de aluguel no banco de dado<br> 13. Sistema irá exibir para o cliente um formulário solicitando informações de pagamento (Forma de pagamento, Nome, Número do cartão) |
| 14. Cliente irá preencher formulário de informações de pagamento e submeter | 15. Sistema irá validar os dados<br> 16. Sistemas irá aguardar aprovação do pagamento<br> 17. Sistema irá exibir para o cliente "Pedido pendente"<br> 18. Sistema irá fazer a solicitação para o fornecedor, que irá retornar nas credenciais<br> 19. Sistema irá exibir para o usuário as credenciais de acesso e informações do tempo de uso |
| 20. Cliente recebe as credenciais de acesso |  |

<br>

### Fluxo alternativo - Passo 5: _Jogo não encontrado_
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|  | 5. O sistema informa que o jogo informado pelo usuário não existe no catalogo<br> 6. Sistema pede para que o usuário verifique a ortografia<br> 7. Sistema volta a partir do passo 3 |

### Fluxo alternativo - Passo 6: _Dados incorretos ou inválidos_
| Ações do ator | Ações do sistema |
| ------------ | ------------ |
|  | 5. O sistema sistema informa que os dados estão incorretos<br> 6. Sistema volta para passo 3 |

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