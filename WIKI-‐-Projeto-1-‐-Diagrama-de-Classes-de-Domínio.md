# N1 - Entrega 2 - Diagrama de Classes de Domínio

**Aplicativo:** Minha Refeição
**Cenário:** Assinar Plano de Refeições
**Disciplina:** Projeto de Software
**Autores:** Daniel Arais Motta, Pedro Nicoletti Galante, Pedro Botelho

---

## 1. Abordagem e Decisões de Modelagem

Para a construção do modelo de domínio, a equipe analisou o fluxo principal do cenário e extraiu as classes com base nas entidades do mundo real do negócio. Tomamos o cuidado de isolar abstrações puramente sistêmicas ou de infraestrutura (como envio de SMS e validação na operadora de cartão), mantendo o diagrama focado nas regras da plataforma. 

Todas as classes tiveram seus atributos essenciais definidos com tipagem explícita e visibilidade privada para garantir o encapsulamento. Na estruturação das relações, buscamos traduzir fielmente o comportamento do sistema:

* **Dependências Existenciais (Composição):** Utilizamos a composição para amarrar entidades que não fazem sentido sozinhas no sistema. Por exemplo, o endereço de entrega pertence estritamente ao assinante, e os itens selecionados deixam de existir se o pedido for cancelado.
* **Ciclos de Vida Independentes (Associação Simples):** Aplicamos associações simples onde as entidades existem de forma autônoma. O plano de assinatura, por exemplo, continua existindo no catálogo mesmo que uma assinatura específica seja desativada.
* **Classe Associativa:** Para resolver a multiplicidade de muitos-para-muitos entre o pedido e o cardápio, implementamos a classe `ItemPedido`. Ela atua como o elo que registra a quantidade exata de cada prato escolhido pelo usuário.

Para garantir a clareza e evitar ambiguidades na interpretação do modelo, todas as associações detalham as multiplicidades e incluem o verbo com o sentido de leitura apontado.

---

## 2. Dicionário de Classes

Abaixo estão as definições das classes mapeadas para o domínio, refinadas e validadas conforme o escopo do cenário:

* **Assinante:** O cliente real que se cadastra na plataforma via celular para contratar o serviço de alimentação.
* **Endereco:** O local físico qualificado no sistema onde as refeições do ciclo serão entregues.
* **PreferenciaAlimentar:** O perfil dietético do usuário (ex: vegetariana, tradicional, sem lactose) que dita as regras de filtragem do cardápio.
* **PlanoAssinatura:** O produto comercial que define as regras de negócio, como o limite de refeições, a periodicidade em dias e o valor total.
* **Assinatura:** O contrato ativo gerado após o pagamento, que vincula um assinante a um plano específico gerando um protocolo único.
* **Pedido:** A consolidação das refeições selecionadas pelo assinante que serão separadas e entregues em um determinado ciclo.
* **ItemCardapio:** A abstração das opções de comida oferecidas pela plataforma, agrupando pratos principais, acompanhamentos e sobremesas.
* **ItemPedido (Classe Associativa):** A materialização da escolha do usuário, resolvendo a multiplicidade N:N entre Pedido e ItemCardapio e registrando a quantidade demandada de cada item.
* **Pagamento:** A transação financeira processada via cartão de crédito que viabiliza a ativação e manutenção da assinatura.

---

## 3. Diagrama de Classes (UML)

<img width="1800" height="1800" alt="Diagramas" src="https://github.com/user-attachments/assets/ea9c785a-c8cc-4987-9fab-a383a6e92f7d" />