```markdown
# Protótipo de Telas: Minha Refeição

**Aplicativo:** Minha Refeição[cite: 4]
**Cenário de uso:** Assinar Plano de Refeições[cite: 4]
**Disciplina:** Projeto de Software[cite: 4]
**Autores:** Daniel Arais Motta, Pedro Nicoletti Galante, Pedro Botelho[cite: 4]

---

## 1. Sequência de Navegação: Fluxo Principal (Caminho Feliz)

**Passo 1: Autenticação de Usuário (Identificação)**
* O usuário acessa a área de identificação e informa seu número de celular (ex: `(11) 99999-0000`)[cite: 4].
* O sistema envia um SMS contendo um código de verificação para o dispositivo do usuário[cite: 4].
* O usuário insere o código recebido de quatro dígitos (ex: `4 8 2 1`)[cite: 4].
* O usuário aciona o botão **"Confirmar código"** para prosseguir[cite: 4].

**Passo 2: Seleção do Pacote (Planos de assinatura)**
* O sistema exibe as opções de planos de assinatura, mostrando a quantidade de refeições e o preço de cada pacote[cite: 4].
* O usuário visualiza as opções disponíveis: Semanal (5 refeições · R$ 89), Mensal (20 refeições · R$ 320) e Pacote 15 dias (15 refeições · R$ 240)[cite: 4].
* O usuário seleciona o plano desejado (ex: Semanal) e aciona o botão **"Selecionar plano"**[cite: 4].

**Passo 3: Filtragem de Cardápio (Preferências alimentares)**
* O sistema solicita a escolha de preferências alimentares para filtrar o menu, exibindo somente o que se adequa ao perfil do cliente[cite: 4].
* O usuário visualiza opções como "Tradicional", "Vegetariana" e "Sem lactose"[cite: 4].
* O usuário marca a restrição ou dieta desejada (ex: marcando um `X` em "Tradicional") e clica no botão **"Avançar"**[cite: 4].

**Passo 4: Montagem do Prato (Seleção de pratos)**
* O sistema apresenta a lista filtrada de pratos principais disponíveis (ex: Frango grelhado, Estrogonofe, Salada vegana)[cite: 4].
* O usuário escolhe quais pratos serão recebidos[cite: 4].
* Ao selecionar um prato (ex: Salada vegana), o sistema altera o status visual do item para `OK`[cite: 4].
* O usuário aciona o botão **"Ver acompanhamentos"**[cite: 4].

**Passo 5: Revisão e Checkout (Resumo e pagamento)**
* O sistema compila e exibe o resumo do pedido contendo os itens editados no plano (ex: Salada vegana 1x, Arroz integral 1x, Pudim 1x)[cite: 4].
* O sistema apresenta o valor Total da assinatura (ex: `R$ 89`) e o Endereço de entrega (ex: `Rua das Flores, 123`)[cite: 4].
* O usuário valida os dados e clica no botão **"Ir para pagamento"**[cite: 4].

**Passo 6: Validação do Processo (Confirmação)**
* O sistema processa o pagamento e exibe a tela de confirmação com um indicativo de sucesso (`OK`)[cite: 4].
* O sistema apresenta as informações centrais da assinatura: o status ("Assinatura ativa"), o plano escolhido ("Plano semanal confirmado"), o número de identificação ("Assinatura #10432") e a data de início ("Primeira entrega: segunda-feira")[cite: 4].

---

## 2. Telas do Protótipo
[prototipo_telas_Projeto_Software_revisado.pdf](https://github.com/user-attachments/files/32175180/prototipo_telas_Projeto_Software_revisado.pdf)


## 3. Vídeo Explicativo
[Clique aqui para assistir ao vídeo explicativo com a demonstração do fluxo e distribuição de responsabilidades](COLE_AQUI_O_LINK_DO_VIDEO_DO_GRUPO)

```