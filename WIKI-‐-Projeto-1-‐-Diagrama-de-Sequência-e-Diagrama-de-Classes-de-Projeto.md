# N2 - Entrega 3 - Diagrama de Sequência e Diagrama de Classes de Projeto

**Aplicativo:** Minha Refeição<br>
**Cenário de Uso:** Assinar Plano de Refeições<br>
**Disciplina:** Projeto de Software<br>
**Autores:** Daniel Arais Motta, Pedro Nicoletti Galante, Pedro Botelho

**Navegação do Projeto:**
- [Entrega 1: Protótipo e Classes Candidatas](https://github.com/botelh00/Proj_1_Projeto_de_Software/wiki/WIKI-%E2%80%90--Projeto-1-%E2%80%90-Servi%C3%A7o-de-Assinatura-de-Marmitas)
- [Entrega 2: Diagrama de Classes de Domínio](https://github.com/botelh00/Proj_1_Projeto_de_Software/wiki/WIKI-%E2%80%90-Projeto-1-%E2%80%90-Diagrama-de-Classes-de-Dom%C3%ADnio)
- [Entrega 3: Diagrama de Sequência e Classes de Projeto](https://github.com/botelh00/Proj_1_Projeto_de_Software/wiki/WIKI-%E2%80%90-Projeto-1-%E2%80%90-Diagrama-de-Sequ%C3%AAncia-e-Diagrama-de-Classes-de-Projeto)

---

## 1. Especificação do Cenário e Protótipo de Referência

Esta seção consolida o escopo do cenário **Assinar Plano de Refeições** para assegurar a correspondência entre os requisitos, o protótipo de telas e a modelagem dinâmica e estática de projeto:

- **Ator Principal:** Assinante | **Ator Secundário:** Operadora de Cartão de Crédito.
- **Resumo do Fluxo Principal (Passos 1 a 32):**
  1. **Identificação (Passos 1–4):** O Assinante informa seu número de celular, recebe um código por SMS, informa o código recebido e o sistema valida a autenticação.
  2. **Plano e Preferências (Passos 5–10):** O sistema apresenta os planos disponíveis (quantidade de refeições, periodicidade e valor); o Assinante seleciona o plano, registra suas preferências alimentares (tradicional, vegetariana, sem lactose) e o sistema filtra o cardápio da semana.
  3. **Montagem do Pedido e Endereços (Passos 11–23):** O Assinante seleciona pratos principais, acompanhamentos e sobremesas; o sistema valida a quantidade permitida pelo plano, apresenta o resumo do pedido, armazena os endereços de entrega e cobrança e altera o status da assinatura para *Aguardando Pagamento*.
  4. **Pagamento e Confirmação (Passos 24–32):** O Assinante informa os dados do cartão de crédito; o sistema solicita autorização à Operadora de Cartão de Crédito, registra o pagamento, altera o status da assinatura para *Ativa* e do pedido para *Aprovado*, gera o número de protocolo e exibe a mensagem de confirmação com a previsão da primeira entrega.
- **Fluxos Alternativos Modelados:**
  * **FA1 – Código de confirmação inválido (Passos 3 e 4):** O sistema informa código inválido e permite até 3 tentativas; após 3 tentativas inválidas, encerra a validação e solicita o envio de um novo código.
  * **FA2 – Quantidade de refeições incompatível com o plano (Passos 10 a 18):** O sistema informa o limite de refeições do plano e solicita ajuste da seleção.
  * **FA3 – Pagamento não autorizado (Passos 26 e 27):** A assinatura permanece *Aguardando Pagamento*, permitindo informar outro cartão ou encerrar o processo sem ativação.
- **Referências Diretas do Protótipo:**
  * [Visualizar Protótipo de Telas e Fluxo de Navegação (Wiki Entrega 1)](https://github.com/botelh00/Proj_1_Projeto_de_Software/wiki/WIKI-%E2%80%90--Projeto-1-%E2%80%90-Servi%C3%A7o-de-Assinatura-de-Marmitas)
  * [Download do PDF das Telas do Protótipo](https://github.com/user-attachments/files/32176167/prototipo_telas_Projeto_Software_revisado.pdf)

---

## 2. Arquitetura de Projeto e Novas Classes Identificadas (BCE e GRASP)

O modelo de projeto aplica o padrão arquitetural **Boundary-Controller-Entity (Fronteira-Controlador-Entidade)** e os padrões **GRASP** (*Controller*, *Information Expert*, *Creator*, *Low Coupling* e *High Cohesion*). A tabela abaixo detalha as novas classes de projeto introduzidas a partir da construção do Diagrama de Sequência:

| Classe de Projeto | Estereótipo | Responsabilidade e Justificativa no Cenário |
| :--- | :---: | :--- |
| `viewAssinatura` | `<<Fronteira>>` | Representa a interface gráfica que recebe os estímulos do ator principal (`Assinante`) e apresenta os dados e mensagens de retorno. |
| `fronteiraOperadora` | `<<Fronteira>>` | Encapsula a comunicação externa com o ator secundário (`OperadoraCartaoCredito`) para envio da transação e recebimento da autorização. |
| `ctlAssinatura` | `<<Controller>>` | Coordena o fluxo do caso de uso "Assinar Plano de Refeições", recebendo as requisições da fronteira e delegando-as para as classes de domínio e coleções. |
| `ColAssinantes` | `<<Collection>>` | Estrutura de coleção responsável por armazenar e localizar instâncias de `Assinante` pelo número de celular. |
| `ColPlanos` | `<<Collection>>` | Estrutura de coleção que mantém os objetos `PlanoAssinatura` disponíveis para listagem e busca por identificador. |

---

## 3. Mapeamento de Estímulos do Ator e Respostas do Sistema

| Etapa do Cenário / Protótipo | Estímulo do Ator (`Assinante`) | Mensagem na `<<Fronteira>>` (`viewAssinatura`) | Delegação no `<<Controller>>` (`ctlAssinatura`) | Objetos `<<Entidade>>` / `<<Collection>>` Envolvidos |
| :--- | :--- | :--- | :--- | :--- |
| **1. Identificação (Passos 1–4 / FA1)** | Informa celular e valida código SMS | `informarCelular(numeroCelular)`<br>`informarCodigo(numeroCelular, codigoInformado)` | `solicitarAutenticacao(numeroCelular)`<br>`validarCodigo(numeroCelular, codigoInformado)` | `ColAssinantes`, `Assinante`, `CodigoConfirmacao` |
| **2. Plano e Dieta (Passos 5–10)** | Visualiza planos, seleciona pacote e informa dieta | `visualizarPlanos()`<br>`selecionarPlano(idPlano)`<br>`informarPreferencias(tiposDieta)` | `obterPlanosDisponiveis()`<br>`contratarPlano(idPlano)`<br>`registrarPreferencias(tiposDieta)` | `ColPlanos`, `PlanoAssinatura`, `Assinatura`, `Pedido`, `Assinante`, `PreferenciaAlimentar`, `Cardapio`, `ItemCardapio` |
| **3. Pedido e Endereço (Passos 11–23 / FA2)** | Seleciona refeições, revisa resumo e informa endereços | `selecionarItem(idItem, qtd)`<br>`visualizarResumo()`<br>`confirmarEnderecos(dadosEntrega, dadosCobranca)` | `adicionarItemPedido(idItem, qtd)`<br>`obterResumoPedido()`<br>`registrarEnderecos(dadosEntrega, dadosCobranca)` | `Assinatura`, `PlanoAssinatura`, `Cardapio`, `ItemCardapio`, `Pedido`, `ItemPedido`, `Assinante`, `EnderecoEntrega`, `EnderecoCobranca` |
| **4. Pagamento (Passos 24–32 / FA3)** | Informa dados do cartão e recebe protocolo | `informarPagamento(dadosCartao)`<br>`cancelarTentativaPagamento()` | `processarPagamento(dadosCartao)`<br>`encerrarSemAtivacao()` | `Assinatura`, `Pagamento`, `fronteiraOperadora`, `Pedido` |

---

## 4. Diagrama de Sequência (UML)

### 4.1. Etapa 1: Identificação do Assinante e Validação por SMS (Passos 1 a 4 e FA1)

```mermaid
sequenceDiagram
    autonumber
    actor Ator as Assinante
    participant View as <<Fronteira>><br/>:viewAssinatura
    participant Ctrl as <<Controller>><br/>:ctlAssinatura
    participant ColAssin as <<Collection>><br/>:ColAssinantes
    participant Assin as <<Entidade>><br/>:Assinante
    participant Cod as <<Entidade>><br/>:CodigoConfirmacao

    Ator->>View: informarCelular(numeroCelular: String)
    activate View
    View->>Ctrl: codGerado := solicitarAutenticacao(numeroCelular: String): String
    activate Ctrl
    Ctrl->>ColAssin: a := buscarPorCelular(numeroCelular: String): Assinante
    activate ColAssin
    ColAssin-->>Ctrl: a: Assinante
    deactivate ColAssin

    opt [a == null]
        Ctrl-->>Assin: <<create>> criar(numeroCelular: String): Assinante
        Ctrl->>ColAssin: adicionar(a: Assinante): void
    end

    Ctrl->>Assin: codGerado := gerarCodigoConfirmacao(): String
    activate Assin
    Assin-->>Cod: <<create>> criar(): CodigoConfirmacao
    Assin->>Cod: codGerado := gerarCodigoSMS(): String
    activate Cod
    Cod-->>Assin: codGerado: String
    deactivate Cod
    Assin-->>Ctrl: codGerado: String
    deactivate Assin
    Ctrl-->>View: codGerado: String
    deactivate Ctrl
    View-->>Ator: enviarSMSEExibirTelaCodigo()
    deactivate View

    loop [tentativas < 3 e validado == false] (FA1)
        Ator->>View: informarCodigo(numeroCelular: String, codigoInformado: String)
        activate View
        View->>Ctrl: valido := validarCodigo(numeroCelular: String, codigoInformado: String): boolean
        activate Ctrl
        Ctrl->>ColAssin: a := buscarPorCelular(numeroCelular: String): Assinante
        Ctrl->>Assin: valido := validarCodigoSMS(codigoInformado: String): boolean
        activate Assin
        Assin->>Cod: valido := conferirCodigo(codigoInformado: String): boolean
        activate Cod
        Cod-->>Assin: valido: boolean
        deactivate Cod

        alt [valido == true]
            Assin->>Assin: confirmarValidacao(): void
            Assin-->>Ctrl: true: boolean
            Ctrl-->>View: true: boolean
            View-->>Ator: exibirConfirmacaoValidacao()
        else [valido == false] (FA1 - Codigo invalido)
            Assin->>Cod: numTentativas := registrarTentativaInvalida(): int
            opt [numTentativas == 3] (FA1 Passo 5 - Excedeu 3 tentativas)
                Assin->>Cod: encerrarValidacao(): void
            end
            Assin-->>Ctrl: false: boolean
            Ctrl-->>View: false: boolean
            View-->>Ator: informarCodigoInvalidoOuSolicitarNovo(numTentativas: int)
        end
        deactivate Assin
        deactivate Ctrl
        deactivate View
    end
```

### 4.2. Etapa 2: Seleção do Plano e Preferências Alimentares (Passos 5 a 10)

```mermaid
sequenceDiagram
    autonumber
    actor Ator as Assinante
    participant View as <<Fronteira>><br/>:viewAssinatura
    participant Ctrl as <<Controller>><br/>:ctlAssinatura
    participant ColPlan as <<Collection>><br/>:ColPlanos
    participant Plano as <<Entidade>><br/>:PlanoAssinatura
    participant Assin as <<Entidade>><br/>:Assinante
    participant Assinatura as <<Entidade>><br/>:Assinatura
    participant Ped as <<Entidade>><br/>:Pedido
    participant Pref as <<Entidade>><br/>:PreferenciaAlimentar
    participant Card as <<Entidade>><br/>:Cardapio
    participant ItemC as <<Entidade>><br/>:ItemCardapio

    Ator->>View: visualizarPlanos()
    activate View
    View->>Ctrl: listaPlanos := obterPlanosDisponiveis(): List~PlanoAssinatura~
    activate Ctrl
    Ctrl->>ColPlan: listaPlanos := listarDisponiveis(): List~PlanoAssinatura~
    activate ColPlan
    ColPlan->>Plano: dados := getDadosPlano(): String
    ColPlan-->>Ctrl: listaPlanos: List~PlanoAssinatura~
    deactivate ColPlan
    Ctrl-->>View: listaPlanos: List~PlanoAssinatura~
    deactivate Ctrl
    View-->>Ator: apresentarPlanos(listaPlanos: List~PlanoAssinatura~)
    deactivate View

    Ator->>View: selecionarPlano(idPlano: int)
    activate View
    View->>Ctrl: contratarPlano(idPlano: int): void
    activate Ctrl
    Ctrl->>ColPlan: plano := buscar(idPlano: int): PlanoAssinatura
    activate ColPlan
    ColPlan-->>Ctrl: plano: PlanoAssinatura
    deactivate ColPlan
    Ctrl-->>Assinatura: <<create>> criar(assinante: Assinante, plano: PlanoAssinatura): Assinatura
    activate Assinatura
    Assinatura-->>Ped: <<create>> criar(): Pedido
    Assinatura->>Assin: vincularAssinatura(assinatura: Assinatura): void
    deactivate Assinatura
    Ctrl-->>View: solicitarPreferenciasAlimentares()
    deactivate Ctrl
    View-->>Ator: exibirTelaPreferencias()
    deactivate View

    Ator->>View: informarPreferencias(tiposDieta: List~String~)
    activate View
    View->>Ctrl: itensFiltrados := registrarPreferencias(tiposDieta: List~String~): List~ItemCardapio~
    activate Ctrl
    loop [para cada tipoDieta em tiposDieta]
        Ctrl->>Assin: adicionarPreferencia(tipoDieta: String): void
        activate Assin
        Assin-->>Pref: <<create>> criar(tipoDieta: String): PreferenciaAlimentar
        deactivate Assin
    end
    Ctrl->>Assin: prefs := getPreferencias(): List~PreferenciaAlimentar~
    Ctrl->>Card: itensFiltrados := filtrarCardapio(prefs: List~PreferenciaAlimentar~): List~ItemCardapio~
    activate Card
    Card->>ItemC: compativel := verificarCompatibilidade(prefs: List~PreferenciaAlimentar~): boolean
    Card-->>Ctrl: itensFiltrados: List~ItemCardapio~
    deactivate Card
    Ctrl-->>View: itensFiltrados: List~ItemCardapio~
    deactivate Ctrl
    View-->>Ator: apresentarCardapioFiltrado(itensFiltrados: List~ItemCardapio~)
    deactivate View
```

### 4.3. Etapa 3: Seleção de Refeições, Resumo e Endereços (Passos 11 a 23 e FA2)

```mermaid
sequenceDiagram
    autonumber
    actor Ator as Assinante
    participant View as <<Fronteira>><br/>:viewAssinatura
    participant Ctrl as <<Controller>><br/>:ctlAssinatura
    participant Card as <<Entidade>><br/>:Cardapio
    participant Assinatura as <<Entidade>><br/>:Assinatura
    participant Plano as <<Entidade>><br/>:PlanoAssinatura
    participant Ped as <<Entidade>><br/>:Pedido
    participant ItemP as <<Entidade>><br/>:ItemPedido
    participant Assin as <<Entidade>><br/>:Assinante
    participant EndE as <<Entidade>><br/>:EnderecoEntrega
    participant EndC as <<Entidade>><br/>:EnderecoCobranca

    loop [enquanto seleciona Pratos Principais, Acompanhamentos e Sobremesas]
        Ator->>View: selecionarItem(idItem: int, qtd: int)
        activate View
        View->>Ctrl: ok := adicionarItemPedido(idItem: int, qtd: int): boolean
        activate Ctrl
        Ctrl->>Card: item := buscarItem(idItem: int): ItemCardapio
        activate Card
        Card-->>Ctrl: item: ItemCardapio
        deactivate Card

        Ctrl->>Assinatura: ok := incluirItemNoPedido(item: ItemCardapio, qtd: int): boolean
        activate Assinatura
        Assinatura->>Plano: limite := getLimiteRefeicoes(): int
        Assinatura->>Ped: valido := validarLimiteItens(qtd: int, limite: int): boolean

        alt [valido == true]
            Assinatura->>Ped: addItem(item: ItemCardapio, qtd: int): void
            activate Ped
            Ped-->>ItemP: <<create>> criar(item: ItemCardapio, qtd: int): ItemPedido
            deactivate Ped
            Assinatura-->>Ctrl: true: boolean
            Ctrl-->>View: true: boolean
            View-->>Ator: atualizarStatusItemOK()
        else [valido == false] (FA2 - Quantidade incompativel com o plano)
            Assinatura-->>Ctrl: false: boolean
            Ctrl-->>View: false: boolean
            View-->>Ator: informarLimiteExcedidoESolicitarAjuste()
        end
        deactivate Assinatura
        deactivate Ctrl
        deactivate View
    end

    Ator->>View: visualizarResumo()
    activate View
    View->>Ctrl: resumo := obterResumoPedido(): String
    activate Ctrl
    Ctrl->>Assinatura: resumo := obterComposicaoPedido(): String
    activate Assinatura
    Assinatura->>Ped: resumo := calcularComposicao(): String
    Assinatura-->>Ctrl: resumo: String
    deactivate Assinatura
    Ctrl-->>View: resumo: String
    deactivate Ctrl
    View-->>Ator: apresentarResumoESolicitarEndereco(resumo: String)
    deactivate View

    Ator->>View: confirmarEnderecos(dadosEntrega: String, dadosCobranca: String)
    activate View
    View->>Ctrl: valorTotal := registrarEnderecos(dadosEntrega: String, dadosCobranca: String): double
    activate Ctrl
    Ctrl->>Assin: endEntrega := cadastrarEnderecos(dadosEntrega: String, dadosCobranca: String): EnderecoEntrega
    activate Assin
    Assin-->>EndE: <<create>> criar(dadosEntrega: String): EnderecoEntrega
    Assin-->>EndC: <<create>> criar(dadosCobranca: String): EnderecoCobranca
    Assin-->>Ctrl: endEntrega: EnderecoEntrega
    deactivate Assin
    Ctrl->>Assinatura: valorTotal := prepararCheckout(endEntrega: EnderecoEntrega): double
    activate Assinatura
    Assinatura->>Ped: vincularEnderecoEntrega(endEntrega: EnderecoEntrega): void
    Assinatura->>Assinatura: alterarStatus("Aguardando Pagamento"): void
    Assinatura->>Plano: valorTotal := getValorTotal(): double
    Assinatura-->>Ctrl: valorTotal: double
    deactivate Assinatura
    Ctrl-->>View: valorTotal: double
    deactivate Ctrl
    View-->>Ator: apresentarValorESolicitarPagamento(valorTotal: double)
    deactivate View
```

### 4.4. Etapa 4: Autorização do Pagamento e Confirmação da Assinatura (Passos 24 a 32 e FA3)

```mermaid
sequenceDiagram
    autonumber
    actor Ator as Assinante
    participant View as <<Fronteira>><br/>:viewAssinatura
    participant Ctrl as <<Controller>><br/>:ctlAssinatura
    participant Assinatura as <<Entidade>><br/>:Assinatura
    participant Pag as <<Entidade>><br/>:Pagamento
    participant Ped as <<Entidade>><br/>:Pedido
    participant BoundOp as <<Fronteira>><br/>:fronteiraOperadora
    actor Oper as OperadoraCartaoCredito

    loop [enquanto pagamento nao autorizado e assinante tentar novamente] (FA3)
        Ator->>View: informarPagamento(dadosCartao: String)
        activate View
        View->>Ctrl: confirmacao := processarPagamento(dadosCartao: String): String
        activate Ctrl
        Ctrl->>Assinatura: pag := criarTentativaPagamento(dadosCartao: String): Pagamento
        activate Assinatura
        Assinatura-->>Pag: <<create>> criar(valorTotal: double, dadosCartao: String): Pagamento
        Assinatura-->>Ctrl: pag: Pagamento
        deactivate Assinatura

        Ctrl->>BoundOp: codAut := solicitarAutorizacao(dadosCartao: String, valorTotal: double): String
        activate BoundOp
        BoundOp->>Oper: enviarTransacao(dadosCartao: String, valorTotal: double): String
        activate Oper
        Oper-->>BoundOp: codAut: String
        deactivate Oper
        BoundOp-->>Ctrl: codAut: String
        deactivate BoundOp

        Ctrl->>Assinatura: aprovado := registrarResultadoPagamento(pag: Pagamento, codAut: String): boolean
        activate Assinatura
        Assinatura->>Pag: aprovado := validarAutorizacao(codAut: String): boolean
        Assinatura-->>Ctrl: aprovado: boolean
        deactivate Assinatura

        alt [aprovado == true]
            Ctrl->>Assinatura: confirmacao := ativarAssinatura(): String
            activate Assinatura
            Assinatura->>Assinatura: alterarStatus("Ativa"): void
            Assinatura->>Ped: alterarStatus("Aprovado"): void
            Assinatura->>Assinatura: gerarNumeroProtocolo(): String
            Assinatura->>Assinatura: calcularPrevisaoPrimeiraEntrega(): Date
            Assinatura-->>Ctrl: confirmacao: String
            deactivate Assinatura
            Ctrl-->>View: confirmacao: String
            View-->>Ator: apresentarConfirmacaoEProtocolo(confirmacao: String)
        else [aprovado == false] (FA3 - Pagamento nao autorizado)
            Ctrl->>Assinatura: manterAguardandoPagamento(): void
            activate Assinatura
            Assinatura->>Assinatura: alterarStatus("Aguardando Pagamento"): void
            deactivate Assinatura
            Ctrl-->>View: "Pagamento Nao Autorizado": String
            View-->>Ator: informarPagamentoRecusadoSolicitarNovoCartao()
            opt [Assinante nao deseja tentar novamente] (FA3 Passo 6)
                Ator->>View: cancelarTentativaPagamento()
                View->>Ctrl: encerrarSemAtivacao(): void
                Ctrl->>Assinatura: alterarStatus("Encerrada Sem Ativacao"): void
            end
        end
        deactivate Ctrl
        deactivate View
    end
```

---

## 5. Diagrama de Classes de Projeto (UML)

O Diagrama de Classes de Projeto consolida todas as classes participantes do Diagrama de Sequência, mantendo consistência estrita com o Modelo de Domínio refinado da Entrega 2 e adicionando visibilidade dos atributos (`-`), operações públicas (`+`) com parâmetros e retornos tipados, multiplicidades e navegabilidade (`-->`).

```mermaid
classDiagram
    class viewAssinatura {
        <<Fronteira>>
        +informarCelular(numeroCelular: String) void
        +enviarSMSEExibirTelaCodigo() void
        +informarCodigo(numeroCelular: String, codigoInformado: String) void
        +exibirConfirmacaoValidacao() void
        +informarCodigoInvalidoOuSolicitarNovo(numTentativas: int) void
        +visualizarPlanos() void
        +apresentarPlanos(listaPlanos: List~PlanoAssinatura~) void
        +selecionarPlano(idPlano: int) void
        +exibirTelaPreferencias() void
        +informarPreferencias(tiposDieta: List~String~) void
        +apresentarCardapioFiltrado(itensFiltrados: List~ItemCardapio~) void
        +selecionarItem(idItem: int, qtd: int) void
        +atualizarStatusItemOK() void
        +informarLimiteExcedidoESolicitarAjuste() void
        +visualizarResumo() void
        +apresentarResumoESolicitarEndereco(resumo: String) void
        +confirmarEnderecos(dadosEntrega: String, dadosCobranca: String) void
        +apresentarValorESolicitarPagamento(valorTotal: double) void
        +informarPagamento(dadosCartao: String) void
        +apresentarConfirmacaoEProtocolo(confirmacao: String) void
        +informarPagamentoRecusadoSolicitarNovoCartao() void
        +cancelarTentativaPagamento() void
    }

    class fronteiraOperadora {
        <<Fronteira>>
        -String endpointGateway
        +solicitarAutorizacao(dadosCartao: String, valorTotal: double) String
        +enviarTransacao(dadosCartao: String, valorTotal: double) String
    }

    class ctlAssinatura {
        <<Controller>>
        -Assinante assinanteAtual
        -Assinatura assinaturaAtual
        +solicitarAutenticacao(numeroCelular: String) String
        +validarCodigo(numeroCelular: String, codigoInformado: String) boolean
        +obterPlanosDisponiveis() List~PlanoAssinatura~
        +contratarPlano(idPlano: int) void
        +registrarPreferencias(tiposDieta: List~String~) List~ItemCardapio~
        +adicionarItemPedido(idItem: int, qtd: int) boolean
        +obterResumoPedido() String
        +registrarEnderecos(dadosEntrega: String, dadosCobranca: String) double
        +processarPagamento(dadosCartao: String) String
        +encerrarSemAtivacao() void
    }

    class ColAssinantes {
        <<Collection>>
        -List~Assinante~ listaAssinantes
        +buscarPorCelular(numeroCelular: String) Assinante
        +adicionar(a: Assinante) void
    }

    class ColPlanos {
        <<Collection>>
        -List~PlanoAssinatura~ planosDisponiveis
        +listarDisponiveis() List~PlanoAssinatura~
        +buscar(idPlano: int) PlanoAssinatura
    }

    class Assinante {
        <<Entidade>>
        -String numeroCelular
        -String nome
        -boolean validado
        +criar(numeroCelular: String) Assinante
        +gerarCodigoConfirmacao() String
        +validarCodigoSMS(codigoInformado: String) boolean
        +confirmarValidacao() void
        +vincularAssinatura(assinatura: Assinatura) void
        +adicionarPreferencia(tipoDieta: String) void
        +getPreferencias() List~PreferenciaAlimentar~
        +cadastrarEnderecos(dadosEntrega: String, dadosCobranca: String) EnderecoEntrega
    }

    class CodigoConfirmacao {
        <<Entidade>>
        -String codigoGerado
        -Date dataHoraEnvio
        -int tentativas
        -boolean validado
        +criar() CodigoConfirmacao
        +gerarCodigoSMS() String
        +conferirCodigo(codigoInformado: String) boolean
        +registrarTentativaInvalida() int
        +encerrarValidacao() void
    }

    class PreferenciaAlimentar {
        <<Entidade>>
        -int idPreferencia
        -String tipoDieta
        +criar(tipoDieta: String) PreferenciaAlimentar
        +getTipoDieta() String
    }

    class EnderecoEntrega {
        <<Entidade>>
        -String logradouro
        -String numero
        -String complemento
        -String cep
        +criar(dadosEntrega: String) EnderecoEntrega
    }

    class EnderecoCobranca {
        <<Entidade>>
        -String logradouro
        -String numero
        -String complemento
        -String cep
        +criar(dadosCobranca: String) EnderecoCobranca
    }

    class PlanoAssinatura {
        <<Entidade>>
        -int idPlano
        -String nomePlano
        -int limiteRefeicoes
        -int periodicidadeDias
        -double valorTotal
        +getDadosPlano() String
        +getLimiteRefeicoes() int
        +getValorTotal() double
    }

    class Cardapio {
        <<Entidade>>
        -int idCardapio
        -Date semanaReferencia
        -boolean atualizado
        -List~ItemCardapio~ itensDisponiveis
        +filtrarCardapio(prefs: List~PreferenciaAlimentar~) List~ItemCardapio~
        +buscarItem(idItem: int) ItemCardapio
    }

    class ItemCardapio {
        <<Entidade>>
        -int idItem
        -String nome
        -String categoria
        -String ingredientes
        -String tipoDietaCompativel
        +verificarCompatibilidade(prefs: List~PreferenciaAlimentar~) boolean
    }

    class Assinatura {
        <<Entidade>>
        -String numeroProtocolo
        -Date dataInicio
        -Date previsaoPrimeiraEntrega
        -String status
        -List~Pagamento~ historicoPagamentos
        +criar(assinante: Assinante, plano: PlanoAssinatura) Assinatura
        +incluirItemNoPedido(item: ItemCardapio, qtd: int) boolean
        +obterComposicaoPedido() String
        +prepararCheckout(endEntrega: EnderecoEntrega) double
        +alterarStatus(novoStatus: String) void
        +criarTentativaPagamento(dadosCartao: String) Pagamento
        +registrarResultadoPagamento(pag: Pagamento, codAut: String) boolean
        +ativarAssinatura() String
        +gerarNumeroProtocolo() String
        +calcularPrevisaoPrimeiraEntrega() Date
        +manterAguardandoPagamento() void
    }

    class Pedido {
        <<Entidade>>
        -int idPedido
        -Date dataSelecao
        -String statusPedido
        -List~ItemPedido~ itensSelecionados
        +criar() Pedido
        +validarLimiteItens(qtd: int, limite: int) boolean
        +addItem(item: ItemCardapio, qtd: int) void
        +calcularComposicao() String
        +vincularEnderecoEntrega(endEntrega: EnderecoEntrega) void
        +alterarStatus(novoStatus: String) void
    }

    class ItemPedido {
        <<Entidade>>
        -int quantidade
        +criar(item: ItemCardapio, qtd: int) ItemPedido
        +getQuantidade() int
    }

    class Pagamento {
        <<Entidade>>
        -int idPagamento
        -Date dataTransacao
        -double valorCobrado
        -String ultimosDigitosCartao
        -String codigoAutorizacao
        -String statusPagamento
        +criar(valorTotal: double, dadosCartao: String) Pagamento
        +validarAutorizacao(codAut: String) boolean
    }

    class OperadoraCartaoCredito {
        <<Entidade>>
        -String nomeOperadora
        +enviarTransacao(dadosCartao: String, valorTotal: double) String
    }

    viewAssinatura "1" --> "1" ctlAssinatura : repassa estimulos >
    ctlAssinatura "1" --> "1" fronteiraOperadora : solicita autorizacao >
    fronteiraOperadora "1" --> "1" OperadoraCartaoCredito : comunica com >
    ctlAssinatura "1" --> "1" ColAssinantes : consulta >
    ctlAssinatura "1" --> "1" ColPlanos : consulta >
    ctlAssinatura "1" --> "1" Cardapio : filtra >
    ctlAssinatura "1" --> "0..*" Assinante : gerencia >
    ctlAssinatura "1" --> "0..*" Assinatura : coordena >

    ColAssinantes "1" o-- "0..*" Assinante : mantem >
    ColPlanos "1" o-- "1..*" PlanoAssinatura : mantem >

    Assinante "1" --> "1..*" CodigoConfirmacao : valida >
    Assinante "1" --> "1..*" PreferenciaAlimentar : define >
    Assinante "1" --> "1..*" EnderecoEntrega : cadastra >
    Assinante "1" --> "1..*" EnderecoCobranca : informa >
    Assinante "1" --> "0..*" Assinatura : contrata >

    Cardapio "1" o-- "1..*" ItemCardapio : agrega >

    Assinatura "0..*" --> "1" PlanoAssinatura : vinculada a >
    Assinatura "1" --> "1..*" Pedido : origina >
    Assinatura "1" --> "1..*" Pagamento : registra >

    Pedido "1" *-- "1..*" ItemPedido : contem >
    Pedido "0..*" --> "1" EnderecoEntrega : entregue em >
    ItemPedido "0..*" --> "1" ItemCardapio : especifica >
    Pagamento "0..*" --> "1" EnderecoCobranca : faturado em >
```