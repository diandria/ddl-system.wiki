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
    - Verificar Status da Solicitação

- **Administrador:**
    - Verificar Solicitação
    - Restringir Cliente
    - Solicitar Credencial
    - Verificar Disponibilidade dos Jogos
    - Enviar Jogo para o Cliente

- **Fornecedor de jogos:**
    - Fornecer credencial do jogo

### Dicionário de dados

No dicionário de dados abaixo temos uma descrição resumida dos atores e de seus usos

#### Atores
| Ator  | Descrição  |
| ------------ | ------------ |
|  Cliente  | Usuários que vão usar do negócio para ter acesso aos jogos |
|  Administrador | Funcionário da Gameflix que irá gerenciar os pedidos |
|  Fornecedor de jogos | Empresa que possui parceria com a empresa, que irá disponibilizar as credenciais dos jogos|

#### Usos
| Uso | Descrição  |
| ------------ | ------------ |
| Solicitar Jogo | O cliente irá escolher um dos jogos para alugar, e irá preencher uma solicitação que será encaminhado para o administrador do Gameflix, será feita uma solicitação de pagamento o qual deve escolher ou não pagar |
|Verificar Status da Solicitação| O cliente tem a opção de verificar o status de sua solicitação|
| Verificar Solicitação| O administrador pode a qualquer momento verificar as solicitações dos clientes feitas |
|Restringir Cliente | Ao verificar que não foi realizado o pagamento do aluguel o administrador pode restringir o cliente|
|Solicitar Credencial| Administrador pode solicitar uma credencial de acesso para um jogo, a um dos fornecedores parceiros |
|Enviar Jogo para o Cliente| Ao ter uma credencial de acesso para um jogo, o administrador pode ativar para o cliente e disponibilizar o acesso|
|Verificar Disponibilidade dos Jogos| O administrador pode verificar a qualquer momento quais jogos estão ou não disponíveis na plataforma|
| Fornecer credencial | O fornecedor irá receber a solicitação da liberação, e irá liberar a credencial solicitada repassando-a para o administrador|


### Diagrama de caso de uso
<div align="center">
  <img src="https://github.com/diandria/ddl-system/blob/main/img/caso-de-uso-atualização.jpeg"/>
</div>
