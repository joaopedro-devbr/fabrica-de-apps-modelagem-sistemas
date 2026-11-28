# 04 | Modelagem estrutural - Classes

O modelo estrutural do PetCare é composto pelas classes Tutor, Pet, InformaçãoSaúde e Lembrete. Cada classe representa uma parte importante do sistema, permitindo cadastrar animais, registrar informações de saúde e organizar lembretes da rotina de cuidados.

```mermaid
classDiagram
    class Tutor {
        +int id
        +String nome
        +String email
    }

    class Pet {
        +int id
        +String nome
        +String especie
        +String raca
        +Date dataNascimento
    }

    class InformacaoSaude {
        +int id
        +String descricao
        +String tipo
        +Date dataRegistro
    }

    class Lembrete {
        +int id
        +String descricao
        +String tipo
        +Date data
        +String horario
        +String status
    }

    Tutor "1" -- "0..*" Pet : cadastra
    Pet "1" -- "0..*" InformacaoSaude : possui
    Pet "1" -- "0..*" Lembrete : possui
```

| Classe | Responsabilidade | RF atendidos |
|---|---|---|
| Tutor | Representar a pessoa responsável pelos pets cadastrados no sistema. | RF01, RF02, RF03, RF04 |
| Pet | Armazenar os dados dos animais cadastrados. | RF01 |
| InformacaoSaude | Registrar informações de saúde, como vacinas e consultas. | RF02 |
| Lembrete | Armazenar lembretes de alimentação, medicamentos e consultas, permitindo visualizar a rotina de cuidados. | RF03, RF04 |

**Explique as multiplicidades:**

Um Tutor pode cadastrar nenhum ou vários pets, enquanto cada Pet pertence a um único Tutor. Um Pet pode possuir nenhuma ou várias informações de saúde, e cada informação de saúde pertence a um único Pet. Da mesma forma, um Pet pode possuir nenhum ou vários lembretes, e cada lembrete está associado a um único Pet.

A multiplicidade `1` representa uma única ocorrência obrigatória, enquanto `0..*` representa zero ou várias ocorrências.

Próximo: [05 - Arquitetura](05-arquitetura.md).
