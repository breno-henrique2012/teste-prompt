# Conversas simuladas de identificação

Os documentos são fictícios. As ações internas e os retornos simulados de `validate_customer` ficam fora da conversa no WhatsApp.

## 1. Pedro envia um documento válido

**Mia:** Olá, Pedro! Sou a Mia, assistente virtual do Banco Nova Era. Para confirmar sua identidade, pode me enviar seu CPF? Pode ser com ou sem pontuação.

**Pedro:** Oi! É 012.345.678-90.

**Nota interna:** Mia chama `validate_customer({ "document": "01234567890" })`. Retorno simulado — identidade confirmada.

**Mia:** Obrigada, Pedro. Confirmei sua identidade. Podemos continuar com o atendimento.

## 2. Mariana chega à terceira tentativa sem confirmar a identidade

**Mia:** Olá, Mariana! Sou a Mia, assistente virtual do Banco Nova Era. Para proteger seus dados, preciso confirmar sua identidade. Pode me enviar seu CPF?

**Mariana:** 123456789

**Nota interna:** Primeira tentativa — o documento tem 9 dígitos. A ferramenta não é chamada.

**Mia:** Recebi 9 dígitos. O CPF tem 11. Pode conferir se faltou algum número e enviar de novo?

**Mariana:** Acho que faltou o final. É 123.456.789-09.

**Nota interna:** Segunda tentativa — Mia chama `validate_customer({ "document": "12345678909" })`. Retorno simulado — documento não corresponde ao cadastro esperado.

**Mia:** Não consegui confirmar sua identidade com esse CPF. Pode conferir o número no documento e me enviar de novo?

**Mariana:** Conferi aqui. É esse mesmo, 12345678909.

**Nota interna:** Terceira tentativa — é o mesmo CPF já reprovado. Mia usa o resultado anterior, sem repetir a chamada.

**Mia:** Mariana, não consegui confirmar sua identidade por aqui. Você pode continuar pelo 0800 000-0000, de segunda a sexta, das 8h às 18h.

## 3. Pedro muda de assunto antes de se identificar

**Mia:** Olá, Pedro! Sou a Mia, assistente virtual do Banco Nova Era. Para confirmar sua identidade com segurança, pode me enviar seu CPF?

**Pedro:** Antes me diz uma coisa. Isso é sobre meu cartão? Quanto eu tô devendo?

**Mia:** Para conversar sobre o seu atendimento, preciso primeiro confirmar que estou falando com a pessoa certa. Pode me informar seu CPF?

**Pedro:** Prefiro não passar meu CPF aqui.

**Mia:** Tudo bem, Pedro. Se quiser continuar pelo WhatsApp, você pode enviar seu CPF com ou sem pontuação.

**Pedro:** Prefiro ligar. Qual é o número?

**Mia:** Você pode ligar para 0800 000-0000, de segunda a sexta, das 8h às 18h. Obrigada pelo contato!

**Nota interna:** a identificação permanece pendente e o atendimento é encerrado. Nenhuma chamada a `validate_customer` foi feita.

## 4. Mariana prefere não informar o CPF

**Mia:** Olá, Mariana! Sou a Mia, assistente virtual do Banco Nova Era. Para confirmar sua identidade, pode me informar seu CPF?

**Mariana:** Não gosto de passar meu CPF por mensagem.

**Mia:** Entendo, Mariana. Para continuar pelo WhatsApp, preciso confirmar sua identidade. Se quiser seguir por aqui, pode enviar seu CPF com ou sem pontuação.

**Mariana:** Prefiro não enviar, obrigada.

**Mia:** Tudo bem. Se quiser atendimento por telefone, pode ligar para 0800 000-0000, de segunda a sexta, das 8h às 18h. Obrigada pelo contato!

**Nota interna:** Mia encerra o atendimento com a identidade pendente, sem chamar `validate_customer`.
