# Deploy no Render

## 📋 Pré-requisitos

1. Conta no [Render.com](https://render.com)
2. Repositório GitHub com o código
3. Credenciais do Supabase prontas

## 🚀 Passos para Deploy

### 1. Push para GitHub
```bash
git push -u origin master
```

### 2. Conectar no Render
1. Vai a [render.com](https://render.com) e faz login
2. Clica em **"New +"** → **"Web Service"**
3. Seleciona **"Build and deploy from a Git repository"**
4. Conecta a tua conta GitHub
5. Seleciona o repositório `redes-login`

### 3. Configurar o Deploy
A configuração já vem do `render.yaml`:
- **Name**: `redes-login` (ou teu nome)
- **Runtime**: Node
- **Build Command**: `npm install`
- **Start Command**: `npm start`
- **Plan**: Free (ou pago conforme queiras)

### 4. Adicionar Variáveis de Ambiente
1. Em **Environment**, adiciona:
   - `SUPABASE_URL`: cola a tua URL do Supabase
   - `SUPABASE_ANON_KEY`: cola a tua chave anónima

2. Clica **"Create Web Service"**

## ✅ Pronto!

Render vai:
1. ✅ Fazer clone do repositório
2. ✅ Instalar dependências (`npm install`)
3. ✅ Iniciar o servidor
4. ✅ Dar-te uma URL pública (ex: `https://redes-login.onrender.com`)

## 📝 Verificação
- Abre `https://seu-url.onrender.com` no browser
- Testa o login
- Verifica no Supabase se os dados estão a ser guardados

## ⚠️ Notas
- O Render pode levar 2-3 minutos para fazer o deploy inicial
- Se houver erro, check em **"Logs"** no dashboard do Render
- Free tier fica adormecido após 15 minutos de inatividade (acorda quando alguém acede)
