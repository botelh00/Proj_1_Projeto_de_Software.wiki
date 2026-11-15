# N2 - Entrega 3 - Diagrama de Sequência e Diagrama de Classes de Projeto

**Aplicativo:** Minha Refeição<br>
**Cenário de Uso:** Assinar Plano de Refeições<br>
**Disciplina:** Projeto de Software

### Autores

| Integrante | RA |
| :--- | :--- |
| Daniel Arais Motta | 10419718 |
| Pedro Nicoletti Galante | 10436275 |
| Pedro Botelho | 10738317 |

**Navegação do Projeto:**
- [Entrega 1: Protótipo e Classes Candidatas](https://github.com/botelh00/Proj_1_Projeto_de_Software/wiki/WIKI-%E2%80%90--Projeto-1-%E2%80%90-Servi%C3%A7o-de-Assinatura-de-Marmitas)
- [Entrega 2: Diagrama de Classes de Domínio](https://github.com/botelh00/Proj_1_Projeto_de_Software/wiki/WIKI-%E2%80%90-Projeto-1-%E2%80%90-Diagrama-de-Classes-de-Dom%C3%ADnio)
- [Entrega 3: Diagrama de Sequência e Classes de Projeto](https://github.com/botelh00/Proj_1_Projeto_de_Software/wiki/WIKI-%E2%80%90-Projeto-1-%E2%80%90-Diagrama-de-Sequ%C3%AAncia-e-Diagrama-de-Classes-de-Projeto)

---

### Contexto do Cenário e Protótipo de Referência

- **Ator Principal:** Assinante | **Ator Secundário:** Operadora de Cartão de Crédito.
- **Resumo do Cenário (Passos 1 a 32):**
  1. **Autenticação (Passos 1–4):** O Assinante solicita o início da assinatura com seu celular, recebe um código por SMS e realiza a autenticação.
  2. **Plano e Preferências (Passos 5–10):** O Assinante consulta e contrata um plano de assinatura (quantidade de refeições, periodicidade e valor), define suas preferências alimentares (tradicional, vegetariana, sem lactose) e o sistema filtra os produtos disponíveis no cardápio da semana.
  3. **Montagem do Pedido, Endereço e Entrega (Passos 11–23):** O Assinante inclui os produtos desejados no pedido (Pratos Principais, Acompanhamentos e Sobremesas) respeitando o limite do plano, revisa a composição do pedido e agenda a entrega definindo o endereço físico, alterando o status da assinatura para *Aguardando Pagamento*.
  4. **Pagamento e Ativação (Passos 24–32):** O Assinante efetua o pagamento via cartão de crédito; o sistema solicita autorização à Operadora de Cartão de Crédito, registra o pagamento, ativa a assinatura, aprova o pedido, programa a primeira entrega e gera o número de protocolo.
- **Fluxos Alternativos Contemplados:**
  * **FA1 – Código de confirmação inválido (Passos 3 e 4):** Permite até 3 tentativas de validação do código SMS.
  * **FA2 – Quantidade de refeições incompatível com o plano (Passos 10 a 18):** Valida o limite de refeições do plano contratado antes de incluir o item no pedido.
  * **FA3 – Pagamento não autorizado (Passos 26 e 27):** Mantém a assinatura *Aguardando Pagamento* e permite nova tentativa de cobrança.
- **Protótipo de Telas Correspondente:**
  * [Visualizar Sequência de Navegação e Protótipo (Wiki Entrega 1)](https://github.com/botelh00/Proj_1_Projeto_de_Software/wiki/WIKI-%E2%80%90--Projeto-1-%E2%80%90-Servi%C3%A7o-de-Assinatura-de-Marmitas)
  * [Download do PDF das Telas do Protótipo](https://github.com/user-attachments/files/32176167/prototipo_telas_Projeto_Software_revisado.pdf)

---

## 1. Arquitetura de Projeto e Distribuição de Responsabilidades (BCE e GRASP)

O modelo de projeto segue o padrão **Fronteira-Controlador-Entidade (Boundary-Controller-Entity)** e os princípios **GRASP**, distribuindo as responsabilidades sem o uso de repositórios artificiais:

- **Objetos de Fronteira (`<<Fronteira>>`):**
  * `viewAssinatura`: Interface que recebe os estímulos de negócio do ator `Assinante` e delega ao controlador.
  * `fronteiraOperadora`: Interface de comunicação externa com o ator secundário `OperadoraCartaoCredito`.
- **Objeto Controlador (`<<Controller>>`):**
  * `ctlAssinatura`: Coordena a transação do caso de uso e repassa as mensagens para as entidades de domínio coordenadoras (`Assinante`, `Assinatura`, `Cardapio`).
- **Multiobjetos / Coleções (`<<Collection>>`):** Representam o lado "muitos" das associações de domínio para manipulação de conjuntos de objetos (`:PlanoAssinatura`, `:Produto` e `:ItemPedido`).
- **Objetos de Entidade (`<<Entidade>>`):** Classes persistentes de negócio (`Assinante`, `CodigoConfirmacao`, `PlanoAssinatura`, `PreferenciaAlimentar`, `Cardapio`, `Produto` — com suas especializações `PratoPrincipal`, `Acompanhamento` e `Sobremesa` —, `Assinatura`, `Pedido`, `ItemPedido`, `Endereco`, `Entrega` e `Pagamento`).

---

## 2. Mapeamento de Estímulos do Ator e Realização do Cenário

| Etapa do Cenário | Estímulo de Negócio na `<<Fronteira>>` (`viewAssinatura`) | Delegação no `<<Controller>>` (`ctlAssinatura`) | Objetos `<<Entidade>>` e `<<Collection>>` Colaboradores |
| :--- | :--- | :--- | :--- |
| **1. Autenticação (Passos 1–4)** | `1: solicitarAssinatura(celular)`<br>`7: autenticarAssinante(codigo)` | `2: iniciarAssinatura(celular)`<br>`8: validarAssinante(codigo)` | `Assinante`, `CodigoConfirmacao` |
| **2. Plano e Dieta (Passos 5–10)** | `13: consultarPlanos()`<br>`17: contratarPlano(idPlano)`<br>`24: definirPreferenciasAlimentares(tipoDieta)` | `14: listarPlanos()`<br>`18: selecionarPlano(idPlano)`<br>`25: registrarPreferencias(tipoDieta)` | `<<Collection>> :PlanoAssinatura`, `PlanoAssinatura`, `Assinatura`, `Pedido`, `<<Collection>> :ItemPedido`, `PreferenciaAlimentar`, `Cardapio`, `<<Collection>> :Produto`, `Produto` |
| **3. Refeições e Entrega (Passos 11–23)** | `31: incluirRefeicao(idProduto, qtd)`<br>`42: revisarPedido()`<br>`46: agendarEntrega(dadosEndereco)` | `32: adicionarProdutoPedido(idProduto, qtd)`<br>`43: obterResumoPedido()`<br>`47: registrarEntrega(dadosEndereco)` | `Assinatura`, `PlanoAssinatura`, `Cardapio`, `<<Collection>> :Produto`, `Produto`, `Pedido`, `ItemPedido`, `<<Collection>> :ItemPedido`, `Endereco`, `Entrega` |
| **4. Pagamento (Passos 24–32)** | `54: efetuarPagamento(dadosCartao)` | `55: processarPagamento(dadosCartao)` | `Assinatura`, `PlanoAssinatura`, `fronteiraOperadora`, `Pagamento`, `Pedido`, `Entrega` |

---

## 3. Diagrama de Sequência Unificado (UML)

O diagrama único abaixo representa o fluxo completo do cenário, utilizando numeração hierárquica explícita, atribuição de retorno na chamada (`v := metodo()`), ausência de retornos visuais para o ator e seta tracejada (`-->>`) estritamente para mensagens `<<create>>`.

```mermaid
sequenceDiagram
    actor Ator as Assinante
    participant View as <<Fronteira>><br/>:viewAssinatura
    participant Ctrl as <<Controller>><br/>:ctlAssinatura
    participant Assin as <<Entidade>><br/>:Assinante
    participant Cod as <<Entidade>><br/>:CodigoConfirmacao
    participant ColPlan as <<Collection>><br/>:PlanoAssinatura
    participant Plano as <<Entidade>><br/>:PlanoAssinatura
    participant Assinatura as <<Entidade>><br/>:Assinatura
    participant Pref as <<Entidade>><br/>:PreferenciaAlimentar
    participant Card as <<Entidade>><br/>:Cardapio
    participant ColProd as <<Collection>><br/>:Produto
    participant Prod as <<Entidade>><br/>:Produto
    participant Ped as <<Entidade>><br/>:Pedido
    participant ColItem as <<Collection>><br/>:ItemPedido
    participant Item as <<Entidade>><br/>:ItemPedido
    participant EndEnt as <<Entidade>><br/>:Endereco
    participant Entr as <<Entidade>><br/>:Entrega
    participant Pag as <<Entidade>><br/>:Pagamento
    participant BoundOp as <<Fronteira>><br/>:fronteiraOperadora
    actor Oper as OperadoraCartaoCredito

    %% 1. AUTENTICACAO POR SMS (PASSOS 1 A 4 E FA1)
    Ator->>View: 1: solicitarAssinatura(celular)
    View->>Ctrl: 2: iniciarAssinatura(celular)
    Ctrl-->>Assin: <<create>> 3: criar(celular)
    Ctrl->>Assin: 4: gerarCodigoConfirmacao()
    Assin-->>Cod: <<create>> 5: criar(celular)
    Assin->>Cod: 6: enviarCodigoSMS()

    loop [tentativas <= 3 e validado == false]
        Ator->>View: 7: autenticarAssinante(codigo)
        View->>Ctrl: 8: validarAssinante(codigo)
        Ctrl->>Assin: 9: valido := validarCodigo(codigo)
        Assin->>Cod: 10: valido := conferirCodigo(codigo)
        alt [valido == true]
            Assin->>Assin: 11: confirmarAutenticacao()
        else [valido == false]
            Assin->>Cod: 12: registrarTentativaInvalida()
        end
    end

    %% 2. SELECAO DO PLANO E PREFERENCIAS ALIMENTARES (PASSOS 5 A 10)
    Ator->>View: 13: consultarPlanos()
    View->>Ctrl: 14: planos := listarPlanos()
    Ctrl->>ColPlan: 15: planos := obterPlanosDisponiveis()
    ColPlan->>Plano: 16: *[todos] getDadosPlano()

    Ator->>View: 17: contratarPlano(idPlano)
    View->>Ctrl: 18: selecionarPlano(idPlano)
    Ctrl->>ColPlan: 19: plano := busca(idPlano)
    ColPlan->>Plano: 20: plano := getPlano(idPlano)
    Ctrl-->>Assinatura: <<create>> 21: criar(assinante, plano)
    Assinatura-->>Ped: <<create>> 22: criar()
    Ped-->>ColItem: <<create>> 23: criar()

    Ator->>View: 24: definirPreferenciasAlimentares(tipoDieta)
    View->>Ctrl: 25: produtos := registrarPreferencias(tipoDieta)
    Ctrl->>Assin: 26: pref := adicionarPreferencia(tipoDieta)
    Assin-->>Pref: <<create>> 27: criar(tipoDieta)
    Ctrl->>Card: 28: produtos := filtrarPorPreferencia(pref)
    Card->>ColProd: 29: produtos := buscarCompativeis(pref)
    ColProd->>Prod: 30: *[todos] verificarDieta(pref)

    %% 3. SELECAO DE PRODUTOS (PRATOS, ACOMPANHAMENTOS, SOBREMESAS), RESUMO E ENTREGA (PASSOS 11 A 23 E FA2)
    loop [enquanto seleciona Pratos Principais, Acompanhamentos e Sobremesas]
        Ator->>View: 31: incluirRefeicao(idProduto, qtd)
        View->>Ctrl: 32: adicionarProdutoPedido(idProduto, qtd)
        Ctrl->>Assinatura: 33: ok := adicionarProduto(idProduto, qtd)
        Assinatura->>Plano: 34: limite := getLimiteRefeicoes()
        Assinatura->>Ped: 35: valido := validarLimite(qtd, limite)
        alt [valido == true]
            Assinatura->>Card: 36: prod := busca(idProduto)
            Card->>ColProd: 37: prod := busca(idProduto)
            ColProd->>Prod: 38: prod := getProduto(idProduto)
            Assinatura->>Ped: 39: addProduto(prod, qtd)
            Ped-->>Item: <<create>> 40: criar(prod, qtd)
            Ped->>ColItem: 41: addItem(item)
        end
    end

    Ator->>View: 42: revisarPedido()
    View->>Ctrl: 43: resumo := obterResumoPedido()
    Ctrl->>Assinatura: 44: resumo := obterComposicaoPedido()
    Assinatura->>Ped: 45: resumo := calcularComposicao()

    Ator->>View: 46: agendarEntrega(dadosEndereco)
    View->>Ctrl: 47: registrarEntrega(dadosEndereco)
    Ctrl->>Assin: 48: endEntrega := cadastrarEndereco(dadosEndereco)
    Assin-->>EndEnt: <<create>> 49: criar(dadosEndereco)
    Ctrl->>Assinatura: 50: configurarEntrega(endEntrega)
    Assinatura-->>Entr: <<create>> 51: criar(endEntrega)
    Assinatura->>Ped: 52: vincularEntrega(entrega)
    Assinatura->>Assinatura: 53: alterarStatus("Aguardando Pagamento")

    %% 4. PAGAMENTO E ATIVACAO DA ASSINATURA (PASSOS 24 A 32 E FA3)
    loop [enquanto pagamento nao autorizado e assinante tentar novamente]
        Ator->>View: 54: efetuarPagamento(dadosCartao)
        View->>Ctrl: 55: processarPagamento(dadosCartao)
        Ctrl->>Assinatura: 56: valor := obterValorAssinatura()
        Assinatura->>Plano: 57: valor := getValorTotal()
        Ctrl->>BoundOp: 58: aut := solicitarAutorizacao(dadosCartao, valor)
        BoundOp->>Oper: 59: aut := autorizarTransacao(dadosCartao, valor)
        alt [aut == true]
            Ctrl->>Assinatura: 60: confirmarAssinatura(dadosCartao, valor)
            Assinatura-->>Pag: <<create>> 61: criar(valor, dadosCartao)
            Assinatura->>Assinatura: 62: ativarAssinatura()
            Assinatura->>Ped: 63: aprovarPedido()
            Assinatura->>Entr: 64: programarPrimeiraEntrega()
        else [aut == false]
            Ctrl->>Assinatura: 65: manterAguardandoPagamento()
        end
    end
```

---

## 4. Diagrama de Classes de Projeto (UML)

O Diagrama de Classes de Projeto abaixo mapeia com rastreabilidade estrita (1:1) todas as classes, multiobjetos (`<<Collection>>`), métodos e relacionamentos identificados no Diagrama de Sequência Unificado, incluindo a hierarquia de `Produto` (`PratoPrincipal`, `Acompanhamento`, `Sobremesa`), `Endereco` e `Entrega`.

```mermaid
classDiagram
    class viewAssinatura {
        <<Fronteira>>
        +solicitarAssinatura(celular: String) void
        +autenticarAssinante(codigo: String) void
        +consultarPlanos() void
        +contratarPlano(idPlano: int) void
        +definirPreferenciasAlimentares(tipoDieta: String) void
        +incluirRefeicao(idProduto: int, qtd: int) void
        +revisarPedido() void
        +agendarEntrega(dadosEndereco: String) void
        +efetuarPagamento(dadosCartao: String) void
    }

    class fronteiraOperadora {
        <<Fronteira>>
        +solicitarAutorizacao(dadosCartao: String, valor: double) boolean
    }

    class OperadoraCartaoCredito {
        <<Entidade>>
        -String nomeOperadora
        +autorizarTransacao(dadosCartao: String, valor: double) boolean
    }

    class ctlAssinatura {
        <<Controller>>
        +iniciarAssinatura(celular: String) void
        +validarAssinante(codigo: String) void
        +listarPlanos() List~PlanoAssinatura~
        +selecionarPlano(idPlano: int) void
        +registrarPreferencias(tipoDieta: String) List~Produto~
        +adicionarProdutoPedido(idProduto: int, qtd: int) void
        +obterResumoPedido() String
        +registrarEntrega(dadosEndereco: String) void
        +processarPagamento(dadosCartao: String) void
    }

    class Assinante {
        <<Entidade>>
        -String numeroCelular
        -boolean autenticado
        +criar(celular: String) Assinante
        +gerarCodigoConfirmacao() void
        +validarCodigo(codigo: String) boolean
        +confirmarAutenticacao() void
        +adicionarPreferencia(tipoDieta: String) PreferenciaAlimentar
        +cadastrarEndereco(dadosEndereco: String) Endereco
    }

    class CodigoConfirmacao {
        <<Entidade>>
        -String codigoSMS
        -int tentativas
        -boolean validado
        +criar(celular: String) CodigoConfirmacao
        +enviarCodigoSMS() void
        +conferirCodigo(codigo: String) boolean
        +registrarTentativaInvalida() void
    }

    class PreferenciaAlimentar {
        <<Entidade>>
        -String tipoDieta
        +criar(tipoDieta: String) PreferenciaAlimentar
    }

    class Endereco {
        <<Entidade>>
        -String logradouro
        -String numero
        -String complemento
        -String cep
        +criar(dadosEndereco: String) Endereco
    }

    class Entrega {
        <<Entidade>>
        -Date dataPrevisaoPrimeiraEntrega
        -String statusEntrega
        +criar(end: Endereco) Entrega
        +programarPrimeiraEntrega() void
    }

    class ColecaoPlanoAssinatura {
        <<Collection>>
        -List~PlanoAssinatura~ planos
        +obterPlanosDisponiveis() List~PlanoAssinatura~
        +busca(idPlano: int) PlanoAssinatura
    }

    class PlanoAssinatura {
        <<Entidade>>
        -int idPlano
        -String nomePlano
        -int limiteRefeicoes
        -int periodicidadeDias
        -double valorTotal
        +getDadosPlano() String
        +getPlano(idPlano: int) PlanoAssinatura
        +getLimiteRefeicoes() int
        +getValorTotal() double
    }

    class Cardapio {
        <<Entidade>>
        -Date semanaReferencia
        +filtrarPorPreferencia(pref: PreferenciaAlimentar) List~Produto~
        +busca(idProduto: int) Produto
    }

    class ColecaoProduto {
        <<Collection>>
        -List~Produto~ produtos
        +buscarCompativeis(pref: PreferenciaAlimentar) List~Produto~
        +busca(idProduto: int) Produto
    }

    class Produto {
        <<Entidade>>
        -int idProduto
        -String nome
        -String ingredientes
        -String dietaCompativel
        +verificarDieta(pref: PreferenciaAlimentar) boolean
        +getProduto(idProduto: int) Produto
    }

    class PratoPrincipal {
        <<Entidade>>
        -int pesoGramas
    }

    class Acompanhamento {
        <<Entidade>>
        -String porcao
    }

    class Sobremesa {
        <<Entidade>>
        -boolean contemAcucar
    }

    class Assinatura {
        <<Entidade>>
        -String numeroProtocolo
        -Date dataInicio
        -String status
        +criar(assinante: Assinante, plano: PlanoAssinatura) Assinatura
        +adicionarProduto(idProduto: int, qtd: int) boolean
        +obterComposicaoPedido() String
        +configurarEntrega(end: Endereco) void
        +alterarStatus(novoStatus: String) void
        +obterValorAssinatura() double
        +confirmarAssinatura(dadosCartao: String, valor: double) void
        +ativarAssinatura() void
        +manterAguardandoPagamento() void
    }

    class Pedido {
        <<Entidade>>
        -Date dataSelecao
        -String statusPedido
        +criar() Pedido
        +validarLimite(qtd: int, limite: int) boolean
        +addProduto(prod: Produto, qtd: int) void
        +calcularComposicao() String
        +vincularEntrega(entrega: Entrega) void
        +aprovarPedido() void
    }

    class ColecaoItemPedido {
        <<Collection>>
        -List~ItemPedido~ itens
        +criar() ColecaoItemPedido
        +addItem(item: ItemPedido) void
    }

    class ItemPedido {
        <<Entidade>>
        -int quantidade
        +criar(prod: Produto, qtd: int) ItemPedido
    }

    class Pagamento {
        <<Entidade>>
        -Date dataTransacao
        -double valorCobrado
        -String dadosCartao
        -String statusPagamento
        +criar(valor: double, dadosCartao: String) Pagamento
    }

    %% Relacionamentos Arquiteturais (Fronteira e Controlador)
    viewAssinatura "1" --> "1" ctlAssinatura : envia estimulos >
    ctlAssinatura "1" --> "1" fronteiraOperadora : solicita autorizacao >
    fronteiraOperadora "1" --> "1" OperadoraCartaoCredito : autoriza >
    ctlAssinatura "1" --> "0..*" Assinante : gerencia >
    ctlAssinatura "1" --> "1" ColecaoPlanoAssinatura : consulta >
    ctlAssinatura "1" --> "1" Cardapio : consulta >
    ctlAssinatura "1" --> "0..*" Assinatura : coordena >

    %% Relacionamentos de Dominio e Projeto
    Assinante "1" --> "1..*" CodigoConfirmacao : valida >
    Assinante "1" --> "1..*" PreferenciaAlimentar : define >
    Assinante "1" --> "1..*" Endereco : cadastra >
    Assinante "1" --> "0..*" Assinatura : contrata >

    ColecaoPlanoAssinatura "1" o-- "1..*" PlanoAssinatura : mantem >

    Cardapio "1" --> "1" ColecaoProduto : possui >
    ColecaoProduto "1" o-- "1..*" Produto : agrega >
    Produto <|-- PratoPrincipal
    Produto <|-- Acompanhamento
    Produto <|-- Sobremesa

    Assinatura "0..*" --> "1" PlanoAssinatura : vinculada a >
    Assinatura "0..*" --> "1" Cardapio : consulta >
    Assinatura "1" --> "1..*" Pedido : origina >
    Assinatura "1" --> "1..*" Entrega : agenda >
    Assinatura "1" --> "1..*" Pagamento : registra >

    Entrega "0..*" --> "1" Endereco : realizada em >
    Pedido "1" --> "1" Entrega : despachado em >

    Pedido "1" *-- "1" ColecaoItemPedido : compoe >
    ColecaoItemPedido "1" *-- "1..*" ItemPedido : contem >
    ItemPedido "0..*" --> "1" Produto : especifica >
```

---

## 5. Rastreabilidade e Conformidade com os Critérios de Avaliação

1. **Identificação correta dos estímulos do Ator (1,0 pt):** Todos os estímulos do ator `Assinante` utilizam nomes de ações de negócio (`solicitarAssinatura`, `autenticarAssinante`, `consultarPlanos`, `contratarPlano`, `definirPreferenciasAlimentares`, `incluirRefeicao`, `revisarPedido`, `agendarEntrega`, `efetuarPagamento`), sem setas de retorno para o ator e consolidados em um único diagrama.
2. **Objetos envolvidos e distribuição de responsabilidades (4,0 pts):** Foram eliminados repositórios artificiais e incluídos os objetos de domínio `Produto` (especializado em `PratoPrincipal`, `Acompanhamento` e `Sobremesa`), `Endereco` e `Entrega`. A numeração segue o padrão sequencial explícito da UML (`1:` a `65:`) e a mensagem `<<create>>` é representada exclusivamente por seta tracejada aberta sem retorno.
3. **Troca de mensagens e assinaturas (2,0 pts):** As mensagens com retorno utilizam atribuição direta na chamada (`v := metodo(param)`) e todas as chamadas do Diagrama de Sequência possuem correspondência exata na classe de destino.
4. **Classes de projeto novas, mapeamento de métodos e relacionamentos (3,0 pts):** As classes de fronteira (`viewAssinatura`, `fronteiraOperadora`), controlador (`ctlAssinatura`), multiobjetos (`ColecaoPlanoAssinatura`, `ColecaoProduto`, `ColecaoItemPedido`) e entidades no Diagrama de Classes de Projeto refletem 100% os métodos e as navegabilidades do Diagrama de Sequência Unificado.

---

## 6. Checklist de Autoavaliação (Anexo)

**Projeto:** Minha Refeição – Serviço de Assinatura de Marmitas<br>
**Grupo:** Daniel Arais Motta (RA: 10419718); Pedro Nicoletti Galante (RA: 10436275); Pedro Botelho (RA: 10738317)<br>
**Cenário de uso:** Assinar Plano de Refeições | **Data:** 22/10/2026

> 📎 **[Clique aqui para baixar o arquivo Checklistfeita_Autoavaliacao_Sequencia_Classes_Projeto.pdf](https://github.com/user-attachments/files/33881699/Checklistfeita_Autoavaliacao_Sequencia_Classes_Projeto.pdf)**