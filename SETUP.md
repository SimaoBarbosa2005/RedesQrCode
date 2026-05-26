# 🔧 Configuração do Sistema

## 1. Criar Conta no Supabase

1. Vai a [supabase.com](https://supabase.com)
2. Faz Sign Up
3. Cria um novo projeto
4. Vai para "Project Settings" → "API"
5. Copia:
   - `Project URL` → vai em `SUPABASE_URL`
   - `anon key` → vai em `SUPABASE_ANON_KEY`

## 2. Criar a Tabela

No Supabase, vai a **SQL Editor** e executa:

```sql
CREATE TABLE users (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  email VARCHAR(255) NOT NULL UNIQUE,
  password_prefix VARCHAR(3) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Criar índice para email para queries mais rápidas
CREATE INDEX idx_users_email ON users(email);
```

## 3. Atualizar o .env

Abre o arquivo `.env` e substitui:
- `SUPABASE_URL` → cola o teu Project URL do Supabase
- `SUPABASE_ANON_KEY` → cola a tua anon key

## 4. Instalar Dependências

```bash
npm install
```

## 5. Iniciar o Servidor

```bash
npm start
```

O servidor vai estar em `http://localhost:3000`

## 📊 Ver os Dados

No Supabase, vai a:
- **Table Editor** → `users`

Vais ver todos os emails e os 3 primeiros dígitos das passwords guardados.

## ⚠️ Segurança

Este é um exemplo educacional. Em produção:
- ✅ Nunca guardes password_prefix (mesmo que 3 dígitos)
- ✅ Usa Hash para passwords (bcrypt, argon2)
- ✅ Implementa rate limiting
- ✅ Usa HTTPS
- ✅ Implementa 2FA
- ✅ Adiciona validações no frontend e backend
