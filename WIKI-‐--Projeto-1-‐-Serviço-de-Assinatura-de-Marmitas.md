# N1 - Entrega 1: Protótipo (Sequência de Telas) e Lista de Classes Candidatas Identificadas

**Aplicação:** Minha Refeição
**Cenário de uso:** Assinar Plano de Refeições
**Disciplina:** Projeto de Software
**Autores:** Daniel Arais Motta, Pedro Nicoletti Galante, Pedro Botelho

---

## 1. Lista de Classes Candidatas Identificadas

A identificação das classes baseou-se na extração de substantivos presentes na descrição do cenário.

* **Substantivos Candidatos Extraídos (Lista Bruta):** Assinante, Celular, SMS, Código, Plano de Assinatura, Preferência Alimentar, Cardápio, Prato Principal, Acompanhamento, Sobremesa, Pedido, Carrinho, Endereço de Entrega, Pagamento, Cartão de Crédito, Operadora, Assinatura e Protocolo.


---

## 2. Sequência de Navegação: Fluxo Principal (Caminho Feliz)

**Passo 1: Autenticação (Identificação)**
* O utilizador acede à área de identificação e informa o seu número de telemóvel (ex: `(11) 99999-0000`).
* O sistema envia um SMS que contém um código de verificação para o dispositivo do utilizador.
* O utilizador insere o código recebido de quatro dígitos (ex: `4 8 2 1`).
* O utilizador aciona o botão **"Confirmar código"** para prosseguir.

**Passo 2: Seleção do Pacote (Planos de assinatura)**
* O sistema exibe as opções de planos de assinatura, indicando a quantidade de refeições e o preço de cada pacote.
* O utilizador visualiza as opções disponíveis: Semanal (5 refeições · R$ 89), Mensal (20 refeições · R$ 320) e Pacote 15 dias (15 refeições · R$ 240).
* O utilizador seleciona o plano pretendido (ex: Semanal) e aciona o botão **"Selecionar plano"**.

**Passo 3: Filtragem de Cardápio (Preferências alimentares)**
* O sistema solicita a indicação de preferências alimentares para filtrar o menu, exibindo apenas o que se adequa ao perfil do cliente.
* O utilizador visualiza opções como "Tradicional", "Vegetariana" e "Sem lactose".
* O utilizador marca a restrição ou dieta pretendida (ex: assinalando um `X` em "Tradicional") e clica no botão **"Avançar"**.

**Passo 4: Montagem do Prato (Seleção de pratos)**
* O sistema apresenta a lista filtrada de pratos principais disponíveis (ex: Frango grelhado, Estrogonofe, Salada vegana).
* O utilizador escolhe quais os pratos que pretende receber.
* Ao selecionar um prato (ex: Salada vegana), o sistema altera o estado visual do item para `OK`.
* O utilizador aciona o botão **"Ver acompanhamentos"**.

**Passo 5: Revisão e Checkout (Resumo e pagamento)**
* O sistema compila e exibe o resumo do pedido que contém os itens editados no plano (ex: Salada vegana 1x, Arroz integral 1x, Pudim 1x).
* O sistema apresenta o valor Total da assinatura (ex: `R$ 89`) e o Endereço de entrega (ex: `Rua das Flores, 123`).
* O utilizador valida os dados e clica no botão **"Ir para pagamento"**.

**Passo 6: Validação do Processo (Confirmação)**
* O sistema processa o pagamento e exibe o ecrã de confirmação com um indicativo de sucesso (`OK`).
* O sistema apresenta as informações centrais da assinatura: o estado ("Assinatura ativa"), o plano escolhido ("Plano semanal confirmado"), o número de identificação ("Assinatura #10432") e a data de início ("Primeira entrega: segunda-feira").

---

## 3. Ecrãs do Protótipo
[prototipo_telas_Projeto_Software_revisado.pdf](https://github.com/user-attachments/files/32176167/prototipo_telas_Projeto_Software_revisado.pdf)

## 4. Vídeo Explicativo
[Clique aqui para assistir ao vídeo explicativo com a demonstração do fluxo e distribuição de responsabilidades](https://youtu.be/N9fYyseIxXU)

---

## 5. Distribuição de Responsabilidades

* **Pedro Nicoletti Galante:** Responsável pela estruturação e conceção do fluxo dos dois primeiros quadros do protótipo (Identificação e Planos de Assinatura), além de realizar todo o mapeamento inicial do projeto.
* **Daniel Arais Motta:** Responsável pela estruturação e conceção do fluxo do terceiro e quarto quadros do protótipo (Preferências Alimentares e Seleção de Pratos), além da edição e elaboração do vídeo explicativo do grupo.
* **Pedro Botelho:** Responsável pela estruturação e conceção do fluxo dos dois últimos quadros do protótipo (Resumo do Pedido e Confirmação), além da formatação e estruturação da documentação final nesta Wiki.