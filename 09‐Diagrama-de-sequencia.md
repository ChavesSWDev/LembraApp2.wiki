# Diagrama de sequência Cadastro de Empresa

```mermaid
sequenceDiagram
    participant User as Usuário
    participant App as Aplicação
    participant Database as Banco de Dados
    participant Menu as Menu Inicial
    participant Services as Serviços

    User->>App: Abrir aplicação
    App->>Menu: Exibir tela de menu inicial
    User->>Menu: Selecionar "Criar Agendamento"
    App->>User: Tela de criação de agendamento
    User->>App: Preencher campos
    Note right of User: Nome: [Nome do Usuário]<br>Telefone: [Número de Telefone]<br>Data: [Data do Agendamento]<br>Horário: [Horário do Agendamento]<br>Serviços: [Serviços Desejados]
    User->>App: Clicar em "Realizar Agendamento"
    App->>Database: Salvar Agendamento
    Note right of Database: Tabela "Agendamento"<br>Nome: [Nome do Usuário]<br>Telefone: [Número de Telefone]<br>Data: [Data do Agendamento]<br>Horário: [Horário do Agendamento]<br>Serviços: [Serviços Desejados]
    Database-->>App: Confirmação de armazenamento
    App->>User: Redirecionar para a tela de menu inicial