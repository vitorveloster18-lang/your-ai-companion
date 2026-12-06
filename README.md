# Your AI Companion

Aplicação web de companheiro de IA com avatar em vídeo e voz.

Um projeto **Origen Labs**.

## O que é

O Your AI Companion — "Avatar Agent Studio" — é uma interface web para conversar com um agente de IA que tem rosto, voz e memória. Em vez de uma janela de chat comum, você fala com um avatar em vídeo que ouve, pensa, responde e reage com expressões — e que lembra o que foi dito nas conversas anteriores.

O aplicativo é a camada de interface e voz: a conversa acontece com um agente conectado — uma Supabase Edge Function ou um servidor local (por exemplo, em Python) — configurado pelo usuário nas configurações do app.

## Recursos

- **Avatar em vídeo com estados** — standby, ouvindo, pensando, falando, entrando e saindo, além de emoções (feliz, triste, tímido, convencido, surpreso, confuso, irritado, sonolento). Há também um modo alternativo de **orbe animado**.
- **Conversa por texto ou voz** — digite ou fale pelo microfone (reconhecimento de fala do navegador), com indicador de nível do microfone e legendas das falas.
- **Voz de resposta em três modos** — síntese local no navegador com Kokoro (`kokoro-js`), servidor Kokoro remoto, ou a voz do navegador (Web Speech API) como alternativa.
- **Memória de conversa** — o histórico de cada agente é usado como contexto nas mensagens seguintes.
- **Vários agentes** — conecte diferentes agentes (Supabase ou local), cada um com nome, URL, chave, nome da função e `agent_id`; as configurações ficam salvas no navegador.
- **Detecção de emoção** — a emoção indicada na resposta do agente aciona a expressão correspondente do avatar.
- **Vídeos do avatar na nuvem** — os vídeos de cada estado podem ser carregados da nuvem por sessão.
- **Painel de configurações** — voz, microfone, avatar, agentes e comportamento, tudo ajustável na interface.

## Tecnologias

- TanStack Start + TanStack Router, React 19, Vite 7, TypeScript
- Tailwind CSS 4, Radix UI / shadcn, React Hook Form + Zod, TanStack Query, Recharts
- Supabase (banco, autenticação e Edge Functions)
- `kokoro-js` (síntese de voz local)
- Cloudflare Workers (`wrangler.jsonc`)
- Bun

## Como rodar

Pré-requisitos: Node.js 20+ ou Bun.

```bash
bun install     # ou npm install
bun run dev     # ou npm run dev — abre o app em modo de desenvolvimento
```

Outros comandos:

| Comando | O que faz |
| --- | --- |
| `bun run dev` | Servidor de desenvolvimento (`vite dev`) |
| `bun run build` | Build de produção (`vite build`) |
| `bun run preview` | Serve o build localmente (`vite preview`) |
| `bun run lint` | Verificação com ESLint |
| `bun run format` | Formatação com Prettier |

## Configuração

1. Copie o arquivo de exemplo e preencha com os dados do seu projeto Supabase:

```bash
cp .env.example .env
```

| Variável | Descrição |
| --- | --- |
| `VITE_SUPABASE_URL` | URL do projeto Supabase (uso no cliente) |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Chave publicável do Supabase (uso no cliente) |
| `SUPABASE_URL` | URL do projeto Supabase (uso no servidor/SSR) |
| `SUPABASE_PUBLISHABLE_KEY` | Chave publicável do Supabase (uso no servidor/SSR) |
| `SUPABASE_SERVICE_ROLE_KEY` | Chave service role — **somente no servidor**. Ignora as regras de RLS e nunca deve ser exposta no cliente. |

2. Abra o app, vá em **Configurações › Agentes** e conecte o seu agente: informe a URL da Supabase Edge Function (ou do servidor local), a chave e o nome da função. A conexão do agente fica salva no navegador.

> ⚠️ Nunca commite o arquivo `.env` — ele pode conter chaves. O `.env` já está no `.gitignore` deste repositório.

## Estrutura

- `src/routes/` — rotas do app (página principal do avatar)
- `src/components/` — avatar, orbe, painel de configurações e demais componentes
- `src/lib/` — agentes, memória, voz (TTS), configurações e áudio
- `src/integrations/supabase/` — clientes Supabase (cliente e servidor) e tipos
- `supabase/` — configuração e recursos do Supabase

## Origen Labs

Projeto da **Origen Labs** — criamos identidades digitais, não só chatbots.
