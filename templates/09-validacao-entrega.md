# 09 | Validação e entrega

## Cenários de teste

| ID | Requisito / regra | Ação e dados | Esperado | Observado / situação |
|---|---|---|---|---|
| CT01 | RF01 | Cadastrar um pet com nome, espécie, raça e data de nascimento válidos. | Pet cadastrado e exibido na lista. | Aprovado — cadastro realizado e pet exibido corretamente. |
| CT02 | RF02 | Registrar uma informação de saúde para um pet cadastrado. | Informação registrada e associada ao pet. | Aprovado — registro de saúde funcionando. |
| CT03 | RF03 | Criar um lembrete de alimentação, medicamento ou consulta. | Lembrete exibido na lista. | Aprovado — criação e exibição funcionando. |
| CT04 | RF04 | Acessar a rotina de cuidados. | Compromissos organizados por data. | Aprovado — rotina exibida corretamente. |
| CT05 | RNF01 | Acessar as telas em diferentes tamanhos de tela, incluindo 360 px. | Interface adaptada aos diferentes tamanhos. | Aprovado — responsividade verificada. |
| CT06 | RN01 | Tentar cadastrar um pet sem nome ou espécie. | Sistema impede o cadastro e informa os campos obrigatórios. | Aprovado — validação funcionando. |
| CT07 | RN02 | Criar lembrete sem descrição, com data ou horário inválido ou com data passada. | Sistema impede o cadastro e apresenta mensagem de erro. | Aprovado — validação funcionando. |

## PDCA

**Plan — Planejar**

Planejamos desenvolver um protótipo de gerenciamento de cuidados para animais domésticos, com cadastro de pets, informações de saúde, lembretes e organização da rotina.

**Do — Executar**

Desenvolvemos o protótipo PetCare utilizando o Canva Code, com base nos documentos de requisitos, casos de uso, modelagem de classes, arquitetura e telas planejadas.

**Check — Verificar**

Realizamos os testes das funcionalidades e validações previstas. Durante a revisão da documentação, identificamos a necessidade de ajustar o mapeamento da tela de cadastro de pet, que deveria apontar para T03, e não T01.

**Act — Agir**

Corrigimos a matriz de rastreabilidade, atualizamos os resultados dos testes e organizamos a documentação para manter a correspondência entre requisitos, casos de uso, telas e funcionalidades.

## Entrega final

- **Nome do projeto:** PetCare
- **Identificador da equipe:** JP-01
- **Link do fork:** https://github.com/joaopedro-devbr/fabrica-de-apps-modelagem-sistemas
- **Link do protótipo:** https://senaiba.my.canva.site/prot-tipo-web-petcare
- **Limitações identificadas:** O protótipo possui funcionalidades simuladas e não conta com banco de dados real, autenticação real, integração com clínicas veterinárias ou notificações externas.
- **O que ainda seria necessário para produção:** Desenvolver o back-end utilizando Java e Spring Boot, integrar um banco de dados MySQL, implementar autenticação e autorização, proteger os dados dos usuários, configurar comunicação HTTPS e desenvolver notificações reais.

## Checklist de entrega

- [x] Documentos 01 a 08 preenchidos e revisados.
- [x] Prompt efetivamente utilizado registrado.
- [x] Matriz de rastreabilidade atualizada após os testes.
- [x] Link do protótipo registrado.
- [x] Link do fork registrado.
- [x] Somente dados fictícios utilizados, sem credenciais ou dados pessoais.
