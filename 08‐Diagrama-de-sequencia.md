# Diagrama de sequência Cadastro de Empresa

```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema

    Note over Usuário, Sistema: Usuário acessa o sistema

    Usuário->>Sistema: Iniciar Cadastro de Empresa
    activate Sistema
    Sistema-->>Usuário: Formulário de Cadastro

    Usuário->>Sistema: Preencher Dados da Empresa
    Usuário->>Sistema: Selecionar Ramo de Atividade
    Sistema->>Sistema: Validação dos Dados
    alt Dados Válidos
        Sistema-->>Usuário: Dados Validados com Sucesso
        Usuário->>Sistema: Confirmar Cadastro
        Sistema-->>Sistema: Salvar Empresa no Banco de Dados
        Sistema-->>Usuário: Empresa Cadastrada com Sucesso
    else Dados Inválidos
        Sistema-->>Usuário: Dados incorretos. Tente Novamente.
    end

    Usuário->>Sistema: Editar Cadastro da Empresa
    Sistema-->>Usuário: Formulário de Edição com Dados Atuais

    Usuário->>Sistema: Atualizar Dados da Empresa
    Sistema->>Sistema: Validação dos Dados
    alt Dados Válidos
        Sistema-->>Usuário: Dados Validados com Sucesso
        Usuário->>Sistema: Confirmar Atualização
        Sistema-->>Sistema: Atualizar Dados da Empresa no Banco de Dados
        Sistema-->>Usuário: Dados da Empresa Atualizados com Sucesso
    else Dados Inválidos
        Sistema-->>Usuário: Dados incorretos. Tente Novamente.
    end

    Note over Usuário, Sistema: Usuário finaliza a interação
    deactivate Sistema