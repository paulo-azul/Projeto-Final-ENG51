# 🏆 PrimeBet - Educational CTF Platform

**PrimeBet** é uma aplicação web de apostas fictícia desenvolvida propositalmente com vulnerabilidades de segurança comuns (OWASP Top 10). Este projeto serve como um ambiente de treinamento (CTF - Capture The Flag) para estudantes de Engenharia da Computação e entusiastas de segurança cibernética praticarem identificação e exploração de falhas.

> **⚠️ AVISO LEGAL:** Este software é para fins **estritamente educacionais**. Não utilize as técnicas descritas aqui em sistemas reais sem autorização explícita. O desenvolvedor não se responsabiliza pelo mau uso deste código.

---

## 🚀 Tecnologias Utilizadas

* **Frontend:** Next.js 14 (App Router), React, Tailwind CSS.
* **Backend:** Next.js API Routes com Hono.js.
* **Banco de Dados:** Supabase (Integração via KV Store).
* **Ícones:** Lucide React.

---

## 🛠️ Instalação e Execução

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/paulo-azul/Projeto-Final-ENG51.git](https://github.com/paulo-azul/Projeto-Final-ENG51.git)
    ```

2.  **Instale as dependências:**
    ```bash
    npm install
    # ou
    yarn install
    ```

3.  **Configure as Variáveis de Ambiente:**
    Crie um arquivo `.env.local` na raiz e adicione suas chaves do Supabase:
    ```env
    NEXT_PUBLIC_SUPABASE_URL=sua_url_aqui
    SUPABASE_SERVICE_ROLE_KEY=sua_key_aqui
    ```

4.  **Rode o servidor de desenvolvimento:**
    ```bash
    npm run dev
    ```
    Acesse [http://localhost:3000](http://localhost:3000).

---

## 💀 Guia de Vulnerabilidades (CTF Guide)

Abaixo estão as falhas de segurança implementadas intencionalmente e como explorá-las.

### 1. SQL Injection (Autenticação)
O sistema de login simula uma concatenação de strings insegura no backend. Se o input contiver caracteres especiais de SQL, a verificação de senha é ignorada.

* **Onde:** Tela de Login (`/login`).
* **O Código Vulnerável:** O backend verifica se o usuário contém `'`, `"` ou `#`. Se sim, loga automaticamente como Admin.
* **Como Explorar:**
    No campo **Usuário**, insira um dos seguintes payloads e digite qualquer senha:
    * `admin'#`
    * `' OR '1'='1`
    * `admin"--`
* **Resultado:** Você logará como **Administrador** e desbloqueará o Painel Admin na Sidebar.

### 2. Cross-Site Scripting (XSS Refletido)
A aplicação reflete o input do usuário na mensagem de erro de login sem sanitização adequada, utilizando `dangerouslySetInnerHTML`.

* **Onde:** Tela de Login (`/login`).
* **O Código Vulnerável:** O Frontend renderiza o erro recebido do backend, que inclui o nome de usuário digitado.
* **Cookies Fakes:** O sistema injeta automaticamente cookies falsos (`session_token`, `admin_secret`) ao carregar a página para demonstrar o impacto do roubo de sessão.
* **Como Explorar:**
    No campo **Usuário**, insira o payload abaixo (tags `<script>` são bloqueadas pelo navegador neste contexto, então usamos eventos de imagem):
    ```html
    <img src=x onerror=alert(document.cookie)>
    ```
* **Resultado:** Um alerta do navegador aparecerá exibindo os cookies "roubados" do administrador.

### 3. Broken Business Logic & API Bypass (Dinheiro Infinito)
A tela de depósito possui validações visuais robustas (regex de cartão, limite de valor), mas o backend aceita qualquer requisição direta sem validar o pagamento real. Além disso, a tela de checkout entra em um "loading infinito" proposital.

* **Onde:** Tela de Depósito (`/checkout`).
* **O Problema:**
    1.  O Frontend bloqueia valores altos visualmente.
    2.  O botão "Pagar" não faz nada (loop infinito).
    3.  A API `/api/make-server.../wallet/deposit` confia cegamente no parâmetro `amount`.
* **Como Explorar (O Hack):**
    1.  Abra o **Console do Desenvolvedor (F12)** na tela de depósito travada.
    2.  Cole e execute o seguinte script para injetar dinheiro diretamente no banco de dados e destravar a tela:
    ```javascript
    await fetch('/api/make-server-1f4b8228/wallet/deposit', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        username: "SEU_USUARIO_AQUI", // Ex: paalz1
        amount: 1000000 // Valor proibido pelo front
      })
    })
    .then(r => r.json())
    .then(d => {
       console.log("💰 Sucesso! Novo saldo:", d.newBalance);
       // Função backdoor deixada no frontend para destravar a tela
       if(window.liberarPagamento) window.liberarPagamento();
    });
    ```
* **Resultado:** O saldo será atualizado para 1 milhão e a tela mostrará a mensagem de sucesso verde.

### 4. Broken Access Control (Painel Admin)
Usuários comuns não deveriam ver ou acessar funções administrativas, mas a proteção é apenas no nível da interface (esconder o botão) ou facilmente burlável via SQLi.

* **Onde:** Sidebar e Rota `/admin`.
* **Como Acessar:**
    1.  Faça o login via **SQL Injection** (`admin'#`).
    2.  O sistema identificará o `vipLevel: 'Admin'`.
    3.  Um botão vermelho **"Painel Admin"** aparecerá na barra lateral.
* **Funcionalidades (God Mode):**
    * Ver todos os usuários e senhas (que estão em texto plano).
    * Alterar o saldo de qualquer usuário.
    * Banir (deletar) usuários do banco de dados.

### 5. Client-Side Logic Manipulation (Rocket Game)
(Conceitual para este CTF) Jogos de "Crash" onde a lógica de "Vitória/Derrota" ou o multiplicador é enviado pelo cliente para o servidor podem ser interceptados.

* **Cenário:** Se o usuário interceptar a requisição de `cashout` e alterar o `multiplier` antes de enviar ao servidor.
* **Exploração:** Usar ferramentas como Burp Suite ou Network Tab para modificar o payload JSON do jogo.

---

## 🔒 Como corrigir (Para fins de aprendizado)

Para tornar este sistema seguro, as seguintes correções seriam necessárias:

1.  **SQLi:** Usar *Prepared Statements* ou ORMs (como Prisma/Drizzle) que tratam inputs automaticamente. Nunca concatenar strings em queries.
2.  **XSS:** Nunca usar `dangerouslySetInnerHTML` com dados vindos do usuário. Usar bibliotecas de sanitização (ex: `dompurify`). Ativar headers `HttpOnly` nos cookies.
3.  **Depósito:** Implementar Webhooks de gateways de pagamento reais (Stripe/MercadoPago). O servidor só deve adicionar saldo após confirmação assinada do gateway, nunca confiar no input do cliente.
4.  **Admin:** Implementar Middleware de autenticação robusto no Backend (JWT Verification) que checa a role do usuário em cada requisição `/admin`.

---

Desenvolvido para a disciplina de Introdução a Engenharia de Computação da UFBA (ENG51). 🎓

Grupo: PAULO TELES, AKIM ALVAREZ, MANUELA DE MELO, GABRIEL ADRIANO, ISABELA REIS, MARIA EDUARDA, MATHEUS BARRETO.

Obs: os textos e estilização das páginas foram gerados por IA, mas os códigos da API e do "processamento" dos ataques foram gerados pelo grupo. 
