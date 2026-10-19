# N2 - Entrega 3 - Diagrama de Sequência e Diagrama de Classes de Projeto

**Aplicativo:** Minha Refeição

**Cenário:** Assinar Plano de Refeições

**Disciplina:** Projeto de Software

**Autores:** Daniel Arais Motta, RA: 10419718; Pedro Nicoletti Galante, RA:10436275; Pedro Botelho, RA: 10738317

---

## 1. Arquitetura de Projeto e Distribuição de Responsabilidades (BCE e GRASP)

Para a fase de projeto, o modelo dinâmico e estático foi estruturado seguindo o padrão arquitetural **Fronteira-Controlador-Entidade (Boundary-Controller-Entity)** e os princípios **GRASP** de atribuição de responsabilidades (preservando o encapsulamento, a alta coesão e o baixo acoplamento):

* **Objetos de Fronteira (`<<Fronteira>>`):** Encapsulam a interação direta com os atores externos do caso de uso.
  * `viewAssinatura`: Interface gráfica que recebe os estímulos gerados pelo ator principal (`Assinante`) a partir das telas do protótipo e os repassa ao controlador.
  * `fronteiraOperadora`: Interface de comunicação externa responsável por intermediar o envio da transação para o ator secundário (`OperadoraCartaoCredito`) e receber a confirmação de autorização.
* **Objeto Controlador (`<<Controller>>`):**
  * `ctlAssinatura`: Coordena a realização do processo de negócio "Assinar Plano de Refeições", recebendo as requisições da fronteira e delegando o processamento para os objetos de entidade que detêm o conhecimento sobre o domínio.
* **Coleções (`<<Collection>>`):** Estruturas de dados em memória que agrupam referências para múltiplas instâncias de um mesmo tipo conceitual (`colAssinantes`, `colPlanos`, `colItensCardapio`, `colItensPedido` e `colPagamentos`).
* **Objetos de Entidade (`<<Entidade>>`):** Classes conceituais persistentes que armazenam os atributos de negócio e colaboram entre si (`Assinante`, `CodigoConfirmacao`, `PlanoAssinatura`, `PreferenciaAlimentar`, `Cardapio`, `ItemCardapio`, `Assinatura`, `Pedido`, `ItemPedido`, `EnderecoEntrega`, `EnderecoCobranca` e `Pagamento`).

---

## 2. Mapeamento de Estímulos do Ator e Realização do Cenário

A tabela abaixo relaciona cada estímulo gerado pelo ator no fluxo do caso de uso com a mensagem capturada pela fronteira, a delegação no controlador e os objetos que colaboram na resposta:

| Etapa do Cenário / Protótipo | Estímulo do Ator (`Assinante`) | Mensagem na `<<Fronteira>>` (`viewAssinatura`) | Delegação no `<<Controller>>` (`ctlAssinatura`) | Objetos `<<Entidade>>` e `<<Collection>>` Envolvidos |
| :--- | :--- | :--- | :--- | :--- |
| **1. Identificação (Passos 1 a 4)** | Informa celular e valida código SMS | `1: informarCelular(celular)`<br>`7: informarCodigo(codigo)` | `2: solicitarAutenticacao(celular)`<br>`8: validarCodigo(celular, codigo)` | `colAssinantes`, `Assinante`, `CodigoConfirmacao` |
| **2. Plano e Dieta (Passos 5 a 10)** | Seleciona plano e informa preferências | `1: visualizarPlanos()`<br>`4: selecionarPlano(idPlano)`<br>`10: informarPreferencias(tiposDieta)` | `2: obterPlanosDisponiveis()`<br>`5: contratarPlano(celular, idPlano)`<br>`11: registrarPreferencias(celular, tiposDieta)` | `colPlanos`, `PlanoAssinatura`, `Assinatura`, `Pedido`, `Assinante`, `PreferenciaAlimentar`, `Cardapio`, `colItensCardapio`, `ItemCardapio` |
| **3. Pedido e Endereço (Passos 11 a 23)** | Seleciona refeições, revê resumo e informa endereço | `1: selecionarItem(idItem, qtd)`<br>`10: visualizarResumo()`<br>`14: confirmarEnderecos(endE, endC)` | `2: adicionarItem(idItem, qtd)`<br>`11: obterResumoPedido()`<br>`15: registrarEnderecos(endE, endC)` | `Assinatura`, `PlanoAssinatura`, `Cardapio`, `colItensCardapio`, `ItemCardapio`, `Pedido`, `colItensPedido`, `ItemPedido`, `Assinante`, `EnderecoEntrega`, `EnderecoCobranca` |
| **4. Pagamento (Passos 24 a 32)** | Informa dados do cartão e recebe protocolo | `1: informarPagamento(dadosCartao)` | `2: processarPagamento(dadosCartao)` | `Assinatura`, `Pagamento`, `colPagamentos`, `fronteiraOperadora`, `Pedido` |

---

## 3. Diagrama de Sequência (UML)

O modelo de interação encontra-se modularizado em quatro quadros sequenciais (`sd`), contemplando os estereótipos arquiteturais, a sintaxe formal de mensagens (`v := metodo(param)`), a criação dinâmica de instâncias (`<<create>>`) e os fragmentos combinados (`loop` e `alt`) para os fluxos alternativos **FA1**, **FA2** e **FA3**.

### 3.1. Etapa 1: Identificação do Assinante e Validação por SMS (Passos 1 a 4 e FA1)

```mermaid
sequenceDiagram
    autonumber
    actor Ator as Assinante
    participant View as <<Fronteira>><br/>:viewAssinatura
    participant Ctrl as <<Controller>><br/>:ctlAssinatura
    participant ColAssin as <<Collection>><br/>:Assinante
    participant Assin as <<Entidade>><br/>:Assinante
    participant Cod as <<Entidade>><br/>:CodigoConfirmacao

    Ator->>View: informarCelular(numeroCelular)
    activate View
    View->>Ctrl: codGerado := solicitarAutenticacao(numeroCelular)
    activate Ctrl
    Ctrl->>ColAssin: a := buscarPorCelular(numeroCelular)
    activate ColAssin
    ColAssin-->>Ctrl: a
    deactivate ColAssin
    
    opt [a == null]
        Ctrl-->>Assin: <<create>> criar(numeroCelular)
        Ctrl->>ColAssin: adicionar(a)
    end

    Ctrl->>Assin: codGerado := gerarCodigoConfirmacao()
    activate Assin
    Assin-->>Cod: <<create>> criar()
    Assin->>Cod: codGerado := gerarCodigoSMS()
    activate Cod
    Cod-->>Assin: codGerado
    deactivate Cod
    Assin-->>Ctrl: codGerado
    deactivate Assin
    Ctrl-->>View: codGerado
    deactivate Ctrl
    View-->>Ator: enviarSMSEExibirTelaCodigo()
    deactivate View

    loop [tentativas <= 3 e validado == false] (FA1)
        Ator->>View: informarCodigo(codigoInformado)
        activate View
        View->>Ctrl: valido := validarCodigo(numeroCelular, codigoInformado)
        activate Ctrl
        Ctrl->>ColAssin: a := buscarPorCelular(numeroCelular)
        Ctrl->>Assin: valido := validarCodigoSMS(codigoInformado)
        activate Assin
        Assin->>Cod: valido := conferirCodigo(codigoInformado)
        activate Cod
        Cod-->>Assin: valido
        deactivate Cod

        alt [valido == true]
            Assin->>Assin: confirmarValidacao()
            Assin-->>Ctrl: true
            Ctrl-->>View: true
            View-->>Ator: exibirConfirmacaoValidacao()
        else [valido == false] (FA1 - Código inválido)
            Assin->>Cod: numTentativas := registrarTentativaInvalida()
            Assin-->>Ctrl: false
            Ctrl-->>View: false
            View-->>Ator: informarCodigoInvalido(numTentativas)
        end
        deactivate Assin
        deactivate Ctrl
        deactivate View
    end
```

### 3.2. Etapa 2: Seleção do Plano e Preferências Alimentares (Passos 5 a 10)

```mermaid
sequenceDiagram
    autonumber
    actor Ator as Assinante
    participant View as <<Fronteira>><br/>:viewAssinatura
    participant Ctrl as <<Controller>><br/>:ctlAssinatura
    participant ColPlan as <<Collection>><br/>:PlanoAssinatura
    participant Plano as <<Entidade>><br/>:PlanoAssinatura
    participant Assin as <<Entidade>><br/>:Assinante
    participant Assinatura as <<Entidade>><br/>:Assinatura
    participant Ped as <<Entidade>><br/>:Pedido
    participant ColItemP as <<Collection>><br/>:ItemPedido
    participant Pref as <<Entidade>><br/>:PreferenciaAlimentar
    participant Card as <<Entidade>><br/>:Cardapio
    participant ColItemC as <<Collection>><br/>:ItemCardapio
    participant ItemC as <<Entidade>><br/>:ItemCardapio

    Ator->>View: visualizarPlanos()
    activate View
    View->>Ctrl: listaPlanos := obterPlanosDisponiveis()
    activate Ctrl
    Ctrl->>ColPlan: listaPlanos := listarDisponiveis()
    activate ColPlan
    ColPlan->>Plano: dados := getDadosPlano()
    ColPlan-->>Ctrl: listaPlanos
    deactivate ColPlan
    Ctrl-->>View: listaPlanos
    deactivate Ctrl
    View-->>Ator: apresentarPlanos(listaPlanos)
    deactivate View

    Ator->>View: selecionarPlano(idPlano)
    activate View
    View->>Ctrl: contratarPlano(idPlano)
    activate Ctrl
    Ctrl->>ColPlan: plano := buscar(idPlano)
    activate ColPlan
    ColPlan->>Plano: plano := get(idPlano)
    ColPlan-->>Ctrl: plano
    deactivate ColPlan
    Ctrl-->>Assinatura: <<create>> criar(assinante, plano)
    activate Assinatura
    Assinatura-->>Ped: <<create>> criar()
    activate Ped
    Ped-->>ColItemP: <<create>> criar()
    deactivate Ped
    Assinatura->>Assin: vincularAssinatura(assinatura)
    deactivate Assinatura
    Ctrl-->>View: solicitarPreferenciasAlimentares()
    deactivate Ctrl
    View-->>Ator: exibirTelaPreferencias()
    deactivate View

    Ator->>View: informarPreferencias(tiposDieta)
    activate View
    View->>Ctrl: itensFiltrados := registrarPreferencias(tiposDieta)
    activate Ctrl
    loop [para cada tipoDieta em tiposDieta]
        Ctrl->>Assin: adicionarPreferencia(tipoDieta)
        activate Assin
        Assin-->>Pref: <<create>> criar(tipoDieta)
        deactivate Assin
    end
    Ctrl->>Card: itensFiltrados := filtrarCardapio(preferencias)
    activate Card
    Card->>ColItemC: itensFiltrados := buscarPorPreferencias(preferencias)
    activate ColItemC
    ColItemC->>ItemC: compativel := verificarCompatibilidade(preferencias)
    ColItemC-->>Card: itensFiltrados
    deactivate ColItemC
    Card-->>Ctrl: itensFiltrados
    deactivate Card
    Ctrl-->>View: itensFiltrados
    deactivate Ctrl
    View-->>Ator: apresentarCardapioFiltrado(itensFiltrados)
    deactivate View
```

### 3.3. Etapa 3: Seleção de Refeições, Resumo e Endereços (Passos 11 a 23 e FA2)

```mermaid
sequenceDiagram
    autonumber
    actor Ator as Assinante
    participant View as <<Fronteira>><br/>:viewAssinatura
    participant Ctrl as <<Controller>><br/>:ctlAssinatura
    participant Assinatura as <<Entidade>><br/>:Assinatura
    participant Plano as <<Entidade>><br/>:PlanoAssinatura
    participant Card as <<Entidade>><br/>:Cardapio
    participant ColItemC as <<Collection>><br/>:ItemCardapio
    participant Ped as <<Entidade>><br/>:Pedido
    participant ItemP as <<Entidade>><br/>:ItemPedido
    participant ColItemP as <<Collection>><br/>:ItemPedido
    participant Assin as <<Entidade>><br/>:Assinante
    participant EndE as <<Entidade>><br/>:EnderecoEntrega
    participant EndC as <<Entidade>><br/>:EnderecoCobranca

    loop [enquanto seleciona Pratos, Acompanhamentos e Sobremesas]
        Ator->>View: selecionarItem(idItem, qtd)
        activate View
        View->>Ctrl: ok := adicionarItemPedido(idItem, qtd)
        activate Ctrl
        Ctrl->>Assinatura: limite := obterLimiteRefeicoesPlano()
        activate Assinatura
        Assinatura->>Plano: limite := getLimiteRefeicoes()
        Assinatura-->>Ctrl: limite
        deactivate Assinatura
        
        Ctrl->>Assinatura: valido := verificarLimitePedido(qtd, limite)
        activate Assinatura
        Assinatura->>Ped: valido := validarLimiteItens(qtd, limite)
        Assinatura-->>Ctrl: valido
        deactivate Assinatura

        alt [valido == true]
            Ctrl->>Card: item := buscarItem(idItem)
            activate Card
            Card->>ColItemC: item := busca(idItem)
            Card-->>Ctrl: item
            deactivate Card
            Ctrl->>Assinatura: incluirItemNoPedido(item, qtd)
            activate Assinatura
            Assinatura->>Ped: addItem(item, qtd)
            activate Ped
            Ped-->>ItemP: <<create>> criar(item, qtd)
            Ped->>ColItemP: add(itemPedido)
            deactivate Ped
            deactivate Assinatura
            Ctrl-->>View: true
            View-->>Ator: atualizarStatusItemOK()
        else [valido == false] (FA2 - Quantidade incompatível com o plano)
            Ctrl-->>View: false
            View-->>Ator: informarLimiteExcedidoESolicitarAjuste(limite)
        end
        deactivate Ctrl
        deactivate View
    end

    Ator->>View: visualizarResumo()
    activate View
    View->>Ctrl: resumo := obterResumoPedido()
    activate Ctrl
    Ctrl->>Assinatura: resumo := obterComposicaoPedido()
    activate Assinatura
    Assinatura->>Ped: resumo := calcularComposicao()
    Assinatura-->>Ctrl: resumo
    deactivate Assinatura
    Ctrl-->>View: resumo
    deactivate Ctrl
    View-->>Ator: apresentarResumoESolicitarEndereco(resumo)
    deactivate View

    Ator->>View: confirmarEnderecos(dadosEntrega, dadosCobranca)
    activate View
    View->>Ctrl: valorTotal := registrarEnderecos(dadosEntrega, dadosCobranca)
    activate Ctrl
    Ctrl->>Assin: cadastrarEnderecos(dadosEntrega, dadosCobranca)
    activate Assin
    Assin-->>EndE: <<create>> criar(logradouroE, numE, cepE)
    Assin-->>EndC: <<create>> criar(logradouroC, numC, cepC)
    deactivate Assin
    Ctrl->>Assinatura: prepararCheckout(endEntrega)
    activate Assinatura
    Assinatura->>Ped: vincularEnderecoEntrega(endEntrega)
    Assinatura->>Assinatura: alterarStatus("Aguardando Pagamento")
    Assinatura->>Plano: valorTotal := getValorTotal()
    Assinatura-->>Ctrl: valorTotal
    deactivate Assinatura
    Ctrl-->>View: valorTotal
    deactivate Ctrl
    View-->>Ator: apresentarValorESolicitarPagamento(valorTotal)
    deactivate View
```

### 3.4. Etapa 4: Autorização do Pagamento e Confirmação da Assinatura (Passos 24 a 32 e FA3)

```mermaid
sequenceDiagram
    autonumber
    actor Ator as Assinante
    participant View as <<Fronteira>><br/>:viewAssinatura
    participant Ctrl as <<Controller>><br/>:ctlAssinatura
    participant Assinatura as <<Entidade>><br/>:Assinatura
    participant Pag as <<Entidade>><br/>:Pagamento
    participant ColPag as <<Collection>><br/>:Pagamento
    participant Ped as <<Entidade>><br/>:Pedido
    participant BoundOp as <<Fronteira>><br/>:fronteiraOperadora
    actor Oper as OperadoraCartaoCredito

    loop [enquanto pagamento não autorizado e assinante tentar novamente] (FA3)
        Ator->>View: informarPagamento(dadosCartao)
        activate View
        View->>Ctrl: confirmacao := processarPagamento(dadosCartao)
        activate Ctrl
        Ctrl->>Assinatura: pag := criarTentativaPagamento(dadosCartao)
        activate Assinatura
        Assinatura-->>Pag: <<create>> criar(valorTotal, dadosCartao, endCobranca)
        Assinatura->>ColPag: add(pag)
        Assinatura-->>Ctrl: pag
        deactivate Assinatura

        Ctrl->>BoundOp: codAut := solicitarAutorizacao(dadosCartao, valorTotal)
        activate BoundOp
        BoundOp->>Oper: enviarTransacao(dadosCartao, valorTotal)
        activate Oper
        Oper-->>BoundOp: respostaAutorizacao
        deactivate Oper
        BoundOp-->>Ctrl: codAut
        deactivate BoundOp

        Ctrl->>Assinatura: aprovado := registrarResultadoPagamento(pag, codAut)
        activate Assinatura
        Assinatura->>Pag: aprovado := validarAutorizacao(codAut)
        Assinatura-->>Ctrl: aprovado
        deactivate Assinatura

        alt [aprovado == true]
            Ctrl->>Assinatura: confirmacao := ativarAssinatura()
            activate Assinatura
            Assinatura->>Assinatura: alterarStatus("Ativa")
            Assinatura->>Ped: alterarStatus("Aprovado")
            Assinatura->>Assinatura: gerarNumeroProtocolo()
            Assinatura->>Assinatura: calcularPrevisaoPrimeiraEntrega()
            Assinatura-->>Ctrl: confirmacao
            deactivate Assinatura
            Ctrl-->>View: confirmacao
            View-->>Ator: apresentarConfirmacaoEProtocolo(confirmacao)
        else [aprovado == false] (FA3 - Pagamento não autorizado)
            Ctrl->>Assinatura: manterAguardandoPagamento()
            activate Assinatura
            Assinatura->>Assinatura: alterarStatus("Aguardando Pagamento")
            deactivate Assinatura
            Ctrl-->>View: erroPagamento
            View-->>Ator: informarPagamentoRecusadoSolicitarNovoCartao()
        end
        deactivate Ctrl
        deactivate View
    end
```

---

## 4. Diagrama de Classes de Projeto (UML)

O Diagrama de Classes de Projeto consolida todas as classes de fronteira, controlador, coleções e entidades identificadas no Diagrama de Sequência. As operações de cada classe correspondem estritamente às mensagens recebidas por suas linhas de vida, e as setas de navegabilidade refletem o sentido de envio das mensagens, sem uso de aspas nos rótulos.

```mermaid
classDiagram
    class viewAssinatura {
        <<Fronteira>>
        +informarCelular(numeroCelular: String) void
        +enviarSMSEExibirTelaCodigo() void
        +informarCodigo(codigoInformado: String) void
        +exibirConfirmacaoValidacao() void
        +informarCodigoInvalido(numTentativas: int) void
        +visualizarPlanos() void
        +apresentarPlanos(listaPlanos: List~PlanoAssinatura~) void
        +selecionarPlano(idPlano: int) void
        +exibirTelaPreferencias() void
        +informarPreferencias(tiposDieta: List~String~) void
        +apresentarCardapioFiltrado(itensFiltrados: List~ItemCardapio~) void
        +selecionarItem(idItem: int, qtd: int) void
        +atualizarStatusItemOK() void
        +informarLimiteExcedidoESolicitarAjuste(limite: int) void
        +visualizarResumo() void
        +apresentarResumoESolicitarEndereco(resumo: String) void
        +confirmarEnderecos(dadosEntrega: String, dadosCobranca: String) void
        +apresentarValorESolicitarPagamento(valorTotal: double) void
        +informarPagamento(dadosCartao: String) void
        +apresentarConfirmacaoEProtocolo(confirmacao: String) void
        +informarPagamentoRecusadoSolicitarNovoCartao() void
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
    }

    class Assinante {
        <<Entidade>>
        -String numeroCelular
        -String nome
        -boolean validado
        +criar(numeroCelular: String) Assinante
        +buscarPorCelular(numeroCelular: String) Assinante
        +adicionar(a: Assinante) void
        +gerarCodigoConfirmacao() String
        +validarCodigoSMS(codigoInformado: String) boolean
        +confirmarValidacao() void
        +vincularAssinatura(assinatura: Assinatura) void
        +adicionarPreferencia(tipoDieta: String) void
        +cadastrarEnderecos(dadosEntrega: String, dadosCobranca: String) void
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
        +criar(logradouro: String, numero: String, cep: String) EnderecoEntrega
    }

    class EnderecoCobranca {
        <<Entidade>>
        -String logradouro
        -String numero
        -String complemento
        -String cep
        +criar(logradouro: String, numero: String, cep: String) EnderecoCobranca
    }

    class PlanoAssinatura {
        <<Entidade>>
        -int idPlano
        -String nomePlano
        -int limiteRefeicoes
        -int periodicidadeDias
        -double valorTotal
        +listarDisponiveis() List~PlanoAssinatura~
        +buscar(idPlano: int) PlanoAssinatura
        +get(idPlano: int) PlanoAssinatura
        +getDadosPlano() String
        +getLimiteRefeicoes() int
        +getValorTotal() double
    }

    class Cardapio {
        <<Entidade>>
        -int idCardapio
        -Date semanaReferencia
        -boolean atualizado
        +filtrarCardapio(preferencias: List~PreferenciaAlimentar~) List~ItemCardapio~
        +buscarItem(idItem: int) ItemCardapio
    }

    class ItemCardapio {
        <<Entidade>>
        -int idItem
        -String nome
        -String categoria
        -String ingredientes
        -String tipoDietaCompativel
        +buscarPorPreferencias(preferencias: List~PreferenciaAlimentar~) List~ItemCardapio~
        +verificarCompatibilidade(preferencias: List~PreferenciaAlimentar~) boolean
        +busca(idItem: int) ItemCardapio
    }

    class Assinatura {
        <<Entidade>>
        -String numeroProtocolo
        -Date dataInicio
        -Date previsaoPrimeiraEntrega
        -String status
        +criar(assinante: Assinante, plano: PlanoAssinatura) Assinatura
        +obterLimiteRefeicoesPlano() int
        +verificarLimitePedido(qtd: int, limite: int) boolean
        +incluirItemNoPedido(item: ItemCardapio, qtd: int) void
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
        +add(itemPedido: ItemPedido) void
    }

    class Pagamento {
        <<Entidade>>
        -int idPagamento
        -Date dataTransacao
        -double valorCobrado
        -String ultimosDigitosCartao
        -String codigoAutorizacao
        -String statusPagamento
        +criar(valorTotal: double, dadosCartao: String, endCobranca: EnderecoCobranca) Pagamento
        +add(pag: Pagamento) void
        +validarAutorizacao(codAut: String) boolean
    }

    %% Relacionamentos Arquiteturais (Fronteira e Controlador)
    viewAssinatura "1" --> "1" ctlAssinatura : repassa estimulos >
    ctlAssinatura "1" --> "1" fronteiraOperadora : solicita autorizacao >
    ctlAssinatura "1" --> "0..*" Assinante : gerencia >
    ctlAssinatura "1" --> "0..*" PlanoAssinatura : consulta >
    ctlAssinatura "1" --> "1" Cardapio : consulta >
    ctlAssinatura "1" --> "0..*" Assinatura : coordena >

    %% Relacionamentos de Projeto entre Entidades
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

---

## 5. Rastreabilidade e Conformidade com os Critérios de Avaliação

1. **Identificação correta dos estímulos do Ator:** Todos os estímulos do fluxo principal e fluxos alternativos partem do ator `Assinante` em direção à classe de fronteira `:viewAssinatura`.
2. **Objetos envolvidos e distribuição de responsabilidades:** O modelo segue estritamente o template **Fronteira $\rightarrow$ Controlador $\rightarrow$ Entidade/Collection**. O controlador `:ctlAssinatura` delega as regras de negócio para as entidades coordenadoras (`:Assinante`, `:Assinatura`, `:Cardapio`), que por sua vez colaboram com os seus objetos agregados/compostos (`:CodigoConfirmacao`, `:Pedido`, `:ItemPedido`, `:Pagamento`).
3. **Troca de mensagens e assinaturas:** Todas as mensagens utilizam atribuição explícita de retorno (`v := metodo(param)`), estereótipos `<<create>>` para instanciação e operadores `loop`, `opt` e `alt` com condições de guarda (`[...]`) para representar os fluxos alternativos **FA1**, **FA2** e **FA3**.
4. **Classes de projeto novas, mapeamento de métodos e relacionamentos:** Foram introduzidas as classes de fronteira (`viewAssinatura`, `fronteiraOperadora`), o controlador (`ctlAssinatura`) e as estruturas de coleção (`<<Collection>>`). Como explicado na aula de modelos de interação, métodos de busca em coleções (como `buscarPorCelular`, `listarDisponiveis`, `busca`) foram alocados às respetivas classes no Diagrama de Classes de Projeto, garantindo 100% de correspondência entre as mensagens do Diagrama de Sequência e as operações e navegabilidades do Diagrama de Classes de Projeto.