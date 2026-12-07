# Estante

A tua estante de livros cozy: importa a biblioteca do Goodreads, vê o que já leste e o que queres ler, segue as estantes dos teus amigos pelo @nome e partilha uma imagem da tua estante.

Site: https://hfontes22.github.io/estante/

## Ligar as contas (Firebase, gratuito) — 10 minutos, uma vez

1. Vai a https://console.firebase.google.com e carrega em **Criar projeto** (nome: `estante`). Podes desligar o Google Analytics.
2. **Authentication** → *Começar* → separador **Sign-in method**:
   - liga **Google** (escolhe o teu email de suporte) e guarda;
   - liga **Email/palavra-passe** e guarda.
3. **Authentication → Settings → Authorized domains** → *Add domain* → `hfontes22.github.io`.
4. **Firestore Database** → *Criar base de dados* → modo **produção** → localização `eur3 (europe-west)`.
5. Firestore → separador **Regras** → apaga o que lá está, cola o conteúdo de [`firestore.rules`](firestore.rules) e carrega em **Publicar**.
6. **Definições do projeto** (roda dentada) → *As tuas apps* → ícone **</>** (Web) → nome `estante` → *Registar app*. Copia o bloco `firebaseConfig`.
7. Cola esses valores em [`firebase-config.js`](firebase-config.js) (ou manda-os ao Claude para ele colar).

A configuração web do Firebase não é secreta: quem protege os dados são as regras do passo 5.

## Como funciona

- **Sem conta:** a estante fica guardada só no browser.
- **Com conta (Google ou email):** a estante fica guardada online; escolhes um **@nome** único.
- **Amigos:** "+ Adicionar amigo" → escreve o @nome do amigo. O teu link é `https://hfontes22.github.io/estante/#@o-teu-nome`.
- **Capas:** vêm da Open Library e do Google Books, pelo ISBN do teu CSV.
- **Partilhar:** no telemóvel abre o menu do sistema com a imagem já anexada (WhatsApp, Instagram, email…).
- **Arrumar:** arrasta os livros para mudar a ordem; arrasta de "Quero ler" para "Já li" para marcar como lido.
