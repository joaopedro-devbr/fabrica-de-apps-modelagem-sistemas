# 05 | Arquitetura proposta

A arquitetura proposta para o PetCare será baseada em três camadas: front-end, back-end e banco de dados. Essa estrutura permite separar a interface do usuário, as regras de negócio e o armazenamento das informações.

```mermaid id="pca805"
flowchart TD
    U[Usuário / Tutor] --> F[Front-end: HTML, CSS e JavaScript]
    F <-->|HTTPS / JSON| A[Back-end: Java / Spring Boot]
    A <-->|Consultas SQL| B[(Banco de dados: MySQL)]
```

| Camada | Tecnologia proposta | Justificativa | RNF ou RF relacionados |
|---|---|---|---|
| Front-end | HTML, CSS e JavaScript | Permite desenvolver uma interface simples, responsiva e acessível para o tutor cadastrar pets e consultar lembretes. | RNF01, RNF02, RF01, RF03, RF04 |
| Back-end e servidor | Java com Spring Boot | Permite implementar as regras de negócio, validar os dados cadastrados e disponibilizar uma API para comunicação com o front-end. | RN01, RN02, RF01, RF02, RF03 |
| Banco de dados | MySQL | Permite armazenar de forma organizada os dados dos tutores, pets, informações de saúde e lembretes. | RF01, RF02, RF03, RF04 |

- **Segurança futura:** O sistema deverá utilizar autenticação para identificar os tutores, autorização para permitir que cada tutor acesse apenas seus próprios dados e comunicação segura por HTTPS. As senhas deverão ser armazenadas com hash seguro, e não em texto puro.

- **Limites do protótipo:** A versão desenvolvida no Canva Code será apenas uma simulação da interface. Poderá utilizar dados fictícios e interações simuladas, sem banco de dados real, autenticação verdadeira ou integração efetiva com uma API. A arquitetura apresentada representa a proposta para uma futura implementação completa do PetCare.

Próximo: [06 - Fluxo de telas](06-fluxo-de-telas.md).
