<div align="center">
  <img src="https://i.pinimg.com/originals/b0/1d/b0/b01db07a2e196a4cee5cb18a0c1a86c6.png" />
  <p>Nessa seção temos o detalhamento para a construção do Diagrama do Caso de Uso</p>
  <br>
</div>

<a href="https://github.com/diandria/ddl-system/wiki" target="_blank">Home</a> > Construção do Diagrama de Caso de Uso
## Construção do Diagrama de Caso de Uso

### Identificação dos atores

Para a criação desse diagrama de caso de uso teremos como atores:
- **Cliente**
- **Administrador**
- **Fornecedor de jogos**

### Listagem dos processos para cada ator

Para cada ator do nosso diagrama temos os seguintes processos:
- **Cliente:**
    - Solicitar Jogo
- **Administrador:**
    - Aprovar Solicitação
    - Solicitar Credencial
- **Fornecedor de jogos:**
    - Fornecer credencial do jogo

### Dicionário de dados

No dicionário de dados abaixo temos uma descrição resumida dos atores e de seus usos

#### Atores
| Ator  | Descrição  |
| ------------ | ------------ |
| Cliente  | Usuários que vão usar do negócio para ter acesso aos jogos |
|  Administrador | Funcionário da Gameflix que irá gerenciar os pedidos |
|  Fornecedor de jogos | Empresa que possui parceria com a empresa, que irá disponibilizar as credenciais dos jogos|

#### Usos
| Uso | Descrição  |
| ------------ | ------------ |
| Solicitar jogo | O cliente irá escolher um dos jogos para alugar, e irá preencher uma solicitação que será encaminhado para o administrador do Gameflix |
| Aprovar solicitação do jogo | O administrador irá receber uma solicitação do cliente, a partir dai irá verificar se o jogo solicitado esta em seu catalogo, se estiver irá solicitar o jogo ao fornecedor de jogos, que retornará com a credencial e o administrador irá repassar essa credencial para o cliente |
| Liberar o jogo para o cliente | O administrador irá receber por parte da empresa fornecedora de jogos a credencial do jogo solicitado pelo cliente e irá repassar essa credencial para o cliente. Servindo de intermediario. |
| Fornecer credencial | O fornecedor irá receber a solicitação da liberação, e irá liberar a credencial solicitada repassando-a para o administrador|


### Diagrama de caso de uso
<div align="center">
  <img src="https://github.com/diandria/ddl-system/blob/main/img/diagrama-de-caso-de-uso.png"/>
</div>
