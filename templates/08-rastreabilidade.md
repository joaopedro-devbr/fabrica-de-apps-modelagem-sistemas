## Resultados observados dos testes

| ID | Caso de uso ou componente | Classe(s) / camada | Tela | Teste | Resultado |
|---|---|---|---|---|---|
| RF01 | UC01 — Cadastrar pet | Pet / Front-end | T03 | CT01 | Aprovado |
| RF02 | UC02 — Registrar informações de saúde | Pet, InformacaoSaude / Front-end | T04 | CT02 | Aprovado |
| RF03 | UC03 — Gerenciar lembretes | Pet, Lembrete / Front-end | T05 | CT03 | Aprovado |
| RF04 | UC04 — Visualizar rotina | Pet, Lembrete / Front-end | T02 e T05 | CT04 | Aprovado |
| RNF01 | Responsividade | Interface / Front-end | T01 a T05 | CT05 | Aprovado |
| RNF02 | Simplicidade e facilidade de uso | Interface / Front-end | T02 a T05 | CT06 | Aprovado |
| RN01 | UC01 — Cadastrar pet | Pet / Front-end | T03 | CT07 | Aprovado |
| RN02 | UC03 — Gerenciar lembretes | Lembrete / Front-end | T05 | CT08 | Aprovado |

## Revisão de consistência

- [x] Nenhum RF sem caso de uso.
- [x] Nenhuma função sem requisito correspondente.
- [x] Classes possuem finalidades e relações coerentes.
- [x] RNFs possuem camada responsável e forma de verificação.
- [x] Regras de negócio aparecem nos casos de uso e na interface.
- [x] Todos os testes previstos foram executados e aprovados.

**Resultado geral:** os oito testes previstos foram concluídos com sucesso no protótipo PetCare.

**Observação:** a aprovação refere-se aos comportamentos verificados no protótipo. Não representa validação de infraestrutura de produção, banco de dados, autenticação real ou serviços externos.

Próximo: [09 - Validação e entrega](09-validacao-entrega.md).
