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
  1. **Identificação (Passos 1–4):** O Assinante informa seu número de celular, recebe um código por SMS, informa o código recebido e o sistema valida a autenticação.
  2. **Plano e Preferências (Passos 5–10):** O sistema apresenta os planos disponíveis (quantidade de refeições, periodicidade e valor); o Assinante seleciona o plano, registra suas preferências alimentares (tradicional, vegetariana, sem lactose) e o sistema filtra o cardápio da semana.
  3. **Montagem do Pedido e Endereços (Passos 11–23):** O Assinante seleciona pratos principais, acompanhamentos e sobremesas; o sistema valida a quantidade permitida pelo plano, apresenta o resumo do pedido, armazena os endereços de entrega e cobrança e altera o status da assinatura para *Aguardando Pagamento*.
  4. **Pagamento e Confirmação (Passos 24–32):** O Assinante informa os dados do cartão de crédito; o sistema solicita autorização à Operadora de Cartão de Crédito, registra o pagamento, altera o status da assinatura para *Ativa* e do pedido para *Aprovado*, gera o número de protocolo e exibe a mensagem de confirmação com a previsão da primeira entrega.
- **Fluxos Alternativos Contemplados:**
  * **FA1 – Código de confirmação inválido (Passos 3 e 4):** O sistema informa código inválido e permite até 3 tentativas; após 3 tentativas inválidas, encerra a validação e solicita o envio de um novo código.
  * **FA2 – Quantidade de refeições incompatível com o plano (Passos 10 a 18):** O sistema informa o limite de refeições do plano e solicita ajuste da seleção.
  * **FA3 – Pagamento não autorizado (Passos 26 e 27):** A assinatura permanece *Aguardando Pagamento*, permitindo informar outro cartão ou encerrar o processo sem ativação.
- **Protótipo de Telas Correspondente:**
  * [Visualizar Sequência de Navegação e Protótipo (Wiki Entrega 1)](https://github.com/botelh00/Proj_1_Projeto_de_Software/wiki/WIKI-%E2%80%90--Projeto-1-%E2%80%90-Servi%C3%A7o-de-Assinatura-de-Marmitas)
  * [Download do PDF das Telas do Protótipo](https://github.com/user-attachments/files/32176167/prototipo_telas_Projeto_Software_revisado.pdf)

---

## 1. Arquitetura de Projeto e Distribuição de Responsabilidades (BCE e GRASP)

Para a fase de projeto, o modelo dinâmico e estático foi estruturado seguindo o padrão arquitetural **Fronteira-Controlador-Entidade (Boundary-Controller-Entity)** e os princípios **GRASP** de atribuição de responsabilidades (*Controller*, *Information Expert*, *Creator*, *Low Coupling* e *High Cohesion*), preservando o encapsulamento, a alta coesão e o baixo acoplamento:

- **Objetos de Fronteira (`<<Fronteira>>`):** Encapsulam a interação direta com os atores externos do caso de uso, sem concentrar regras de negócio.
  * `viewAssinatura`: Interface gráfica que recebe os estímulos gerados pelo ator principal (`Assinante`) a partir das telas do protótipo e os repassa ao controlador.
  * `fronteiraOperadora`: Interface de comunicação externa responsável por intermediar o envio da transação para o ator secundário (`OperadoraCartaoCredito`) e receber a confirmação de autorização.
- **Objeto Controlador (`<<Controller>>`):**
  * `ctlAssinatura`: Coordena a realização do processo de negócio "Assinar Plano de Refeições", recebendo as requisições da fronteira e delegando o processamento para as coleções e para os objetos de entidade que detêm o conhecimento sobre o domínio.
- **Coleções (`<<Collection>>`):** Estruturas de dados em memória que agrupam referências para múltiplas instâncias de um mesmo tipo conceitual (`ColAssinantes` e `ColPlanos`), isolando operações de busca e listagem.
- **Objetos de Entidade (`<<Entidade>>`):** Classes conceituais persistentes que armazenam os atributos de negócio e colaboram entre si (`Assinante`, `CodigoConfirmacao`, `PlanoAssinatura`, `PreferenciaAlimentar`, `Cardapio`, `ItemCardapio`, `Assinatura`, `Pedido`, `ItemPedido`, `EnderecoEntrega`, `EnderecoCobranca`, `Pagamento` e `OperadoraCartaoCredito`).

| Classe de Projeto Nova | Estereótipo | Responsabilidade e Justificativa no Cenário |
| :--- | :---: | :--- |
| `viewAssinatura` | `<<Fronteira>>` | Captura as interações do ator principal (`Assinante`) e exibe as telas do protótipo sem conter lógica de domínio. |
| `fronteiraOperadora` | `<<Fronteira>>` | Isola o protocolo de integração externa com o ator secundário (`OperadoraCartaoCredito`). |
| `ctlAssinatura` | `<<Controller>>` | Atua como coordenador central do caso de uso, repassando estímulos da interface para as entidades coordenadoras. |
| `ColAssinantes` | `<<Collection>>` | Mantém a coleção de objetos `Assinante` em memória para busca por número de celular e inserção. |
| `ColPlanos` | `<<Collection>>` | Mantém o catálogo de objetos `PlanoAssinatura` disponíveis para listagem e recuperação por identificador. |

---

## 2. Mapeamento de Estímulos do Ator e Realização do Cenário

A tabela abaixo relaciona cada estímulo gerado pelo ator no fluxo do caso de uso com a mensagem capturada pela fronteira, a delegação no controlador e os objetos que colaboram na resposta:

| Etapa do Cenário / Protótipo | Estímulo do Ator (`Assinante`) | Mensagem na `<<Fronteira>>` (`viewAssinatura`) | Delegação no `<<Controller>>` (`ctlAssinatura`) | Objetos `<<Entidade>>` e `<<Collection>>` Envolvidos |
| :--- | :--- | :--- | :--- | :--- |
| **1. Identificação (Passos 1–4 / FA1)** | Informa celular e valida código SMS | `informarCelular(numeroCelular)`<br>`informarCodigo(numeroCelular, codigoInformado)` | `solicitarAutenticacao(numeroCelular)`<br>`validarCodigo(numeroCelular, codigoInformado)` | `ColAssinantes`, `Assinante`, `CodigoConfirmacao` |
| **2. Plano e Dieta (Passos 5–10)** | Visualiza planos, seleciona pacote e informa dieta | `visualizarPlanos()`<br>`selecionarPlano(idPlano)`<br>`informarPreferencias(tiposDieta)` | `obterPlanosDisponiveis()`<br>`contratarPlano(idPlano)`<br>`registrarPreferencias(tiposDieta)` | `ColPlanos`, `PlanoAssinatura`, `Assinatura`, `Pedido`, `Assinante`, `PreferenciaAlimentar`, `Cardapio`, `ItemCardapio` |
| **3. Pedido e Endereço (Passos 11–23 / FA2)** | Seleciona refeições, revisa resumo e informa endereços | `selecionarItem(idItem, qtd)`<br>`visualizarResumo()`<br>`confirmarEnderecos(dadosEntrega, dadosCobranca)` | `adicionarItemPedido(idItem, qtd)`<br>`obterResumoPedido()`<br>`registrarEnderecos(dadosEntrega, dadosCobranca)` | `Assinatura`, `PlanoAssinatura`, `Cardapio`, `ItemCardapio`, `Pedido`, `ItemPedido`, `Assinante`, `EnderecoEntrega`, `EnderecoCobranca` |
| **4. Pagamento (Passos 24–32 / FA3)** | Informa dados do cartão e recebe protocolo | `informarPagamento(dadosCartao)`<br>`cancelarTentativaPagamento()` | `processarPagamento(dadosCartao)`<br>`encerrarSemAtivacao()` | `Assinatura`, `Pagamento`, `fronteiraOperadora`, `Pedido` |

---

## 3. Diagrama de Sequência (UML)

O modelo de interação encontra-se modularizado em quatro quadros sequenciais (`3.1` a `3.4`), contemplando os estereótipos arquiteturais (`<<Fronteira>>`, `<<Controller>>`, `<<Collection>>`, `<<Entidade>>`), a sintaxe formal de mensagens com atribuição de retorno (`v := metodo(param)`), a criação dinâmica de instâncias (`<<create>>`) e os fragmentos combinados (`loop`, `opt` e `alt`) com condições de guarda explícitas para os fluxos alternativos **FA1**, **FA2** e **FA3**.

### 3.1. Etapa 1: Identificação do Assinante e Validação por SMS (Passos 1 a 4 e FA1)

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

### 3.2. Etapa 2: Seleção do Plano e Preferências Alimentares (Passos 5 a 10)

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

### 3.3. Etapa 3: Seleção de Refeições, Resumo e Endereços (Passos 11 a 23 e FA2)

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

### 3.4. Etapa 4: Autorização do Pagamento e Confirmação da Assinatura (Passos 24 a 32 e FA3)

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

## 4. Diagrama de Classes de Projeto (UML)

O Diagrama de Classes de Projeto consolida todas as classes de fronteira, controlador, coleções e entidades identificadas no Diagrama de Sequência. As operações de cada classe correspondem estritamente às mensagens recebidas por suas linhas de vida, e as setas de navegabilidade refletem o sentido de envio das mensagens, sem uso de aspas nos rótulos.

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

---

## 5. Rastreabilidade e Conformidade com os Critérios de Avaliação

1. **Identificação correta dos estímulos do Ator (1,0 pt):** Todos os estímulos do fluxo principal e dos fluxos alternativos partem do ator `Assinante` em direção à classe de fronteira `:viewAssinatura`.
2. **Objetos envolvidos e distribuição de responsabilidades (4,0 pts):** O modelo segue estritamente o template **Fronteira $\rightarrow$ Controlador $\rightarrow$ Entidade/Collection**. O controlador `:ctlAssinatura` delega as regras de negócio para as entidades coordenadoras (`:Assinante`, `:Assinatura`, `:Cardapio`), que por sua vez gerenciam limites de pedidos e estados junto aos seus objetos agregados e compostos (`:CodigoConfirmacao`, `:Pedido`, `:ItemPedido`, `:Pagamento`), garantindo baixo acoplamento e alta coesão.
3. **Troca de mensagens e assinaturas (2,0 pts):** Todas as mensagens utilizam a sintaxe formal com atribuição explícita de retorno (`v := metodo(param)`), estereótipos `<<create>>` para instanciação e operadores `loop`, `opt` e `alt` com condições de guarda (`[...]`) para representar os fluxos alternativos **FA1**, **FA2** e **FA3**.
4. **Classes de projeto novas, mapeamento de métodos e relacionamentos (3,0 pts):** Foram introduzidas as classes de fronteira (`viewAssinatura`, `fronteiraOperadora`), o controlador (`ctlAssinatura`) e as estruturas de coleção (`ColAssinantes`, `ColPlanos`). Os métodos de busca em coleções (como `buscarPorCelular`, `listarDisponiveis`, `buscar`) foram alocados às respectivas classes `<<Collection>>` no Diagrama de Classes de Projeto, garantindo 100% de correspondência entre as mensagens do Diagrama de Sequência e as operações e navegabilidades do Diagrama de Classes de Projeto.

---

## 6. Checklist de Autoavaliação (Anexo)

**Projeto:** Minha Refeição – Serviço de Assinatura de Marmitas<br>
**Grupo:** Daniel Arais Motta (RA: 10419718); Pedro Nicoletti Galante (RA: 10436275); Pedro Botelho (RA: 10738317)<br>
**Cenário de uso:** Assinar Plano de Refeições | **Data:** 22/10/2026

> 📎 **[Clique aqui para baixar o arquivo Checklistfeita_Autoavaliacao_Sequencia_Classes_Projeto.pdf](https://github.com/user-attachments/files/33881699/Checklistfeita_Autoavaliacao_Sequencia_Classes_Projeto.pdf)**

### 1. Estímulos do ator e respostas do sistema (1,0 / 1,0 ponto)
| Verificação | Autoavaliação | Evidência na Wiki |
| :--- | :---: | :--- |
| Cada ação do ator prevista no cenário aparece como mensagem ou interação correspondente. | **[x] Sim** | 2. Mapeamento de Estímulos do Ator e Diagramas de Sequência 3.1 a 3.4. |
| O sistema responde a cada estímulo, inclusive nas condições de erro previstas. | **[x] Sim** | Fragmentos combinados de fluxos alternativos (FA1, FA2 e FA3) nos diagramas. |
| As interações estão na ordem do cenário de uso e correspondem ao protótipo. | **[x] Sim** | Etapas sequenciais numeradas de 3.1 a 3.4. |

### 2. Objetos envolvidos na resposta aos estímulos (2,0 / 2,0 pontos)
| Verificação | Autoavaliação | Evidência na Wiki |
| :--- | :---: | :--- |
| As lifelines representam instâncias/objetos pertinentes ao cenário, com nomes e tipos claros. | **[x] Sim** | 1. Arquitetura de Projeto e Distribuição de Responsabilidades. |
| Foram identificados objetos de interface (boundary), controle (control) e domínio (entity), quando necessários. | **[x] Sim** | Fronteira, Controller, Collection e Entidade descritos na Seção 1 e diagramas. |
| Cada objeto tem uma responsabilidade justificável; não há objetos supérfluos. | **[x] Sim** | Aplicação do padrão BCE e princípios GRASP na Seção 1. |
| Integrações externas previstas no cenário estão representadas (ex.: operadora de cartão). | **[x] Sim** | Classe `fronteiraOperadora` e ator `OperadoraCartaoCredito` documentados na Seção 1 e no diagrama 3.4. |

### 3. Distribuição das responsabilidades entre objetos (2,0 / 2,0 pontos)
| Verificação | Autoavaliação | Evidência na Wiki |
| :--- | :---: | :--- |
| A interface recebe interações do ator, sem concentrar regras de negócio indevidamente. | **[x] Sim** | Seção "1. Arquitetura de Projeto e Distribuição de Responsabilidades" e os fluxos dos Diagramas de Sequência, onde a `viewAssinatura` apenas capta e repassa as interações. |
| Objetos de controle coordenam o fluxo e delegam responsabilidades adequadamente. | **[x] Sim** | Seção "1. Arquitetura de Projeto e Distribuição de Responsabilidades", que define o `ctlAssinatura` como o coordenador central, e a delegação de tarefas visível nas etapas dos Diagramas de Sequência. |
| Objetos de domínio executam responsabilidades coerentes com seus dados. | **[x] Sim** | Diagramas de Sequência onde, por exemplo, a entidade `Assinatura` gerencia limites de pedidos e estados, suportado pelo ponto 2 da seção "5. Rastreabilidade e Conformidade com os Critérios de Avaliação". |
| Não há um único objeto realizando todas as operações do cenário. | **[x] Sim** | Ponto 2 da seção "5. Rastreabilidade e Conformidade com os Critérios de Avaliação", que detalha a colaboração e distribuição de tarefas entre o controlador e entidades como `Assinante`, `Assinatura` e `Cardapio`. |

### 4. Mensagens e assinaturas de métodos (2,0 / 2,0 pontos)
| Verificação | Autoavaliação | Evidência na Wiki |
| :--- | :---: | :--- |
| As mensagens têm nomes de operações significativos e verbos adequados. | **[x] Sim** | Tabela "2. Mapeamento de Estímulos do Ator" e as respectivas chamadas documentadas nos Diagramas de Sequência 3.1 a 3.4. |
| As assinaturas apresentam parâmetros e tipos coerentes quando necessários. | **[x] Sim** | Diagrama de Classes de Projeto na seção 4, que especifica claramente os tipos de dados (ex.: `String`, `int`, `double`, `List`) nos atributos e métodos. |
| Retornos e resultados relevantes são claros e consistentes com as mensagens. | **[x] Sim** | Ponto 3 da seção "5. Rastreabilidade e Conformidade com os Critérios de Avaliação", o qual confirma a utilização da sintaxe formal com atribuição explícita de retorno (`v := metodo(param)`) em todas as mensagens dos diagramas. |
| Fragmentos alt/opt/loop e condições de guarda são utilizados corretamente quando necessários. | **[x] Sim** | Texto introdutório da seção "3. Diagrama de Sequência (UML)" e o ponto 3 da seção 5, que documentam o uso dos operadores e condições de guarda. |
| Os fluxos alternativos e de exceção do cenário foram contemplados. | **[x] Sim** | Diagramas de Sequência 3.1, 3.3 e 3.4, que contemplam explicitamente as exceções mapeadas como FA1 (código inválido), FA2 (quantidade incompatível) e FA3 (pagamento não autorizado). |

### 5. Novas classes de projeto identificadas (1,0 / 1,0 ponto)
| Verificação | Autoavaliação | Evidência na Wiki |
| :--- | :---: | :--- |
| Classes adicionais necessárias foram identificadas a partir das interações (ex.: controlador, coleção, serviço/processador). | **[x] Sim** | Seção 1, "Arquitetura de Projeto e Distribuição de Responsabilidades", e o texto descritivo do Diagrama de Classes e do ponto 4 da seção 5, que documentam a introdução do controlador (`ctlAssinatura`) e das estruturas de coleção (`<<Collection>>`). |
| Cada classe nova possui responsabilidade definida e justificativa no cenário. | **[x] Sim** | Seção 1, onde estão explicitadas as justificativas do padrão BCE (Fronteira-Controlador-Entidade), especificando a função coordenadora do Controller e o papel de armazenamento em memória das coleções. |
| As classes de projeto não foram confundidas com atores ou telas do protótipo. | **[x] Sim** | Seções 1 e 5 (ponto 4), que clarificam a divisão estrutural: as telas/interações são as classes Fronteira (`viewAssinatura` e `fronteiraOperadora`), mantendo distinção arquitetural em relação aos atores externos (`Assinante`, `OperadoraCartaoCredito`) e às classes de projeto. |

### 6. Rastreabilidade das operações (1,0 / 1,0 ponto)
| Verificação | Autoavaliação | Evidência na Wiki |
| :--- | :---: | :--- |
| Cada operação relevante enviada a um objeto tem correspondência na classe receptora. | **[x] Sim** | Tópico "4. Diagrama de Classes de Projeto (UML)" e o ponto 4 da seção "5. Rastreabilidade e Conformidade com os Critérios de Avaliação", que atesta 100% de correspondência entre as mensagens e as operações. |
| Nomes, parâmetros, tipos e retornos dos métodos são consistentes nos dois diagramas. | **[x] Sim** | Ponto 4 da seção "5. Rastreabilidade", o qual garante a consistência das operações mapeadas. |
| Não há métodos alocados na classe errada. | **[x] Sim** | O ponto 4 da seção 5 explica e justifica explicitamente a alocação de métodos de busca nas respectivas classes de coleção. |

### 7. Relacionamentos e tipos de relacionamento (1,0 / 1,0 ponto)
| Verificação | Autoavaliação | Evidência na Wiki |
| :--- | :---: | :--- |
| As relações entre classes derivam das interações e responsabilidades observadas. | **[x] Sim** | Tópico "4. Diagrama de Classes de Projeto (UML)", que consolida todas as classes e respectivas operações derivadas das linhas de vida. |
| Associação, dependência, agregação, composição ou generalização são usados somente quando justificados. | **[x] Sim** | O Diagrama de Classes documentado na seção 4 utiliza os relacionamentos corretos com base nas entidades apresentadas. |
| Multiplicidades e navegabilidade são coerentes quando aplicáveis; a notação UML está correta. | **[x] Sim** | O texto introdutório da seção 4 indica especificamente que "as setas de navegabilidade refletem o sentido de envio das mensagens, sem uso de aspas nos rótulos". |

### Conferência Específica do Cenário e da Publicação
- [x] Validação de celular e código SMS, inclusive código inválido e limite de tentativas.
- [x] Seleção do plano, preferências alimentares e itens do cardápio.
- [x] Verificação da quantidade de refeições permitida pelo plano.
- [x] Registro do endereço e transição para Aguardando Pagamento.
- [x] Autorização com operadora de cartão e tratamento de pagamento não autorizado.
- [x] Após aprovação: pagamento registrado, assinatura Ativa, pedido Aprovado, protocolo e confirmação.
- [x] Existe uma seção da Wiki para cada cenário de caso de uso.
- [x] Cada seção contém cenário, protótipo, diagrama de sequência e diagrama de classes de projeto correspondente.
- [x] Os dois diagramas estão legíveis, identificados e atualizados na mesma versão.
- [x] As classes, métodos e relacionamentos são consistentes entre os diagramas.
- [x] O link da Wiki está acessível e foi incluído na entrega da tarefa.
