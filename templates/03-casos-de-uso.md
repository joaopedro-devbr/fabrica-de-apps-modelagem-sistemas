# 03 | Modelagem funcional - Casos de uso

Mermaid não possui uma notação UML nativa de casos de uso; o flowchart abaixo representa atores, associações e limite do sistema em formato didático. As associações representam quais atores participam de cada funcionalidade.

## Diagrama de casos de uso

```mermaid
flowchart LR
    A[Tutor]

    subgraph S[PetCare]
        UC01([UC01 - Cadastrar pet])
        UC02([UC02 - Registrar informações de saúde])
        UC03([UC03 - Gerenciar lembretes])
        UC04([UC04 - Visualizar rotina de cuidados])
    end

    A --- UC01
    A --- UC02
    A --- UC03
    A --- UC04
```

## Tabela de casos de uso

| Caso de uso | Ator(es) | RF | Resultado |
|---|---|---|---|
| UC01 | Tutor | RF01 | Animal cadastrado e disponível na lista de pets. |
| UC02 | Tutor | RF02 | Informações de saúde e vacinação registradas e disponíveis para consulta. |
| UC03 | Tutor | RF03 | Lembrete cadastrado e exibido na lista de compromissos. |
| UC04 | Tutor | RF04 | Rotina de cuidados apresentada de forma organizada por data. |

## Detalhamento do caso principal

- **Caso de uso:** UC01 — Cadastrar pet
- **Pré-condição:** O tutor está na tela inicial do PetCare.
- **Fluxo principal:**
  1. O tutor seleciona a opção “Cadastrar pet”.
  2. O sistema apresenta o formulário de cadastro.
  3. O tutor informa o nome e a espécie do animal, além dos demais dados disponíveis.
  4. O tutor seleciona a opção “Salvar”.
  5. O sistema valida os campos obrigatórios.
  6. O sistema registra o animal e apresenta uma confirmação.
- **Fluxo alternativo:** Se o nome ou a espécie não forem informados, o sistema impede o cadastro e apresenta uma mensagem indicando os campos obrigatórios.
- **Pós-condição:** O pet fica cadastrado e aparece na lista de animais do tutor.

Próximo: [04 - Classes](04-classes.md).
