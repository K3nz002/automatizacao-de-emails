# Politize Mailer — Automação de E-mails de Divulgação

Aplicação web local para divulgar a **Politize** (organização de educação política apartidária) a escolas e instituições de ensino por e-mail. A lista de contatos fica numa planilha do **Google Sheets**, o envio é feito pela **API do Resend** e o descadastro funciona 24 horas por dia por um **Google Apps Script**.

> Projeto acadêmico — Universidade do Distrito Federal (UnDF)
> Integrantes: Arthur Lira, Guilherme de Castro, Guilherme Kenzo e Pedro Fonseca · Professor: Márcio Andrey

---

## Sumário

1. [Visão geral](#visão-geral)
2. [Arquitetura](#arquitetura)
3. [Pré-requisitos](#pré-requisitos)
4. [Instalação](#instalação)
5. [Obtendo as APIs e credenciais](#obtendo-as-apis-e-credenciais)
   - [Resend (envio de e-mails)](#1-resend--envio-de-e-mails)
   - [Google Sheets (lista de destinatários)](#2-google-cloud--google-sheets-api)
   - [Google Apps Script (descadastro)](#3-google-apps-script--link-de-descadastro)
6. [Configuração do `.env`](#configuração-do-env)
7. [Estrutura da planilha](#estrutura-da-planilha)
8. [Como executar](#como-executar)
9. [Usando a interface](#usando-a-interface)
10. [Regras de envio](#regras-de-envio)
11. [Endpoints da API](#endpoints-da-api)
12. [Segurança](#segurança)
13. [Testes](#testes)
14. [Estrutura do projeto](#estrutura-do-projeto)
15. [Solução de problemas](#solução-de-problemas)

---

## Visão geral

| Funcionalidade | Descrição |
|---|---|
| Lista de destinatários | Lida da aba `Destinatários` do Google Sheets, com detecção flexível do nome das colunas |
| Histórico de envios | Cada envio real é registrado na aba `Enviados` (data, assunto e versão da mensagem) |
| Construtor de layout | Monta o e-mail com blocos (cabeçalho, banner, texto, cards, chamada para ação, rodapé) |
| Prévia | Mostra o e-mail como o destinatário vai receber, em largura de desktop (640 px) e celular (375 px) |
| Simulação (dry run) | Percorre toda a campanha sem enviar nada e sem gravar na planilha |
| Controle de reenvio | Bloqueia o reenvio da mesma mensagem e avisa quando o último e-mail tem menos de 30 dias |
| Descadastro | Link em todo e-mail; marca `Descadastrado` na planilha e bloqueia novos envios |
| Modo demonstração | Sem `credentials.json`, a aplicação abre com 12 contatos fictícios para testes |
| Logs | Registro em tela e no arquivo `envios.log` |

---

## Arquitetura

```
┌─────────────────────┐   HTTP (localhost:8000)   ┌───────────────────────────┐
│  index.html (SPA)   │ ────────────────────────▶ │  api.py (FastAPI/Uvicorn) │
│  interface no       │ ◀──────────────────────── │                           │
│  navegador          │          JSON / HTML      └──┬───────────┬────────────┘
└─────────────────────┘                              │           │
                                     sheets_client.py│           │email_sender.py
                                       (gspread)     ▼           ▼    (resend)
                                  ┌──────────────────────┐  ┌──────────────┐
                                  │ Google Sheets        │  │ Resend API   │──▶ caixa de entrada
                                  │ abas Destinatários / │  └──────────────┘    do destinatário
                                  │ Enviados             │                          │
                                  └──────────▲───────────┘                          │ clique em
                                             │ marca "Descadastrado"                │ "Descadastrar"
                                  ┌──────────┴───────────┐                          │
                                  │ Google Apps Script   │◀─────────────────────────┘
                                  │ (App da Web, 24/7)   │
                                  └──────────────────────┘
```

| Camada | Tecnologia | Arquivo |
|---|---|---|
| Interface | HTML, CSS e JavaScript puros (PWA) | `index.html` |
| Backend | Python 3.10+, FastAPI, Uvicorn, Pydantic | `api.py`, `app.py` |
| Planilha | gspread + Service Account do Google | `sheets_client.py` |
| E-mail | SDK Python do Resend, templates MJML/HTML | `email_sender.py`, `templates/` |
| Descadastro | Google Apps Script (App da Web) | `google_apps_script.js` |
| CLI alternativa | Script de envio em lote pelo terminal | `main.py` |

---

## Pré-requisitos

- **Python 3.10 ou superior** (o código usa tipos como `list[dict]` e `set[str]`)
- **pip**
- Conta no **Resend** (gratuita)
- Conta **Google** com acesso ao **Google Cloud Console**
- Opcional: **Node.js** com `npm install -g mjml`, apenas se for recompilar `templates/email_template.mjml`. Sem ele, a aplicação usa o HTML já compilado em `templates/email_template.html` ou o construtor de blocos.

---

## Instalação

```bash
git clone <url-do-repositorio>
cd automatizacao-de-emails

python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

pip install -r requirements.txt
cp .env.example .env        # Windows: copy .env.example .env
```

Depois preencha o `.env` com as chaves obtidas na próxima seção.

---

## Obtendo as APIs e credenciais

A aplicação usa três serviços externos. Só o Resend é obrigatório para enviar e-mails de verdade; sem o Google Sheets a aplicação roda em modo demonstração, e sem o Apps Script o link de descadastro vira um `mailto:` para `contato@politize.com.br`.

### 1. Resend — envio de e-mails

O Resend é o serviço que efetivamente entrega os e-mails. O plano gratuito permite cerca de 3.000 e-mails por mês e 100 por dia (confira os limites atuais em <https://resend.com/pricing>).

1. Crie uma conta em <https://resend.com/signup>.
2. **Gere a chave de API**
   1. No painel, abra **API Keys** (<https://resend.com/api-keys>).
   2. Clique em **Create API Key**.
   3. Dê um nome (ex.: `politize-mailer`), escolha a permissão **Sending access** e, se quiser, restrinja ao seu domínio.
   4. Copie a chave (começa com `re_`). **Ela só aparece uma vez.**
   5. Cole no `.env`:
      ```env
      RESEND_API_KEY=re_sua_chave_aqui
      ```
3. **Verifique um domínio remetente** (necessário para enviar a qualquer destinatário)
   1. Abra **Domains** (<https://resend.com/domains>) → **Add Domain**.
   2. Informe o domínio (ex.: `politize.com.br` ou um subdomínio como `mail.politize.com.br`).
   3. O Resend mostra registros DNS (**MX**, **TXT/SPF** e **DKIM**). Cadastre-os no provedor de DNS do domínio (Registro.br, Cloudflare, GoDaddy etc.).
   4. Aguarde o status mudar para **Verified** (minutos a algumas horas).
   5. Use um endereço desse domínio como remetente:
      ```env
      FROM_EMAIL=Politize <contato@politize.com.br>
      ```

> **Teste sem domínio:** o remetente `onboarding@resend.dev` funciona sem verificação, mas o Resend **só entrega para o e-mail dono da conta**. Serve para testar; para divulgar a escolas é preciso um domínio verificado.

> O remetente exibido nos e-mails também pode ser alterado pela aba **Mensagem & Display** da interface (fica salvo em `templates/custom_message.json`). Ele precisa pertencer ao domínio verificado.

### 2. Google Cloud — Google Sheets API

A aplicação acessa a planilha com uma **Service Account** (uma "conta de robô" do Google), autenticada por um arquivo JSON.

1. **Crie um projeto**
   1. Acesse <https://console.cloud.google.com/>.
   2. No seletor de projetos (topo da página) → **Novo projeto** → nome `politize-mailer` → **Criar**.
2. **Ative as APIs**
   1. Menu **APIs e serviços → Biblioteca**.
   2. Pesquise **Google Sheets API** → **Ativar**.
   3. Pesquise **Google Drive API** → **Ativar** (a aplicação pede o escopo `drive.readonly` para abrir a planilha).
3. **Crie a Service Account**
   1. Menu **IAM e administrador → Contas de serviço** → **Criar conta de serviço**.
   2. Nome: `politize-sheets`. Clique em **Criar e continuar**.
   3. A etapa de papéis (roles) pode ser pulada → **Concluir**.
4. **Gere a chave JSON**
   1. Clique na conta de serviço criada → aba **Chaves**.
   2. **Adicionar chave → Criar nova chave → JSON → Criar**.
   3. Um arquivo `.json` é baixado. Renomeie para `credentials.json` e coloque na pasta raiz do projeto (ao lado de `api.py`).
   4. O `.gitignore` já ignora `credentials.json`. **Nunca suba esse arquivo para o GitHub.**
5. **Compartilhe a planilha com a Service Account**
   1. Abra o `credentials.json` e copie o valor de `client_email` (algo como `politize-sheets@politize-mailer.iam.gserviceaccount.com`).
   2. Na planilha do Google Sheets, clique em **Compartilhar**, cole esse e-mail e dê permissão de **Editor**.
6. **Pegue o ID da planilha**
   - Na URL `https://docs.google.com/spreadsheets/d/`**`1AbC...xyZ`**`/edit`, o trecho em destaque é o ID.
   - No `.env` pode ser colado o ID ou a URL inteira; a aplicação extrai o ID sozinha.
   ```env
   SPREADSHEET_ID=1AbC...xyZ
   GOOGLE_CREDENTIALS_PATH=credentials.json
   ```

### 3. Google Apps Script — link de descadastro

O link "Descadastrar" dos e-mails precisa funcionar mesmo com a aplicação desligada. Para isso, o arquivo `google_apps_script.js` é publicado como App da Web dentro da própria planilha.

1. Abra a planilha (com as abas `Destinatários` e `Enviados`).
2. Menu **Extensões → Apps Script**.
3. Apague o conteúdo do editor e cole todo o conteúdo de `google_apps_script.js`. Salve.
4. **Implantar → Nova implantação**.
5. Na engrenagem ao lado de "Selecione o tipo", escolha **App da Web** e configure:
   - Descrição: `Descadastro Politize`
   - Executar como: **Eu** (sua conta)
   - Quem tem acesso: **Qualquer pessoa**
6. Clique em **Implantar** e autorize o acesso à planilha quando o Google pedir.
7. Copie a URL gerada (termina em `/exec`) e cole no `.env`:
   ```env
   UNSUBSCRIBE_URL=https://script.google.com/macros/s/SEU_ID/exec
   ```

Quando o destinatário clica no link, o script procura o e-mail na aba `Destinatários`, grava `Descadastrado` na coluna `Status` e mostra uma página de confirmação com a opção de reativar a inscrição.

> Ao editar o script depois, use **Implantar → Gerenciar implantações → Editar → Nova versão** para manter a mesma URL.

**Ordem de prioridade do link de descadastro** (`email_sender.build_unsubscribe_url`):

1. `UNSUBSCRIBE_URL` (ou `GOOGLE_APPS_SCRIPT_URL`) configurado → usa o Apps Script.
2. `APP_BASE_URL` público (sem `localhost`) → usa a rota `/api/unsubscribe` da própria aplicação, com token HMAC.
3. Nenhum dos dois → `mailto:contato@politize.com.br` com assunto e corpo pré-preenchidos.

---

## Configuração do `.env`

| Variável | Obrigatória | Padrão | Descrição |
|---|---|---|---|
| `RESEND_API_KEY` | Para envio real | — | Chave da API do Resend (`re_...`) |
| `FROM_EMAIL` | Não | `Politize <noreply@politize.com.br>` | Remetente; deve ser de domínio verificado no Resend |
| `SPREADSHEET_ID` | Para usar a planilha | — | ID ou URL da planilha |
| `GOOGLE_CREDENTIALS_PATH` | Não | `credentials.json` | Caminho do JSON da Service Account, relativo à pasta do projeto |
| `UNSUBSCRIBE_URL` | Recomendado | vazio | URL do App da Web do Apps Script |
| `EMAIL_SUBJECT` | Não | `Conheça o Politize — Educação Política para sua Escola` | Assunto padrão |
| `SEND_INTERVAL_SECONDS` | Não | `1` | Pausa entre envios no modo CLI |
| `DRY_RUN` | Não | `False` | `True` inicia em modo simulação |
| `UNSUBSCRIBE_SECRET` | Não | usa `RESEND_API_KEY` | Segredo para assinar os tokens HMAC de descadastro |
| `APP_BASE_URL` | Não | `http://localhost:8000` | URL pública da aplicação, se hospedada |
| `ALLOWED_ORIGINS` | Não | `http://localhost:8000,http://127.0.0.1:8000` | Origens liberadas no CORS (separadas por vírgula) |
| `APP_HOST` / `APP_PORT` | Não | `127.0.0.1` / `8000` | Endereço do servidor iniciado por `app.py` |

Exemplo completo:

```env
RESEND_API_KEY=re_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
FROM_EMAIL=Politize <contato@politize.com.br>

SPREADSHEET_ID=1AbCdEfGhIjKlMnOpQrStUvWxYz
GOOGLE_CREDENTIALS_PATH=credentials.json

UNSUBSCRIBE_URL=https://script.google.com/macros/s/SEU_ID/exec

EMAIL_SUBJECT=Conheça o Politize — Educação Política para sua Escola
SEND_INTERVAL_SECONDS=1
DRY_RUN=False
```

---

## Estrutura da planilha

A planilha precisa ter **duas abas com estes nomes exatos**. Se uma delas faltar, a interface avisa e não envia nada. Se a aba existir vazia, a aplicação cria os cabeçalhos.

**Aba `Destinatários`** — só a lista de contatos

| Nome | Email | Nome da Empresa | Email da Empresa | Status |
|---|---|---|---|---|
| Ana Barbosa | ana@escola.example.br | Escola Darcy Ribeiro | contato@escola.example.br | |
| Bruno Ribeiro | bruno@colegio.example.br | Colégio Lourenço Filho | | Descadastrado |

- `Status` fica vazio ou `Descadastrado`. Nenhum outro valor é gravado nessa aba.
- Os cabeçalhos são reconhecidos de forma flexível (ignora acentos, maiúsculas e espaços). Ex.: `E-mail`, `email` e `Email` funcionam; `Escola` e `Instituição` valem como `Nome da Empresa`.
- Linhas sem e-mail são ignoradas.

**Aba `Enviados`** — histórico (preenchida pela aplicação)

| Nome | Email | Nome da Empresa | Email da Empresa | Assunto | Data de Envio | Hash Mensagem | Status |
|---|---|---|---|---|---|---|---|

- Uma linha por envio real. Simulações não são gravadas.
- `Hash Mensagem` identifica a versão do conteúdo enviado (SHA-256 do HTML, 16 caracteres).
- Se uma planilha antiga tiver a coluna `Data de Envio` na aba `Destinatários`, a aplicação copia as datas para `Enviados` e remove a coluna automaticamente.

---

## Como executar

**Interface gráfica (recomendado)**

```bash
python app.py
```

O navegador abre em <http://127.0.0.1:8000>. A documentação Swagger da API fica em <http://127.0.0.1:8000/docs>. Para encerrar, `Ctrl + C`.

No Windows também é possível dar dois cliques em `iniciar_app.bat`.

**Linha de comando (envio em lote)**

```bash
python main.py                 # envia para todos os pendentes
DRY_RUN=True python main.py    # simulação (macOS/Linux)
$env:DRY_RUN="True"; python main.py   # simulação (PowerShell)
```

**Servidor direto com Uvicorn**

```bash
uvicorn api:app --host 127.0.0.1 --port 8000 --reload
```

---

## Usando a interface

| Aba | Para que serve |
|---|---|
| **Destinatários** | Lista com busca, status (Pendente, Enviado, Descadastrado), mapa visual dos envios, barra de progresso e botões de iniciar/parar o disparo |
| **Adicionar E-mail** | Inclui um novo contato direto na aba `Destinatários` |
| **Construtor de Layout** | Monta o e-mail arrastando blocos: cabeçalho, banner, texto, cards de benefícios, chamada para ação e rodapé |
| **Mensagem & Display** | Edita remetente, assunto e textos principais; restaura o padrão de fábrica |
| **Prévia Oficial** | Renderiza o HTML final para um destinatário, em visão desktop ou celular |

Fluxo típico de uma campanha:

1. Conferir o **Diagnóstico do Sistema** (Resend, planilha e template configurados).
2. Ajustar o conteúdo no **Construtor de Layout** ou em **Mensagem & Display**.
3. Validar na **Prévia Oficial**.
4. Rodar em **modo simulação** e conferir o registro de execução.
5. Desligar a simulação e disparar.

---

## Regras de envio

Aplicadas pelo endpoint `POST /api/send` antes de cada disparo real:

1. **Anti-adulteração:** o e-mail enviado na requisição tem que ser o mesmo da linha informada na planilha.
2. **Descadastro:** contatos com `Status = Descadastrado` são recusados.
3. **Mesma mensagem:** quem já recebeu a versão atual do conteúdo (mesmo hash) não recebe de novo. Para reenviar, altere a mensagem.
4. **Intervalo de 30 dias:** se o último e-mail foi há menos de 30 dias, a interface pede confirmação ("Não passou o tempo recomendado de 1 mês…"). Confirmando, a requisição vai com `force: true`.
5. Após o envio, a linha é gravada na aba `Enviados`. A aba `Destinatários` não é alterada.

Todos os e-mails saem com os cabeçalhos `List-Unsubscribe` e `List-Unsubscribe-Post` (RFC 8058), que ativam o botão nativo de cancelar inscrição no Gmail e no Outlook.

---

## Endpoints da API

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/` | Interface gráfica |
| `GET` | `/api/health` | Diagnóstico dos serviços (Resend, Sheets, template) |
| `GET` | `/api/recipients` | Lista destinatários com status calculado a partir do histórico |
| `POST` | `/api/recipients` | Adiciona um destinatário |
| `POST` | `/api/send` | Envia ou simula o envio para um destinatário |
| `GET` | `/api/unsubscribe` | Página de descadastro (`?email=...&token=...`) |
| `POST` | `/api/unsubscribe` | Descadastra um e-mail |
| `POST` | `/api/resubscribe` | Reativa um e-mail descadastrado |
| `GET` | `/api/template` | Lê a configuração da mensagem |
| `POST` | `/api/template` | Salva a configuração da mensagem |
| `POST` | `/api/template/reset` | Restaura a mensagem padrão |
| `GET` | `/api/preview` | HTML final do e-mail para um destinatário |
| `GET` | `/api/logs` | Últimos eventos de `envios.log` (`?limit=1..200`) |
| `GET` | `/docs` | Swagger / OpenAPI |

Exemplo de envio:

```bash
curl -X POST http://127.0.0.1:8000/api/send \
  -H "Content-Type: application/json" \
  -d '{"row": 2, "email": "ana@escola.example.br", "subject": "Conheça o Politize", "dry_run": true}'
```

Resposta:

```json
{ "id": "sim_2_1764600000", "data_envio": "2026-12-01 10:00:00", "row": 2, "email": "ana@escola.example.br", "simulated": true }
```

Códigos de erro mais comuns: `400` (e-mail não bate com a linha, contato descadastrado, chave do Resend ausente), `404` (linha não encontrada), `409` (abas faltando, mensagem já enviada ou aviso de 30 dias), `502` (falha no Resend), `503` (falha ao ler a planilha).

---

## Segurança

- **Validação com Pydantic:** `EmailStr`, limites de tamanho e linha mínima `2`.
- **CRLF injection:** o assunto não aceita quebras de linha.
- **XSS:** dados exibidos na interface e nas páginas de descadastro são escapados.
- **Tokens HMAC-SHA256** nos links de descadastro da própria API, comparados em tempo constante.
- **Cabeçalhos HTTP:** `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `X-XSS-Protection`, `Referrer-Policy`.
- **CORS restrito** às origens de `ALLOWED_ORIGINS`, apenas `GET`, `POST` e `OPTIONS`.
- **Erros genéricos:** exceções não tratadas retornam `500` sem stack trace.
- **Segredos fora do Git:** `.env`, `credentials.json` e `envios.log` estão no `.gitignore`.

---

## Testes

```bash
pytest test_security.py -v
```

A suíte (32 testes) cobre CRLF injection, validação de tipos, anti-adulteração, XSS na prévia, isolamento do modo simulação, cabeçalhos HTTP, CORS, ocultação de erros internos, cadastro de destinatários (incluindo duplicados), edição e reset do template, construtor de blocos, descadastro/reativação e tokens HMAC.

`test.py` envia um único e-mail real de validação. **Troque o destinatário fixo no arquivo (`to_email`) pelo seu e-mail antes de rodar.**

---

## Estrutura do projeto

```
automatizacao-de-emails/
├── app.py                   # Inicia o servidor e abre o navegador
├── api.py                   # Backend FastAPI: rotas, regras de envio, segurança
├── index.html               # Interface (SPA/PWA)
├── email_sender.py          # Compilação MJML, renderização e envio via Resend
├── sheets_client.py         # Leitura e escrita no Google Sheets
├── google_apps_script.js    # App da Web de descadastro (roda no Google)
├── main.py                  # Envio em lote pela linha de comando
├── test_security.py         # Testes automatizados (pytest)
├── test.py                  # Envio de teste único
├── iniciar_app.bat          # Atalho para Windows
├── templates/
│   ├── email_template.mjml  # Template fonte em MJML
│   ├── email_template.html  # Template compilado (cache)
│   └── custom_message.json  # Mensagem e layout salvos pela interface
├── requirements.txt
├── .env.example
└── .gitignore
```

---

## Solução de problemas

| Sintoma | Causa provável | Solução |
|---|---|---|
| Interface mostra "Modo demonstração" | `credentials.json` ausente ou planilha inacessível | Confira o caminho do arquivo e se a planilha foi compartilhada com o `client_email` |
| `403 PERMISSION_DENIED` do Google | Planilha não compartilhada ou API desativada | Compartilhe como Editor e ative Google Sheets API e Google Drive API |
| Aviso de abas faltando | Abas com nome diferente | Renomeie para `Destinatários` (com acento) e `Enviados` |
| `Chave RESEND_API_KEY não configurada` | `.env` vazio ou com o valor de exemplo | Cole a chave real e reinicie a aplicação |
| Resend: `You can only send testing emails to your own email address` | Remetente `onboarding@resend.dev` ou domínio não verificado | Verifique um domínio e use-o em `FROM_EMAIL` |
| Resend: `429 Too Many Requests` | Limite de taxa ou cota diária | Aumente o intervalo entre envios ou aguarde a renovação da cota |
| Link "Descadastrar" abre o cliente de e-mail | `UNSUBSCRIBE_URL` não configurado | Publique o Apps Script e preencha a variável |
| Erro ao compilar MJML | Node.js/`mjml` ausente | Opcional: a aplicação usa o HTML em cache. Para recompilar: `npm install -g mjml` |
