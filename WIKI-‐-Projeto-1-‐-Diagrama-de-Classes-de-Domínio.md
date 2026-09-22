# N1 - Entrega 2 - Diagrama de Classes de Domínio

**Aplicativo:** Minha Refeição
**Cenário:** Assinar Plano de Refeições
**Disciplina:** Projeto de Software
**Autores:** Daniel Arais Motta, Pedro Nicoletti Galante, Pedro Botelho

---

## 1. Abordagem e Decisões de Modelagem

Para a construção do modelo de domínio, a equipe analisou o fluxo principal do cenário e extraiu as classes com base nas entidades do mundo real do negócio. Sob uma ótica arquitetural, o modelo foi delimitado ao contexto de **Order (Venda e Checkout)**. Isso significa que o diagrama foca na captação da intenção de compra, nas regras comerciais do plano e na transação, isolando o domínio de conversão da futura operação logística (Shipping).

Todas as classes tiveram os seus atributos essenciais definidos com tipagem explícita e visibilidade privada para garantir o encapsulamento estrutural[cite: 14]. Na estruturação das relações, buscamos traduzir fielmente o comportamento do sistema:

* **Dependências Existenciais (Composição):** Utilizamos a composição geométrica (losango preenchido) para amarrar entidades que não fazem sentido sozinhas no sistema[cite: 14]. O `Endereco` pertence estritamente ao `Assinante` através da relação "possui >", funcionando como um *snapshot* do local no momento do cadastro[cite: 14]. Da mesma forma, a relação "contem >" garante que os itens selecionados deixem de existir se o `Pedido` principal for descartado[cite: 14].
* **Ciclos de Vida Independentes (Associação Simples):** Aplicamos associações simples (linhas contínuas) onde as entidades possuem ciclos de vida autônomos[cite: 14]. A `Assinatura` atua como uma orquestradora: ela é "vinculada a >" um `PlanoAssinatura` (que existe de forma independente no catálogo do sistema), "gera >" o `Pagamento` e "origina >" o histórico do `Pedido`[cite: 14].
* **Classe Associativa:** Para resolver a multiplicidade de muitos-para-muitos entre o `Pedido` e o cardápio, implementamos a entidade `ItemPedido`[cite: 14]. Ela atua como o elo que "especifica >" o `ItemCardapio` escolhido, registrando de forma imutável a quantidade exata demandada para aquele ciclo[cite: 14].

Para garantir a clareza e evitar ambiguidades, todas as associações detalham as multiplicidades corretas (como `1..*` e `0..*`) e incluem o verbo indicando o sentido de leitura no rótulo[cite: 14].

---

## 2. Dicionário de Classes

Abaixo estão as definições das classes mapeadas para o domínio, refinadas e validadas conforme o escopo do cenário:

* **Assinante:** O cliente real que se cadastra na plataforma. Possui os atributos estruturais `numeroCelular` e `nome`[cite: 14].
* **Endereco:** O local físico qualificado no sistema onde as refeições do ciclo serão entregues. Consolida `logradouro`, `numero`, `complemento` e `cep`[cite: 14].
* **PreferenciaAlimentar:** O perfil dietético (`tipoDieta`) do usuário que dita as regras de filtragem do cardápio[cite: 14].
* **PlanoAssinatura:** O produto comercial que define as regras estruturais de negócio através do `nomePlano`, `limiteRefeicoes`, `periodicidadeDias` e `valorTotal`[cite: 14].
* **Assinatura:** O contrato ativo gerado após a conversão, contendo `numeroProtocolo`, `dataInicio` e `status`[cite: 14].
* **Pedido:** A consolidação temporal das escolhas do assinante, registrando a `dataSelecao` e o `status` do agrupamento[cite: 14].
* **ItemCardapio:** A abstração das opções de comida, categorizando `nome`, `categoria` e `ingredientes`[cite: 14].
* **ItemPedido (Classe Associativa):** A materialização da escolha do usuário, armazenando o atributo inteiro `quantidade` para cada prato selecionado[cite: 14].
* **Pagamento:** A transação financeira que viabiliza a assinatura, registrando `dataTransacao`, `valorCobrado` e o `statusAprovacao`[cite: 14].

---

## 3. Diagrama de Classes (UML)

<img width="1800" height="1800" alt="Diagramas" src="https://github.com/user-attachments/assets/ea9c785a-c8cc-4987-9fab-a383a6e92f7d" />