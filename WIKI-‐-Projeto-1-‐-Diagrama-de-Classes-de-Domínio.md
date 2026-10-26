# N1 - Entrega 2 - Diagrama de Classes de Domínio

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

## 1. Abordagem e Decisões de Modelagem

Para a construção do modelo de domínio do cenário **Assinar Plano de Refeições**, a equipe analisou o fluxo principal e os fluxos alternativos do caso de uso, extraindo as classes conceituais que representam as regras de negócio da plataforma:

* **Identificação e Validação (`Assinante` e `CodigoConfirmacao`):** O registro de validação por SMS foi modelado na classe `CodigoConfirmacao`, permitindo rastrear o código gerado, a quantidade de tentativas e o status de validação.
* **Catálogo e Filtragem (`Cardapio`, `ItemCardapio` e `PreferenciaAlimentar`):** A classe `Cardapio` agrega os objetos `ItemCardapio` disponíveis na semana, que são filtrados conforme a `PreferenciaAlimentar` definida pelo assinante.
* **Composição do Pedido (`Assinatura`, `PlanoAssinatura`, `Pedido` e `ItemPedido`):** A relação entre `Pedido` e `ItemPedido` é modelada como **Composição**, pois os itens selecionados dependem existencialmente do pedido. A classe `ItemPedido` registra a quantidade selecionada, permitindo validar o limite estipulado pelo `PlanoAssinatura`.
* **Endereços e Faturamento (`EnderecoEntrega`, `EnderecoCobranca`, `Pagamento` e `OperadoraCartaoCredito`):** Os endereços foram separados segundo seu papel no domínio e vinculados por **Associação Simples** ao `Assinante`, ao `Pedido` e ao `Pagamento`. A relação entre `Assinatura` e `Pagamento` possui multiplicidade `1..*`, contemplando o histórico de tentativas caso ocorra recusa pela `OperadoraCartaoCredito`.

---

## 2. Dicionário de Classes de Domínio

* **Assinante:** Cliente que utiliza a plataforma para contratar um plano de assinatura de marmitas.
* **CodigoConfirmacao:** Registro do código enviado por SMS para validar o número de celular do assinante, controlando o limite de tentativas.
* **PlanoAssinatura:** Pacote comercial ofertado (Semanal, Quinzenal ou Mensal) contendo limite de refeições, periodicidade de entrega e valor.
* **PreferenciaAlimentar:** Perfil ou restrição dietética do assinante (ex.: tradicional, vegetariana, sem lactose).
* **Cardapio:** Conjunto atualizado semanalmente que agrega as opções de refeições disponíveis na plataforma.
* **ItemCardapio:** Opção individual de alimentação disponível no cardápio (Prato Principal, Acompanhamento ou Sobremesa).
* **Assinatura:** Contrato firmado pelo assinante vinculado a um plano, contendo status, número de protocolo e previsão da primeira entrega.
* **Pedido:** Consolidação das refeições selecionadas pelo assinante para entrega em um ciclo da assinatura.
* **ItemPedido:** Classe que associa um item do cardápio ao pedido, especificando a quantidade escolhida.
* **EnderecoEntrega:** Local físico informado e validado para o envio das marmitas do pedido.
* **EnderecoCobranca:** Endereço vinculado aos dados de faturamento do pagamento.
* **Pagamento:** Transação financeira referente à cobrança da assinatura, registrando valor, data, código de autorização e status.
* **OperadoraCartaoCredito:** Entidade externa responsável por processar e autorizar a transação de pagamento via cartão de crédito.

---

## 3. Diagrama de Classes de Domínio (UML)

### 3.1. Modelo de Domínio Refinado (Alinhado à Entrega 3)

```mermaid
classDiagram
    class Assinante {
        -String numeroCelular
        -String nome
        -boolean validado
    }

    class CodigoConfirmacao {
        -String codigoGerado
        -Date dataHoraEnvio
        -int tentativas
        -boolean validado
    }

    class PreferenciaAlimentar {
        -String tipoDieta
    }

    class EnderecoEntrega {
        -String logradouro
        -String numero
        -String complemento
        -String cep
    }

    class EnderecoCobranca {
        -String logradouro
        -String numero
        -String complemento
        -String cep
    }

    class PlanoAssinatura {
        -String nomePlano
        -int limiteRefeicoes
        -int periodicidadeDias
        -double valorTotal
    }

    class Cardapio {
        -Date semanaReferencia
        -boolean atualizado
    }

    class ItemCardapio {
        -String nome
        -String categoria
        -String ingredientes
        -String tipoDietaCompativel
    }

    class Assinatura {
        -String numeroProtocolo
        -Date dataInicio
        -Date previsaoPrimeiraEntrega
        -String status
    }

    class Pedido {
        -Date dataSelecao
        -String statusPedido
    }

    class ItemPedido {
        -int quantidade
    }

    class Pagamento {
        -Date dataTransacao
        -double valorCobrado
        -String ultimosDigitosCartao
        -String codigoAutorizacao
        -String statusPagamento
    }

    class OperadoraCartaoCredito {
        -String nomeOperadora
    }

    Assinante "1" -- "1..*" CodigoConfirmacao : valida >
    Assinante "1" -- "1..*" PreferenciaAlimentar : define >
    Assinante "1" -- "1..*" EnderecoEntrega : cadastra >
    Assinante "1" -- "1..*" EnderecoCobranca : informa >
    Assinante "1" -- "0..*" Assinatura : contrata >

    Cardapio "1" o-- "1..*" ItemCardapio : agrega >

    Assinatura "0..*" -- "1" PlanoAssinatura : vinculada a >
    Assinatura "1" -- "1..*" Pedido : origina >
    Assinatura "1" -- "1..*" Pagamento : registra >

    Pedido "1" *-- "1..*" ItemPedido : contem >
    Pedido "0..*" -- "1" EnderecoEntrega : entregue em >
    ItemPedido "0..*" -- "1" ItemCardapio : especifica >

    Pagamento "0..*" -- "1" EnderecoCobranca : faturado em >
    Pagamento "0..*" -- "1" OperadoraCartaoCredito : autorizado por >
```

### 3.2. Versão Original (Submetida na N1)

<img width="1800" height="1800" alt="Diagramas" src="https://github.com/user-attachments/assets/ea9c785a-c8cc-4987-9fab-a383a6e92f7d" />