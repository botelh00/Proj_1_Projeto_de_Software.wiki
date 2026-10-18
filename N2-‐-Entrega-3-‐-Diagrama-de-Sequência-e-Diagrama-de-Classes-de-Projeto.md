# N2 - Entrega 3 - Diagrama de Sequência e Diagrama de Classes de Projeto

**Aplicativo:** Minha Refeição
**Cenário:** Assinar Plano de Refeições
**Disciplina:** Projeto de Software
**Autores:** Daniel Arais Motta, Pedro Nicoletti Galante, Pedro Botelho

---

## 1. Arquitetura de Projeto e Evolução do Modelo

Para a fase de projeto, o modelo conceitual foi refinado incorporando os elementos operacionais do cenário e os padrões GRASP de atribuição de responsabilidades. Além de consolidar as entidades de negócio (`Assinante`, `CodigoConfirmacao`, `PlanoAssinatura`, `PreferenciaAlimentar`, `Cardapio`, `ItemCardapio`, `Assinatura`, `Pedido`, `ItemPedido`, `EnderecoEntrega`, `EnderecoCobranca`, `Pagamento` e `OperadoraCartaoCredito`), foram introduzidas classes específicas de projeto a partir das interações do Diagrama de Sequência:

* **Controlador (`ControladorAssinatura`):** Classe de fronteira lógica que recebe todos os estímulos gerados pelo ator `Assinante` na interface (protótipo) e delega as operações para as classes de negócio e serviços.
* **Collections (`CatalogoPlanos` e `Cardapio`):** Estruturas responsáveis por armazenar, buscar e filtrar as coleções de `PlanoAssinatura` disponíveis e os objetos `ItemCardapio` ativos na semana.
* **Processadores e Serviços (`ProcessadorPagamento` e `ServicoSMS`):** Classes fabricadas para isolar a lógica de integração com sistemas externos (envio de SMS do `CodigoConfirmacao` e solicitação de autorização junto à `OperadoraCartaoCredito`, suportando múltiplas tentativas de cobrança).

---

## 2. Identificação dos Estímulos do Ator e Troca de Mensagens

A tabela abaixo mapeia os estímulos gerados pelo `Assinante` (alinhados ao protótipo de telas e ao fluxo do caso de uso) e a respectiva resposta coordenada pelo sistema:

| Passo do Cenário / Protótipo | Estímulo do Ator (`Assinante`) | Método no Controlador | Objetos Envolvidos na Resposta |
| :--- | :--- | :--- | :--- |
| **1. Identificação (Celular)** | Informa número de celular | `solicitarCodigo(numeroCelular)` | `Assinante`, `CodigoConfirmacao`, `ServicoSMS` |
| **2. Validação do Código** | Insere código SMS e confirma | `validarCodigo(codigoInformado)` | `Assinante`, `CodigoConfirmacao` |
| **3. Seleção de Plano** | Visualiza e seleciona pacote | `obterPlanos()` / `selecionarPlano(idPlano)` | `CatalogoPlanos`, `PlanoAssinatura`, `Assinatura`, `Pedido` |
| **4. Preferências Alimentares** | Marca restrições/dieta e avança | `registrarPreferencias(tiposDieta)` | `Assinante`, `PreferenciaAlimentar`, `Cardapio`, `ItemCardapio` |
| **5. Seleção de Refeições** | Escolhe pratos, acompanhamentos e sobremesas | `adicionarItemPedido(idItem, qtd)` | `PlanoAssinatura`, `Cardapio`, `ItemCardapio`, `Pedido`, `ItemPedido` |
| **6. Revisão e Endereços** | Valida resumo e informa endereços | `obterResumoPedido()` / `registrarEnderecos(...)` | `Pedido`, `Assinante`, `EnderecoEntrega`, `EnderecoCobranca`, `Assinatura` |
| **7. Pagamento e Confirmação** | Informa dados do cartão e finaliza | `realizarPagamento(dadosCartao)` | `Assinatura`, `Pagamento`, `ProcessadorPagamento`, `OperadoraCartaoCredito`, `Pedido` |

---
## 3. Diagrama de Sequência (UML)

Para garantir a legibilidade e o padrão visual da UML, o fluxo do caso de uso foi estruturado em quatro subfluxos sequenciais correspondentes às etapas de interação do ator.

### 3.1. Etapa 1: Identificação e Validação do Código SMS (Passos 1 a 4)

```mermaid
sequenceDiagram
    autonumber
    actor Ator as :Assinante (Ator)
    participant Ctrl as :ControladorAssinatura
    participant Assin as :Assinante
    participant Cod as :CodigoConfirmacao
    participant SMS as :ServicoSMS

    Ator->>Ctrl: solicitarCodigo(numeroCelular)
    activate Ctrl
    Ctrl->>Assin: criar(numeroCelular)
    Ctrl->>Cod: gerarCodigo(numeroCelular)
    Cod-->>Ctrl: codigoGerado
    Ctrl->>SMS: enviarSMS(numeroCelular, codigoGerado)
    SMS-->>Ctrl: true
    Ctrl-->>Ator: solicitarConfirmacaoCodigo()
    deactivate Ctrl

    Ator->>Ctrl: validarCodigo(codigoInformado)
    activate Ctrl
    Ctrl->>Cod: conferirCodigo(codigoInformado)
    Cod-->>Ctrl: codigoValido
    Ctrl->>Assin: confirmarValidacao()
    Ctrl-->>Ator: confirmacaoSucesso()
    deactivate Ctrl
```

### 3.2. Etapa 2: Seleção do Plano e Preferências Alimentares (Passos 5 a 10)

```mermaid
sequenceDiagram
    autonumber
    actor Ator as :Assinante (Ator)
    participant Ctrl as :ControladorAssinatura
    participant CatPlan as :CatalogoPlanos
    participant Assinatura as :Assinatura
    participant Ped as :Pedido
    participant Assin as :Assinante
    participant Pref as :PreferenciaAlimentar
    participant Card as :Cardapio

    Ator->>Ctrl: obterPlanos()
    activate Ctrl
    Ctrl->>CatPlan: listarPlanosDisponiveis()
    CatPlan-->>Ctrl: listaPlanos
    Ctrl-->>Ator: exibirPlanos(listaPlanos)
    deactivate Ctrl

    Ator->>Ctrl: selecionarPlano(idPlano)
    activate Ctrl
    Ctrl->>CatPlan: buscarPlano(idPlano)
    CatPlan-->>Ctrl: planoSelecionado
    Ctrl->>Assinatura: criar(assinante, planoSelecionado)
    Assinatura->>Ped: criar()
    Ctrl-->>Ator: solicitarPreferencias()
    deactivate Ctrl

    Ator->>Ctrl: registrarPreferencias(tiposDieta)
    activate Ctrl
    Ctrl->>Pref: criar(tipoDieta)
    Ctrl->>Assin: adicionarPreferencia(pref)
    Ctrl->>Card: buscarItensPorPreferencia(preferencias)
    Card-->>Ctrl: itensFiltrados
    Ctrl-->>Ator: exibirCardapioFiltrado(itensFiltrados)
    deactivate Ctrl
```

### 3.3. Etapa 3: Seleção de Refeições e Endereços (Passos 11 a 23)

```mermaid
sequenceDiagram
    autonumber
    actor Ator as :Assinante (Ator)
    participant Ctrl as :ControladorAssinatura
    participant Plano as :PlanoAssinatura
    participant Card as :Cardapio
    participant Ped as :Pedido
    participant ItemP as :ItemPedido
    participant EndE as :EnderecoEntrega
    participant EndC as :EnderecoCobranca
    participant Assinatura as :Assinatura

    Ator->>Ctrl: adicionarItemPedido(idItem, qtd)
    activate Ctrl
    Ctrl->>Plano: obterLimiteRefeicoes()
    Plano-->>Ctrl: limitePlano
    Ctrl->>Ped: validarLimiteItens(qtd, limitePlano)
    Ped-->>Ctrl: true
    Ctrl->>Card: obterItem(idItem)
    Card-->>Ctrl: itemCardapio
    Ctrl->>Ped: adicionarItem(itemCardapio, qtd)
    Ped->>ItemP: criar(itemCardapio, qtd)
    Ctrl-->>Ator: itemAdicionadoOK()
    deactivate Ctrl

    Ator->>Ctrl: obterResumoPedido()
    activate Ctrl
    Ctrl->>Ped: calcularResumo()
    Ped-->>Ctrl: composicaoPedido
    Ctrl-->>Ator: exibirResumoESolicitarEndereco(composicaoPedido)
    deactivate Ctrl

    Ator->>Ctrl: registrarEnderecos(dadosEntrega, dadosCobranca)
    activate Ctrl
    Ctrl->>EndE: criar(logradouro, numero, cep)
    Ctrl->>EndC: criar(logradouro, numero, cep)
    Ctrl->>Ped: definirEnderecoEntrega(endEntrega)
    Ctrl->>Assinatura: atualizarStatus("Aguardando Pagamento")
    Ctrl->>Assinatura: calcularValorTotal()
    Assinatura-->>Ctrl: valorTotal
    Ctrl-->>Ator: solicitarDadosPagamento(valorTotal)
    deactivate Ctrl
```

### 3.4. Etapa 4: Pagamento e Confirmação da Assinatura (Passos 24 a 32)

```mermaid
sequenceDiagram
    autonumber
    actor Ator as :Assinante (Ator)
    participant Ctrl as :ControladorAssinatura
    participant Assinatura as :Assinatura
    participant Pag as :Pagamento
    participant ProcPag as :ProcessadorPagamento
    participant Oper as :OperadoraCartaoCredito
    participant Ped as :Pedido

    Ator->>Ctrl: realizarPagamento(numCartao, titular, validade, cvv)
    activate Ctrl
    Ctrl->>Assinatura: registrarTentativaPagamento(valorTotal, numCartao)
    Assinatura->>Pag: criar(valorTotal, numCartao)
    Assinatura-->>Ctrl: pagamento
    
    Ctrl->>ProcPag: processarTransacao(pagamento, titular, validade, cvv)
    activate ProcPag
    ProcPag->>Oper: solicitarAutorizacao(numCartao, valor, validade, cvv)
    Oper-->>ProcPag: codigoAutorizacao
    ProcPag->>Pag: registrarResultado(codigoAutorizacao)
    Pag-->>ProcPag: true
    ProcPag-->>Ctrl: pagamentoAprovado
    deactivate ProcPag

    Ctrl->>Assinatura: ativarAssinatura()
    activate Assinatura
    Assinatura->>Assinatura: gerarNumeroProtocolo()
    Assinatura->>Assinatura: calcularPrevisaoPrimeiraEntrega()
    Assinatura->>Ped: atualizarStatusPedido("Aprovado")
    Assinatura-->>Ctrl: protocolo
    deactivate Assinatura

    Ctrl-->>Ator: exibirConfirmacao(protocolo, previsaoEntrega)
    deactivate Ctrl
```

---

## 4. Diagrama de Classes de Projeto (UML)

O Diagrama de Classes de Projeto abaixo mapeia todas as classes participantes do Diagrama de Sequência, incluindo visibilidade dos atributos (`-`), métodos públicos (`+`) com suas assinaturas completas, direções de navegabilidade (`-->`), dependências (`..>`), agregações (`o--`) e composições (`*--`).

```mermaid
classDiagram
    class ControladorAssinatura {
        -Assinante assinanteAtual
        -Assinatura assinaturaAtual
        +solicitarCodigo(numeroCelular: String) boolean
        +validarCodigo(codigoInformado: String) boolean
        +obterPlanos() List~PlanoAssinatura~
        +selecionarPlano(idPlano: int) void
        +registrarPreferencias(tiposDieta: List~String~) List~ItemCardapio~
        +adicionarItemPedido(idItem: int, quantidade: int) boolean
        +obterResumoPedido() Pedido
        +registrarEnderecos(logradouroE: String, numE: String, cepE: String, logradouroC: String, numC: String, cepC: String) double
        +realizarPagamento(numCartao: String, titular: String, validade: String, cvv: String) String
    }

    class Assinante {
        -String numeroCelular
        -String nome
        -boolean validado
        +criar(numeroCelular: String) Assinante
        +confirmarValidacao() void
        +adicionarPreferencia(pref: PreferenciaAlimentar) void
        +vincularEnderecoEntrega(endEntrega: EnderecoEntrega) void
        +vincularEnderecoCobranca(endCobranca: EnderecoCobranca) void
    }

    class CodigoConfirmacao {
        -String codigoGerado
        -Date dataHoraEnvio
        -int tentativas
        -boolean validado
        +gerarCodigo(numeroCelular: String) CodigoConfirmacao
        +conferirCodigo(codigoInformado: String) boolean
        +registrarTentativaInvalida() int
    }

    class ServicoSMS {
        -String provedorGateway
        +enviarSMS(numeroCelular: String, codigoGerado: String) boolean
    }

    class PreferenciaAlimentar {
        -int idPreferencia
        -String tipoDieta
        +criar(tipoDieta: String) PreferenciaAlimentar
        +getTipoDieta() String
    }

    class EnderecoEntrega {
        -String logradouro
        -String numero
        -String complemento
        -String cep
        -String instrucoesEntrega
        +criar(logradouro: String, numero: String, cep: String) EnderecoEntrega
        +validarEndereco() boolean
    }

    class EnderecoCobranca {
        -String logradouro
        -String numero
        -String complemento
        -String cep
        +criar(logradouro: String, numero: String, cep: String) EnderecoCobranca
    }

    class CatalogoPlanos {
        -List~PlanoAssinatura~ planosDisponiveis
        +listarPlanosDisponiveis() List~PlanoAssinatura~
        +buscarPlano(idPlano: int) PlanoAssinatura
    }

    class PlanoAssinatura {
        -int idPlano
        -String nomePlano
        -int limiteRefeicoes
        -int periodicidadeDias
        -double valorTotal
        +obterLimiteRefeicoes() int
        +getValorTotal() double
        +getPeriodicidadeDias() int
    }

    class Cardapio {
        -int idCardapio
        -Date semanaReferencia
        -boolean atualizado
        +buscarItensPorPreferencia(preferencias: List~PreferenciaAlimentar~) List~ItemCardapio~
        +obterItem(idItem: int) ItemCardapio
    }

    class ItemCardapio {
        -int idItem
        -String nome
        -String categoria
        -String ingredientes
        -String tipoDietaCompativel
        +ehCompativel(pref: PreferenciaAlimentar) boolean
    }

    class Assinatura {
        -String numeroProtocolo
        -Date dataInicio
        -Date previsaoPrimeiraEntrega
        -String status
        +criar(assinante: Assinante, plano: PlanoAssinatura) Assinatura
        +atualizarStatus(novoStatus: String) void
        +calcularValorTotal() double
        +registrarTentativaPagamento(valorTotal: double, numCartao: String) Pagamento
        +ativarAssinatura() String
        +gerarNumeroProtocolo() String
        +calcularPrevisaoPrimeiraEntrega() Date
        +manterStatusAguardandoPagamento() void
    }

    class Pedido {
        -int idPedido
        -Date dataSelecao
        -String statusPedido
        +criar() Pedido
        +validarLimiteItens(quantidade: int, limitePlano: int) boolean
        +adicionarItem(item: ItemCardapio, quantidade: int) void
        +calcularResumo() String
        +definirEnderecoEntrega(endEntrega: EnderecoEntrega) void
        +atualizarStatusPedido(status: String) void
    }

    class ItemPedido {
        -int quantidade
        -double subtotalItem
        +criar(item: ItemCardapio, quantidade: int) ItemPedido
        +getQuantidade() int
    }

    class ProcessadorPagamento {
        -String idTerminal
        +processarTransacao(pagamento: Pagamento, titular: String, validade: String, cvv: String) boolean
    }

    class Pagamento {
        -int idPagamento
        -Date dataTransacao
        -double valorCobrado
        -String ultimosDigitosCartao
        -String codigoAutorizacao
        -String statusPagamento
        +criar(valorTotal: double, numCartao: String) Pagamento
        +registrarResultado(codigoAutorizacao: String) boolean
    }

    class OperadoraCartaoCredito {
        -String nomeOperadora
        -String endpointAutorizacao
        +solicitarAutorizacao(numCartao: String, valor: double, validade: String, cvv: String) String
    }

    %% Relacionamentos do Controlador e Serviços (Dependências e Navegabilidade de Projeto)
    ControladorAssinatura --> "1" CatalogoPlanos : consulta >
    ControladorAssinatura --> "1" Cardapio : filtra >
    ControladorAssinatura --> "1" ProcessadorPagamento : aciona >
    ControladorAssinatura ..> ServicoSMS : utiliza >
    ControladorAssinatura --> "0..*" Assinante : gerencia >
    ControladorAssinatura --> "0..*" Assinatura : coordena >

    %% Relacionamentos de Domínio Refinados para Projeto
    Assinante "1" --> "1..*" CodigoConfirmacao : valida >
    Assinante "1" --> "1..*" PreferenciaAlimentar : define >
    Assinante "1" --> "1..*" EnderecoEntrega : cadastra >
    Assinante "1" --> "1..*" EnderecoCobranca : informa >
    Assinante "1" --> "0..*" Assinatura : contrata >

    CatalogoPlanos "1" o-- "1..*" PlanoAssinatura : mantem >
    Cardapio "1" o-- "1..*" ItemCardapio : agrega >

    Assinatura "0..*" --> "1" PlanoAssinatura : vinculada a >
    Assinatura "1" --> "1..*" Pedido : origina >
    Assinatura "1" --> "1..*" Pagamento : registra >

    Pedido "1" *-- "1..*" ItemPedido : contem >
    Pedido "0..*" --> "1" EnderecoEntrega : entregue em >
    ItemPedido "0..*" --> "1" ItemCardapio : especifica >

    ProcessadorPagamento ..> Pagamento : atualiza >
    ProcessadorPagamento --> "1" OperadoraCartaoCredito : solicita autorizacao >
    Pagamento "0..*" --> "1" EnderecoCobranca : faturado em >
```

---

## 5. Matriz de Rastreabilidade (Sequência x Classes de Projeto)

Para garantir a consistência estrutural do modelo de projeto:
1. **Mapeamento de Métodos:** Todas as mensagens enviadas entre as linhas de vida no Diagrama de Sequência foram convertidas em operações públicas nas respectivas classes receptoras no Diagrama de Classes de Projeto (por exemplo, `conferirCodigo()` em `CodigoConfirmacao`, `buscarItensPorPreferencia()` em `Cardapio`, `validarLimiteItens()` em `Pedido` e `solicitarAutorizacao()` em `OperadoraCartaoCredito`).
2. **Mapeamento de Relacionamentos:**
   * **Composição (`*--`):** Mantida estritamente entre `Pedido` e `ItemPedido`, pois os itens do pedido não existem sem o pedido que os contém.
   * **Agregação (`o--`):** Aplicada em `Cardapio` com `ItemCardapio` e em `CatalogoPlanos` com `PlanoAssinatura`, representando coleções de objetos independentes.
   * **Associação Navegável (`-->`) e Dependência (`..>`):** Derivadas diretamente das chamadas síncronas do Diagrama de Sequência, permitindo que as instâncias localizem umas às outras em tempo de execução (como `Assinatura` mantendo histórico de `1..*` tentativas de `Pagamento` e `ProcessadorPagamento` comunicando-se com `OperadoraCartaoCredito`).