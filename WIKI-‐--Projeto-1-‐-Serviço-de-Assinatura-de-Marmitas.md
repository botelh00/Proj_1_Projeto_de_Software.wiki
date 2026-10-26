# N1 - Entrega 1 - Protótipo (Sequência de Telas) e Lista de Classes Candidatas Identificadas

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

## 1. Lista de Classes Candidatas Identificadas

A identificação das classes baseou-se na extração de substantivos presentes na descrição do cenário.

* **Substantivos Candidatos Extraídos (Lista Bruta):** Assinante, Celular, SMS, Código de Confirmação, Plano de Assinatura, Preferência Alimentar, Cardápio, Prato Principal, Acompanhamento, Sobremesa, Pedido, Carrinho, Endereço de Entrega, Endereço de Cobrança, Pagamento, Cartão de Crédito, Operadora de Cartão de Crédito, Assinatura e Protocolo.
* **Refinamento e Eliminação:** Os substantivos correspondentes a atributos primitivos (como Celular, Cartão de Crédito e Protocolo) foram alocados dentro de suas respectivas classes, enquanto os diferentes tipos de pratos foram unificados em `ItemCardapio`.
* **Classes Validadas para o Domínio:** `Assinante`, `CodigoConfirmacao`, `PlanoAssinatura`, `PreferenciaAlimentar`, `Cardapio`, `ItemCardapio`, `Assinatura`, `Pedido`, `ItemPedido`, `EnderecoEntrega`, `EnderecoCobranca`, `Pagamento` e `OperadoraCartaoCredito`.

---

## 2. Sequência de Navegação: Fluxo Principal (Caminho Feliz)

**Passo 1: Autenticação (Identificação)**
* O usuário acessa a área de identificação e informa o seu número de celular (ex: `(11) 99999-0000`).
* O sistema envia um SMS contendo um código de verificação para o dispositivo do usuário.
* O usuário insere o código recebido de quatro dígitos (ex: `4 8 2 1`).
* O usuário aciona o botão **"Confirmar código"** para prosseguir.

**Passo 2: Seleção do Pacote (Planos de assinatura)**
* O sistema exibe as opções de planos de assinatura, indicando a quantidade de refeições e o preço de cada pacote.
* O usuário visualiza as opções disponíveis: Semanal (5 refeições · R$ 89), Mensal (20 refeições · R$ 320) e Pacote 15 dias (15 refeições · R$ 240).
* O usuário seleciona o plano desejado (ex: Semanal) e aciona o botão **"Selecionar plano"**.

**Passo 3: Filtragem de Cardápio (Preferências alimentares)**
* O sistema solicita a escolha de preferências alimentares para filtrar o menu, exibindo apenas o que se adequa ao perfil do cliente.
* O usuário visualiza opções como "Tradicional", "Vegetariana" e "Sem lactose".
* O usuário marca a restrição ou dieta desejada (ex: marcando um `X` em "Tradicional") e clica no botão **"Avançar"**.

**Passo 4: Montagem do Prato (Seleção de pratos)**
* O sistema apresenta a lista filtrada de pratos principais disponíveis (ex: Frango grelhado, Estrogonofe, Salada vegana).
* O usuário escolhe quais pratos deseja receber.
* Ao selecionar um prato (ex: Salada vegana), o sistema altera o status visual do item para `OK`.
* O usuário aciona o botão **"Ver acompanhamentos"**.

**Passo 5: Revisão e Checkout (Resumo e pagamento)**
* O sistema compila e exibe o resumo do pedido contendo os itens editados no plano (ex: Salada vegana 1x, Arroz integral 1x, Pudim 1x).
* O sistema apresenta o valor Total da assinatura (ex: `R$ 89`) e o Endereço de entrega (ex: `Rua das Flores, 123`).
* O usuário valida os dados e clica no botão **"Ir para pagamento"**.

**Passo 6: Validação do Processo (Confirmação)**
* O sistema processa o pagamento e exibe a tela de confirmação com um indicativo de sucesso (`OK`).
* O sistema apresenta as informações centrais da assinatura: o status ("Assinatura ativa"), o plano escolhido ("Plano semanal confirmado"), o número de identificação ("Assinatura #10432") e a data de início ("Primeira entrega: segunda-feira").

---

## 3. Telas do Protótipo

[prototipo_telas_Projeto_Software_revisado.pdf](https://github.com/user-attachments/files/32176167/prototipo_telas_Projeto_Software_revisado.pdf)

---

## 4. Vídeo Explicativo

[Clique aqui para assistir ao vídeo explicativo com a demonstração do fluxo e distribuição de responsabilidades](https://youtu.be/N9fYyseIxXU)

---

## 5. Distribuição de Responsabilidades

* **Pedro Nicoletti Galante:** Responsável pela estruturação e concepção do fluxo dos dois primeiros quadros do protótipo (Identificação e Planos de Assinatura), além de realizar todo o mapeamento inicial do projeto.
* **Daniel Arais Motta:** Responsável pela estruturação e concepção do fluxo do terceiro e quarto quadros do protótipo (Preferências Alimentares e Seleção de Pratos), além da edição e elaboração do vídeo explicativo do grupo.
* **Pedro Botelho:** Responsável pela estruturação e concepção do fluxo dos dois últimos quadros do protótipo (Resumo do Pedido e Confirmação), além da formatação e estruturação da documentação final nesta Wiki.