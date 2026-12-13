# Segurança no atendimento da Mia

## Antes de confirmar a identidade

Eu deixaria os dados das dívidas fora do prompt de identificação. Se Pedro perguntar “Isso é sobre o meu cartão?”, a Mia pode responder “Para falar sobre o atendimento, preciso confirmar sua identidade. Pode me enviar seu CPF?”. Só depois que a `validate_customer` confirmar o documento de Pedro o sistema libera o prompt de negociação.

## Durante a negociação

A Mia pode ouvir a contraproposta, mas quem define o limite é o banco. No cartão de Pedro, por exemplo, ela começa com `R$ 960,00` de desconto, o que deixa `R$ 2.240,00` a pagar. Se ele pedir para pagar `R$ 1.000,00`, o sistema bloqueia esse valor. A Mia pode oferecer `R$ 1.280,00` à vista depois de confirmar essa condição na `calculator`.

A mesma regra vale para o empréstimo de Mariana. Ela pode pedir 8 parcelas porque o limite é 12. Antes de enviar a resposta, o sistema confere se a oferta ou o resumo do aceite corresponde à simulação aprovada para aquela dívida.
