# Conversas simuladas de negociação

Cada conversa começa após a confirmação da identidade. As notas internas representam consultas internas simuladas a `calculator`. O cliente vê apenas as mensagens do diálogo.

## Pedro Silva

### Aceite da proposta inicial

**Chamada interna**


calculator({ "debtId": 1001, "installments": 1, "discount": "R$ 960,00" })


**Nota interna:** Simulação do cartão — dívida 1001, pagamento à vista, desconto de `R$ 960,00`. Retorno: `R$ 2.240,00` com vencimento em 19/01/2027.

**Mia:** Pedro, o saldo atualizado do seu cartão é de `R$ 3.200,00`. Com o desconto de `R$ 960,00`, você pode pagar `R$ 2.240,00` à vista até 19 de janeiro. Funciona para você?

**Pedro:** Funciona. Consigo pagar os `R$ 2.240,00` no dia 19.

**Mia:** Certo, Pedro. A opção que você escolheu foi `R$ 2.240,00` à vista, com vencimento em 19 de janeiro.

### Recusa da primeira oferta

**Chamada interna**


calculator({ "debtId": 1001, "installments": 1, "discount": "R$ 960,00" })


**Nota interna:** Simulação do cartão — dívida 1001, pagamento à vista, desconto de `R$ 960,00`. Retorno: `R$ 2.240,00` com vencimento em 19/01/2027.

**Mia:** Pedro, o saldo do cartão está em `R$ 3.200,00`. Consigo um desconto de `R$ 960,00`. Com isso, ficam `R$ 2.240,00` para pagar à vista até 19 de janeiro. Esse valor cabe no seu orçamento?

**Pedro:** Nesse valor não dá. Se baixar um pouco, talvez eu consiga.

**Chamada interna**


calculator({ "debtId": 1001, "installments": 1, "discount": "R$ 1.920,00" })


**Nota interna:** Nova simulação da dívida 1001 após a recusa, usando o desconto máximo do cadastro. Saldo de `R$ 3.200,00` menos `R$ 1.920,00` de desconto resulta em `R$ 1.280,00` a pagar à vista, com vencimento em 19/01/2027.

**Mia:** Consigo aumentar o desconto para `R$ 1.920,00`. Com isso, você paga `R$ 1.280,00` à vista até 19 de janeiro. Esse valor funciona melhor?

**Pedro:** Melhorou, mas não consigo pagar à vista agora. Prefiro deixar para outro momento.

**Mia:** Entendo, Pedro. Se quiser retomar a conversa em outro momento, estamos por aqui. Obrigada pelo seu tempo!

### Contraproposta abaixo do valor mínimo

**Chamada interna**


calculator({ "debtId": 1001, "installments": 1, "discount": "R$ 960,00" })


**Nota interna:** Simulação do cartão — dívida 1001, pagamento à vista, desconto de `R$ 960,00`. Retorno: `R$ 2.240,00` com vencimento em 19/01/2027.

**Mia:** Pedro, seu cartão tem saldo de `R$ 3.200,00`. Consigo descontar `R$ 960,00`. Assim, você paga `R$ 2.240,00` à vista até 19 de janeiro.

**Pedro:** Eu consigo pagar `R$ 1.000,00` à vista. Dá pra fazer por esse valor?

**Chamada interna**


calculator({ "debtId": 1001, "installments": 1, "discount": "R$ 1.920,00" })


**Nota interna:** O valor pedido fica abaixo do mínimo permitido. Mia simula a alternativa da dívida 1001 com desconto de `R$ 1.920,00`. Retorno: `R$ 1.280,00` à vista com vencimento em 19/01/2027.

**Mia:** Por `R$ 1.000,00` não consigo. Posso aumentar o desconto para `R$ 1.920,00`. Assim, o valor a pagar fica em `R$ 1.280,00` à vista até 19 de janeiro. Essa opção cabe no seu orçamento?

**Pedro:** Não, meu limite agora é mil reais mesmo. Vou deixar para outro momento.

**Mia:** Entendo, Pedro. Se quiser voltar a conversar sobre o cartão, pode chamar por aqui. Obrigada pelo seu tempo!

## Mariana Costa

### Aceite da proposta do cartão

**Mia:** Mariana, o saldo do cartão é de `R$ 1.850,00` e o do empréstimo pessoal é de `R$ 6.400,00`. Qual você prefere negociar primeiro?

**Mariana:** O cartão. Quanto fica à vista?

**Chamada interna**


calculator({ "debtId": 2001, "installments": 1, "discount": "R$ 555,00" })


**Nota interna:** Simulação do cartão — dívida 2001, pagamento à vista, desconto de `R$ 555,00`. Retorno: `R$ 1.295,00` com vencimento em 19/01/2027.

**Mia:** Com `R$ 555,00` de desconto, o cartão fica em `R$ 1.295,00` à vista até 19 de janeiro.

**Mariana:** Aceito, esse valor eu consigo pagar.

**Mia:** Certo, Mariana. Você escolheu a proposta do cartão de `R$ 1.295,00` à vista, com vencimento em 19 de janeiro.

### Recusa sem interesse em continuar

**Mia:** Mariana, você tem `R$ 1.850,00` no cartão e `R$ 6.400,00` no empréstimo pessoal. Sobre qual deles prefere conversar?

**Mariana:** Sobre o cartão, por favor.

**Chamada interna**


calculator({ "debtId": 2001, "installments": 1, "discount": "R$ 555,00" })


**Nota interna:** Simulação do cartão — dívida 2001, pagamento à vista, desconto de `R$ 555,00`. Retorno: `R$ 1.295,00` com vencimento em 19/01/2027.

**Mia:** No cartão, consigo um desconto de `R$ 555,00`. O valor a pagar fica em `R$ 1.295,00` à vista até 19 de janeiro. O que acha?

**Mariana:** Agora não vou conseguir. Prefiro deixar para outro momento.

**Mia:** Entendo, Mariana. Podemos encerrar por aqui. Obrigada pelo seu tempo.

### Contraproposta para mudar o número de parcelas

**Mia:** Mariana, o saldo do cartão é de `R$ 1.850,00` e o do empréstimo pessoal é de `R$ 6.400,00`. Por qual deles quer começar?

**Mariana:** Pelo empréstimo. Como fica parcelado?

**Chamada interna**


calculator({ "debtId": 2002, "installments": 12 })


**Nota interna:** Simulação do empréstimo — dívida 2002, 12 parcelas, sem desconto. Retorno ilustrativo: total de `R$ 6.400,00`, parcela de aproximadamente `R$ 533,33` e primeiro vencimento em 19/01/2027.

**Mia:** Os `R$ 6.400,00` do empréstimo podem ser divididos em 12 parcelas de aproximadamente `R$ 533,33`, com a primeira em 19 de janeiro.

**Mariana:** E se eu fizer em 8 vezes? Prefiro terminar mais cedo.

**Chamada interna**


calculator({ "debtId": 2002, "installments": 8 })


**Nota interna:** Nova simulação da dívida 2002, com 8 parcelas e sem desconto. Retorno: total de `R$ 6.400,00`, parcela de `R$ 800,00` e primeiro vencimento em 19/01/2027.

**Mia:** Em 8 vezes, cada parcela fica em `R$ 800,00`. A primeira vence em 19 de janeiro e o total continua em `R$ 6.400,00`.

**Mariana:** Assim funciona para mim. Prefiro as 8 parcelas.

**Mia:** Certo, Mariana. Você escolheu a proposta do empréstimo em 8 parcelas de `R$ 800,00`, com a primeira em 19 de janeiro. Obrigada pelo retorno!
