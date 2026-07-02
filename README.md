# Core · Gerador de JSON para o n8n (protótipo)

App web simples e gratuito: você joga os **prints/fotos e textos** de compras e vendas, uma **IA de visão (Groq)** lê tudo e devolve o **JSON de cada operação** pronto pra colar no nó **Webhook (pin data)** do n8n. Nada de preencher formulário.

Cobre os fluxos: `compra-aparelhos`, `compra-acessorios` e `venda-pdf` (com regra automática de taxa por data, e-mail e taxa de entrega na observação).

---

## 1. Pegar a chave da Groq (grátis)

1. Entre em https://console.groq.com e crie a conta (grátis).
2. Vá em **API Keys** → https://console.groq.com/keys → **Create API Key**.
3. Copie a chave (`gsk_...`). Você vai colar no app, em **⚙️ Configuração** (fica salva só no seu navegador).

## 2. Subir no Vercel (grátis)

**Jeito mais fácil (sem instalar nada):**

1. Crie conta em https://vercel.com (pode entrar com GitHub/Google).
2. Suba esta pasta `App Core - Vercel` para um repositório no GitHub.
3. No Vercel: **Add New → Project → Import** o repositório → **Deploy**. Pronto, ele te dá uma URL tipo `https://core-json.vercel.app`.

**Alternativa por linha de comando:**

```bash
npm i -g vercel
cd "App Core - Vercel"
vercel        # siga as perguntas; depois use  vercel --prod
```

> Não precisa configurar nada no servidor. A chave da Groq não fica no Vercel — ela viaja do seu navegador só na hora de gerar.

## 3. Usar

1. Abra a URL do app.
2. Em **⚙️ Configuração**, cole a Groq API Key (uma vez só).
3. Arraste/cole os prints (até 5 por vez) e/ou digite o texto.
4. Clique em **Gerar JSONs**.
5. Cada operação vem num bloco com o **webhook indicado** e um botão **Copiar**. Cole no nó Webhook do n8n (pin data) e execute.

---

## Notas

- **Modelo de visão:** o padrão é `qwen/qwen3.6-27b` (multimodal atual da Groq). Se um dia sair de linha, troque o nome no campo **Modelo** — veja os disponíveis em https://console.groq.com/docs/models. O antigo `meta-llama/llama-4-scout-17b-16e-instruct` também lê imagem, mas está marcado como *preview/deprecated*.
- **Limites Groq:** máx. 5 imagens por requisição e ~4 MB por requisição. O app já **reduz** as imagens no navegador (1600px, JPEG) pra caber.
- **Confira sempre antes de executar**, principalmente **código de estoque com sufixo** (ex. `AP001-003`), **datas antigas** (definem a tabela de taxa) e **valores**. A IA pergunta quando falta algo, mas a conferência final é sua.
- **Privacidade:** as imagens vão para a API da Groq só para leitura; nada é gravado neste app.

## Arquivos

- `index.html` — a interface (tudo num arquivo).
- `api/generate.js` — função serverless que contém o prompt e chama a Groq.
- `package.json` — metadados (sem dependências).
