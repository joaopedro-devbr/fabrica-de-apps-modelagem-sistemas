# 02 | Requisitos e regras de negócio

## Requisitos funcionais

| ID | O sistema deve... | Ator | Critério de aceitação |
|---|---|---|---|
| RF01 | Permitir cadastrar e visualizar animais de estimação. | Tutor | Ao preencher os dados obrigatórios e salvar, o pet aparece na lista de animais cadastrados. |
| RF02 | Permitir registrar informações de saúde e vacinação dos pets. | Tutor | O tutor consegue cadastrar e visualizar informações de saúde associadas ao animal selecionado. |
| RF03 | Permitir cadastrar lembretes de alimentação, medicamentos e consultas. | Tutor | Após salvar um lembrete, ele aparece na lista de compromissos do pet. |
| RF04 | Permitir visualizar a rotina de cuidados dos animais. | Tutor | O sistema apresenta os lembretes e cuidados cadastrados, organizados por data. |

## Requisitos não funcionais

| ID | Qualidade / restrição | Como verificar (protótipo ou produção) |
|---|---|---|
| RNF01 | A interface deve se adaptar a telas de celulares com largura mínima de 360 px. | Visualizar o protótipo em uma tela de 360 px e verificar se os elementos ficam organizados e acessíveis. |
| RNF02 | A interface deve ser simples e intuitiva, permitindo que o tutor encontre as principais funcionalidades facilmente. | Demonstrar o cadastro de um pet e a criação de um lembrete sem precisar de instruções externas. |

## Regras de negócio

| ID | Regra | Exemplo de violação / resultado esperado |
|---|---|---|
| RN01 | Para cadastrar um animal, o nome e a espécie devem ser informados obrigatoriamente. | Se o tutor tentar salvar sem nome ou espécie, o sistema deve impedir o cadastro e indicar os campos obrigatórios. |
| RN02 | Um lembrete deve possuir uma descrição e uma data e horário válidos, não podendo ser cadastrado para um momento passado. | Se o tutor informar uma data anterior à atual, o sistema deve impedir o salvamento e solicitar uma data válida. |

Próximo: [03 - Casos de uso](03-casos-de-uso.md).
