# Documentação do Diagrama de Classes de Domínio

**Aplicativo:** Minha Refeição
**Disciplina:** Projeto de Software
**Autores:** Daniel Arais Motta, Pedro Nicoletti Galante, Pedro Botelho

---

## 1. Aplicação do Método de Construção

Para a elaboração do diagrama de domínio, a equipe seguiu rigorosamente o procedimento simplificado de construção estabelecido no material de apoio da disciplina.

### Passos 1 a 4: Identificação e Refinamento de Classes
A partir da leitura atenta da visão geral e do fluxo principal do cenário "Assinar Plano de Refeições", foram grifados os substantivos que representam os conceitos do mundo real.

* **Substantivos candidatos extraídos:** Assinante, Celular, SMS, Código, Plano de Assinatura, Preferência Alimentar, Cardápio, Prato Principal, Acompanhamento, Sobremesa, Pedido, Carrinho, Endereço de Entrega, Pagamento, Cartão de Crédito, Operadora, Assinatura, Protocolo.
* **Refinamento e Eliminação:** Substantivos relacionados à implementação ou sistemas externos foram eliminados (ex: Operadora, SMS, Código, Celular, Protocolo), pois devem ser traduzidos como atributos ou não pertencem ao escopo interno de domínio. Itens como Prato Principal, Acompanhamento e Sobremesa foram agrupados sob o conceito generalista `ItemCardapio`.

As classes validadas para o domínio são: `Assinante`, `Endereco`, `PreferenciaAlimentar`, `PlanoAssinatura`, `Assinatura`, `Pedido`, `ItemCardapio`, `ItemPedido` (Classe Associativa) e `Pagamento`.

### Passo 5: Dicionário de Classes
* **Assinante:** Cliente que se cadastra na plataforma via celular para adquirir serviços de alimentação.
* **Endereco:** Local físico informado pelo assinante onde as refeições serão entregues.
* **PreferenciaAlimentar:** Restrição ou escolha dietética do assinante (ex: Vegetariana, Tradicional, Sem Lactose) que filtra as opções do cardápio.
* **PlanoAssinatura:** Pacote comercializado pelo sistema que define a periodicidade, o limite de refeições e o valor total.
* **Assinatura:** O contrato ativo gerado após o pagamento, que vincula o assinante a um plano e possui um número de protocolo único.
* **Pedido:** O conjunto de refeições selecionadas pelo assinante para um ciclo de entrega.
* **ItemCardapio:** Opções de comida disponíveis (categorizadas em prato principal, acompanhamento ou sobremesa).
* **ItemPedido (Associativa):** Classe que detalha a quantidade e a relação de cada item escolhido dentro de um pedido específico.
* **Pagamento:** Transação financeira realizada via cartão de crédito para ativar a assinatura.

### Passos 6 a 9: Relacionamentos, Atributos, Multiplicidades e Composição
* **Composição:** Utilizada entre `Assinante` e `Endereco`, pois o endereço de entrega pertence de forma existencial ao usuário no contexto do sistema. O mesmo ocorre entre `Assinatura` e `Pedido`, e `Assinatura` e `Pagamento`.
* **Associação Simples:** A `Assinatura` possui uma associação simples (não uma composição) com `PlanoAssinatura`, visto que o plano existe independentemente no catálogo, sem depender existencialmente de uma assinatura específica.
* **Classe Associativa:** Implementada entre `Pedido` e `ItemCardapio` através de `ItemPedido`, resolvendo a multiplicidade muitos-para-muitos e permitindo registrar a quantidade selecionada de cada prato.

---

## 2. Diagrama de Classes de Domínio (UML)

O diagrama abaixo utiliza a sintaxe Mermaid, que é renderizada nativamente pelo GitHub Wiki, exibindo o diagrama visual completo dentro dos padrões UML exigidos.

```mermaid
classDiagram
    class Assinante {
        -String numeroCelular
        -String nome
        +autenticar()
    }
    
    class Endereco {
        -String logradouro
        -String numero
        -String complemento
        -String cep
    }
    
    class PreferenciaAlimentar {
        -String tipoDieta
    }
    
    class PlanoAssinatura {
        -String nomePlano
        -int quantidadeRefeicoes
        -int periodicidadeDias
        -double valorTotal
    }
    
    class Assinatura {
        -String numeroProtocolo
        -Date dataInicio
        -String status
        +ativar()
    }
    
    class Pedido {
        -Date dataSelecao
        -String statusEntrega
        +comporPedido()
    }
    
    class ItemPedido {
        -int quantidade
    }
    
    class ItemCardapio {
        -String nome
        -String categoria
        -String ingredientes
    }
    
    class Pagamento {
        -Date dataTransacao
        -double valorCobrado
        -String dadosCartaoMascarado
        -String statusPagamento
        +processar()
    }

    %% Relacionamentos com Direção de Leitura e Multiplicidades
    Assinante "1" *-- "1..*" Endereco : possui >
    Assinante "1" --> "1..*" PreferenciaAlimentar : define >
    Assinante "1" --> "0..*" Assinatura : contrata >
    
    Assinatura "0..*" --> "1" PlanoAssinatura : baseia-se em >
    Assinatura "1" *-- "1..*" Pedido : gera >
    Assinatura "1" *-- "1" Pagamento : custeia >
    
    %% Classe Associativa (Resolvida)
    Pedido "1" *-- "1..*" ItemPedido : contem >
    ItemPedido "0..*" --> "1" ItemCardapio : refere-se a >