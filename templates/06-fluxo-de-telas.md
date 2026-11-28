# 06 | Fluxo de telas

O PetCare terá cinco telas lógicas conectadas, permitindo que o tutor navegue entre o painel inicial, o cadastro de pets, as informações de saúde e os lembretes da rotina de cuidados.

| ID | Tela | Ator | Campos / ações | RF |
|---|---|---|---|---|
| T01 | Entrada do sistema | Tutor | Acessar o aplicativo e seguir para o painel principal. | RF01 |
| T02 | Painel principal | Tutor | Visualizar pets cadastrados, acessar cadastro de pet e consultar lembretes. | RF01, RF03, RF04 |
| T03 | Cadastro de pet | Tutor | Informar nome, espécie, raça e data de nascimento; salvar cadastro. | RF01 |
| T04 | Detalhes do pet | Tutor | Visualizar dados do pet e registrar informações de saúde, como vacinas e consultas. | RF01, RF02 |
| T05 | Rotina de cuidados | Tutor | Criar lembretes de alimentação, medicamentos e consultas; visualizar compromissos organizados por data. | RF03, RF04 |

```mermaid id="petcare06"
flowchart TD
    T01[Entrada do sistema] --> T02[Painel principal]

    T02 -->|Cadastrar pet| T03[Cadastro de pet]
    T03 -->|Dados válidos| T04[Detalhes do pet]
    T03 -->|Dados inválidos| T03

    T02 -->|Selecionar pet| T04
    T04 -->|Registrar saúde| T04

    T02 -->|Acessar rotina| T05[Rotina de cuidados]
    T04 -->|Consultar lembretes| T05

    T05 -->|Criar lembrete| T05
    T05 -->|Voltar| T02
    T04 -->|Voltar| T02
    T02 -->|Sair| T01
```

- **Fluxo principal:** T01 → T02 → T03 → T04 → T05. O tutor acessa o sistema, cadastra um pet, consulta seus detalhes e organiza os lembretes de cuidados.

- **Fluxo alternativo:** Caso o tutor tente cadastrar um pet sem preencher nome ou espécie, o sistema apresenta uma mensagem indicando os campos obrigatórios e mantém o usuário na T03. Após corrigir os dados, o cadastro pode ser concluído.

- **Controle de perfis:** O protótipo terá apenas o perfil Tutor. Ele poderá cadastrar e visualizar seus pets, registrar informações de saúde e gerenciar lembretes. Não haverá perfil de administrador ou painel de gestão nesta versão.

Próximo: [07 - Prompt](07-prompt-canva.md).
