# Ordens de Serviço — Manutenção (Investsolo)

App web para a equipe abrir ordens de serviço de manutenção, com:

- fotos da ferramenta (câmera ou galeria);
- itens para comprar ou consertar, com quantidade e valor;
- valor máximo de gasto por OS, com aviso quando passa do limite;
- lista geral de itens pendentes, que pode ser copiada para o WhatsApp;
- acesso só para os e-mails liberados na aba "Equipe" (login com Google).

Os dados ficam no Firebase (Firestore, plano gratuito). As fotos são reduzidas
no celular antes de serem enviadas e ficam guardadas no próprio Firestore,
então não é preciso o plano pago do Firebase.

## Arquivos

- `index.html` — o app.
- `config.js` — identificação do projeto Firebase (não é senha).
- `firestore.rules` — regras de segurança para colar no Console do Firebase.

## Como configurar o Firebase (uma vez)

1. Em https://console.firebase.google.com, crie um projeto.
2. **Authentication** → Começar → método **Google** → ativar.
3. **Authentication** → Configurações → **Domínios autorizados** → adicionar
   o domínio do GitHub Pages (ex.: `seu-usuario.github.io`).
4. **Firestore Database** → Criar banco de dados → modo de produção.
5. **Firestore** → **Regras** → colar o conteúdo de `firestore.rules` → Publicar.
6. **Firestore** → **Dados** → criar a coleção `equipe` e um documento cujo
   **ID é o seu e-mail Google em minúsculas** (pode deixar um campo qualquer).
   Depois disso, as outras pessoas são liberadas pela aba "Equipe" do app.
7. **Configurações do projeto** → Seus apps → app **Web** (`</>`) → copiar os
   valores de `firebaseConfig` para o arquivo `config.js`.
