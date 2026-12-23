# A-Body

App de treino (React + Vite) publicado na Vercel, com versão Android via Capacitor e dados no Supabase.

## Comandos
- `npm run dev`: servidor local
- `npm test`: testes (node --test, pasta test/)
- `npm run check`: testes + build. Rodar antes de dizer que terminou.
- `npm run android:sync`: build + sync Android (só quando eu pedir)

## Mapa
- src/App.jsx: tela principal, arquivo grande (~5.200 linhas). Use grep para achar a função; não leia inteiro.
- src/*.js: regras de treino (adaptation, presets, personal-rules, plan-draft, workout-timing, history-sync)
- api/: funções serverless. api/claude.js e api/openai.js chamam a API da OpenAI (modelo em OPENAI_MODEL), não a da Anthropic.
- supabase/ e supabase-*.sql: esquema e segurança do banco. Mudança aqui só com meu ok.
- test/: um arquivo de teste por módulo.

## Cuidados
- Não mudar o modelo de IA nem os prompts sem eu pedir.
## Regras do Rafa (valem para todo projeto)
- Responder em português.
- Não instalar pacote sem o meu sim. Antes de qualquer npm/pip install:
  pacote publicado há pelo menos 7 dias, checar socket.dev e osv.dev,
  rodar dry-run, fixar a versão exata e me mostrar pacote, versão, data e alertas.
- Nunca apagar lockfiles. Preferir `npm ci`.
- Não ler, mostrar ou alterar arquivos .env* sem me perguntar. Nunca mostrar chaves no chat.
- Não fazer commit nem push sem eu pedir.

## Economia de contexto
- Não ler arquivos grandes inteiros: use grep/rg e leia só o trecho necessário.
- Não colar logs inteiros: filtre com `| tail -50` ou `| grep -i error`.
- Ao rodar testes, mostre só as falhas.
