# N2 - Entrega 4 - Implementação do Cenário do Caso de Uso em Java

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
- [Repositório com Código-Fonte em Java](https://github.com/botelh00/Proj_1_Projeto_de_Software)

---

## 1. Arquitetura e Correspondência entre UML e Código Java

A implementação em Java traduz diretamente a arquitetura **BCE (Boundary-Controller-Entity)**, os padrões **GRASP** e as mensagens numeradas (`1:` a `65:`) do Diagrama de Sequência Unificado e do Diagrama de Classes de Projeto:

| Camada / Estereótipo UML | Pacote Java | Classes Implementadas | Responsabilidade na Execução |
| :--- | :--- | :--- | :--- |
| `<<Fronteira>>` | `fronteira` | `viewAssinatura`, `fronteiraOperadora` | Recebe os estímulos de negócio do ator `Assinante` e realiza a comunicação externa com a `OperadoraCartaoCredito`. |
| `<<Controller>>` | `controle` | `ctlAssinatura` | Coordena o fluxo do caso de uso, repassando as chamadas da fronteira para as coleções e entidades coordenadoras. |
| `<<Collection>>` | `colecao` | `ColecaoPlanoAssinatura`, `ColecaoProduto`, `ColecaoItemPedido` | Manipula os multiobjetos em memória de planos disponíveis, produtos do cardápio e itens compostos no pedido (`obterPlanosDisponiveis`, `buscarCompativeis`, `busca`, `addItem`). |
| `<<Entidade>>` | `entidade` | `Assinante`, `CodigoConfirmacao`, `PlanoAssinatura`, `PreferenciaAlimentar`, `Cardapio`, `Produto`, `PratoPrincipal`, `Acompanhamento`, `Sobremesa`, `Assinatura`, `Pedido`, `ItemPedido`, `Endereco`, `Entrega`, `Pagamento`, `OperadoraCartaoCredito` | Executam as regras de negócio do domínio, polimorfismo de produtos, autenticação SMS (FA1), validação de limite de refeições (FA2) e ativação pós-pagamento (FA3). |
| **Persistência** | `persistencia` | `ArquivoCSV` | Persiste os registros das assinaturas confirmadas em `dados/assinaturas.csv`. |

---

## 2. Evidência de Execução (Fluxo Principal e Fluxos Alternativos FA1, FA2 e FA3)

Abaixo está o log de execução da classe `Main`, exercitando todas as etapas do Diagrama de Sequência Unificado (mensagens `1` a `65`) e os fluxos alternativos **FA1**, **FA2** e **FA3**:

```text
================================================================================
  MINHA REFEIÇÃO - SIMULAÇÃO COMPLETA DO CASO DE USO (MENSAGENS 1 A 65)
  Arquitetura BCE (Boundary-Controller-Entity) + Padrões GRASP
================================================================================

>>> ETAPA 1: Autenticação do Assinante via SMS (Msgs 1 a 12 | Inclui FA1)

[1: solicitarAssinatura] Celular informado: 11987654321
  [SMS Enviado] Código de confirmação enviado para o celular: 123456

[7: autenticarAssinante] Código informado pelo usuário: 000000
  -> [ERRO - FA1] Código SMS inválido! Tentativa inválida registrada (1/3).

[7: autenticarAssinante] Código informado pelo usuário: 123456
  -> [OK] Assinante autenticado com sucesso!

>>> ETAPA 2: Consulta e Seleção de Plano de Assinatura (Msgs 13 a 23)

[13: consultarPlanos] Consultando planos de assinatura disponíveis:
  [1] Plano Semanal            | Limite:  5 refeições | Ciclo:  7 dias | Valor: R$ 89,00
  [2] Pacote 15 Dias           | Limite: 15 refeições | Ciclo: 15 dias | Valor: R$ 240,00
  [3] Plano Mensal             | Limite: 20 refeições | Ciclo: 30 dias | Valor: R$ 320,00

[17: contratarPlano] Selecionando plano ID: 1
  -> [OK] Assinatura criada com o plano: Plano Semanal (Limite: 5 refeições).

>>> ETAPA 3: Definição de Preferências Alimentares e Filtro de Cardápio (Msgs 24 a 30)

[24: definirPreferenciasAlimentares] Preferência informada: Vegetariana
  -> Cardápio filtrado (8 produtos compatíveis):
     [3] Lasanha de Berinjela     | Prato Principal (320g) | Ingredientes: Berinjela, molho de tomate, queijo minas | Dietas: Tradicional, Vegetariana
     [4] Moqueca de Palmito       | Prato Principal (280g) | Ingredientes: Palmito pupunha, leite de coco, pimentoes | Dietas: Tradicional, Vegetariana, Sem lactose
     [5] Arroz Integral com Brocolis | Acompanhamento (150g) | Ingredientes: Arroz integral, brocolis no vapor, alho | Dietas: Tradicional, Vegetariana, Sem lactose
     [6] Pure de Batata Cremoso   | Acompanhamento (150g) | Ingredientes: Batata inglesa, manteiga, leite integral | Dietas: Tradicional, Vegetariana
     [7] Mix de Legumes Assados   | Acompanhamento (180g) | Ingredientes: Abobrinha, cenoura, batata-doce, alecrim | Dietas: Tradicional, Vegetariana, Sem lactose
     [8] Mousse de Maracuja       | Sobremesa (Com açúcar) | Ingredientes: Polpa de maracuja, creme de leite | Dietas: Tradicional, Vegetariana
     [9] Salada de Frutas Frescas | Sobremesa (Zero açúcar) | Ingredientes: Manga, morango, kiwi, laranja | Dietas: Tradicional, Vegetariana, Sem lactose
     [10] Chia Pudding com Frutas Vermelhas | Sobremesa (Zero açúcar) | Ingredientes: Semente de chia, leite de amendoas, morango | Dietas: Tradicional, Vegetariana, Sem lactose

>>> ETAPA 4: Inclusão de Refeições no Pedido (Msgs 31 a 41 | Inclui FA2)

[31: incluirRefeicao] Solicitando inclusão do produto ID=3, Qtd=6
  -> [BLOQUEADO - FA2] Quantidade excede o limite de 5 refeições do plano ou produto inválido. Ajuste a quantidade!

[31: incluirRefeicao] Solicitando inclusão do produto ID=3, Qtd=2
  -> [OK] Produto adicionado ao pedido! Total parcial: 2/5 refeições.

[31: incluirRefeicao] Solicitando inclusão do produto ID=5, Qtd=2
  -> [OK] Produto adicionado ao pedido! Total parcial: 4/5 refeições.

[31: incluirRefeicao] Solicitando inclusão do produto ID=9, Qtd=1
  -> [OK] Produto adicionado ao pedido! Total parcial: 5/5 refeições.

>>> ETAPA 5: Revisão do Pedido e Configuração de Entrega (Msgs 42 a 53)

[42: revisarPedido] Exibindo composição atual do pedido:
  - 2x Lasanha de Berinjela [Prato Principal (320g)]
  - 2x Arroz Integral com Brocolis [Acompanhamento (150g)]
  - 1x Salada de Frutas Frescas [Sobremesa (Zero açúcar)]
  Total de refeições selecionadas: 5

[46: agendarEntrega] Informando endereço de entrega: Rua das Flores, 123 - CEP 01000-000
  -> [OK] Entrega configurada para: Rua das Flores, 123 (Apto/Casa) - CEP 01000-000
  -> Status da Assinatura: Aguardando Pagamento | Valor para pagamento: R$ 89,00

>>> ETAPA 6: Processamento de Pagamento e Ativação (Msgs 54 a 65 | Inclui FA3)

[54: efetuarPagamento] Processando pagamento com cartão: 4111-2222-3333-0000
  -> [RECUSADO - FA3] Transação negada pela operadora de cartão!
  -> Status da Assinatura mantido como: Aguardando Pagamento
  -> Por favor, informe um novo cartão de crédito válido.

[54: efetuarPagamento] Processando pagamento com cartão: 5555-4444-3333-1234
  -> [APROVADO] Transação autorizada pela operadora!
  -> Status da Assinatura : Ativa
  -> Status do Pedido     : Aprovado
  -> Status da Entrega    : Programada (Previsão 1ª Entrega: 18/11/2026)
  -> Número de Protocolo  : MR-20261115-6355
  -> Registro salvo em CSV: dados/assinaturas.csv

================================================================================
  SIMULAÇÃO CONCLUÍDA COM SUCESSO!
================================================================================
```

---

## 3. Persistência de Dados (`dados/assinaturas.csv`)

Os registros das assinaturas ativas são persistidos em disco pela classe `ArquivoCSV` no arquivo `dados/assinaturas.csv`:

```csv
Protocolo;DataInicio;StatusAssinatura;CelularAssinante;PreferenciaAlimentar;Plano;ValorTotal;ItensPedido;StatusPedido;EnderecoEntrega;PrevisaoPrimeiraEntrega;StatusEntrega;StatusPagamento
MR-20261115-6767;15/11/2026 17:54:24;Ativa;11987654321;Vegetariana;Plano Semanal;89.00;2x Lasanha de Berinjela | 2x Arroz Integral com Brocolis | 1x Salada de Frutas Frescas;Aprovado;Rua das Flores, 123 (Apto/Casa) - CEP 01000-000;18/11/2026;Programada;Aprovado
MR-20261115-6355;15/11/2026 17:57:18;Ativa;11987654321;Vegetariana;Plano Semanal;89.00;2x Lasanha de Berinjela | 2x Arroz Integral com Brocolis | 1x Salada de Frutas Frescas;Aprovado;Rua das Flores, 123 (Apto/Casa) - CEP 01000-000;18/11/2026;Programada;Aprovado
```

---

## 4. Repositório do Código-Fonte e Vídeo Demonstrativo

* **Código-Fonte e README com Instruções de Execução:** [Acessar Repositório Principal no GitHub](https://github.com/botelh00/Proj_1_Projeto_de_Software)
* **Vídeo Explicativo (UML + Código Java + Execução):** [Clique aqui para assistir ao vídeo demonstrativo no YouTube](https://youtu.be/aIbSVEkI_AM)