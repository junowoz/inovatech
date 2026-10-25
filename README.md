# Inovatech

O **Inovatech** é uma iniciativa de empreendedorismo tecnológico formada por
alunos e professores dos cursos de Computação da Fametro. Esta é a plataforma
web que reúne os projetos apresentados, com inscrição de novos projetos,
diretório navegável e painel administrativo.

Site: [inovatech.junowoz.com](https://inovatech.junowoz.com) · Desenvolvimento e
design: [@junowoz](https://junowoz.com)

## Stack

- **Next.js 16** (App Router) · **React 19** · **TypeScript**
- **Tailwind CSS v4** + **shadcn/ui** (Radix primitives, lucide icons)
- **Cloudflare Workers** (via `@opennextjs/cloudflare`) · **D1** (SQLite, via
  Drizzle ORM) · **R2** (media storage, shared `junowoz-bucket`)
- Auth: cookie-based sessions backed by D1 (`lib/auth/*`), no third-party
  auth provider
- **Zod** + **react-hook-form** — validação de formulários
- **Zustand** — estado do wizard de inscrição (client)

## Como rodar

```bash
pnpm install
cp .env.example .env
pnpm db:migrate:local        # cria o schema no D1 local (miniflare)
pnpm db:seed:local           # lookups + um admin de dev (ver saída do comando)
pnpm dev                     # http://localhost:3000
```

Bindings do Cloudflare (D1 `DB`, R2 `BUCKET`) vêm de `wrangler.jsonc` via
miniflare — `next dev` já lê o D1/R2 local automaticamente
(`initOpenNextCloudflareForDev()` em `next.config.ts`). Tudo roda 100% local,
sem depender de nenhum recurso cloud.

### Variáveis de ambiente

Veja [.env.example](.env.example). As principais:

| Variável | Descrição |
| --- | --- |
| `NEXT_PUBLIC_SITE_URL` | URL canônica (SEO / sitemap) |
| `NEXT_PUBLIC_MIDIA_URL` | Base do endpoint `/midia` que serve os objetos do R2 (`/midia/` em todo ambiente) |
| `NEXT_PUBLIC_CONTACT_EMAIL` | E-mail público (`inbox@junowoz.com`) |
| `NEXT_PUBLIC_GA_ID` | Google Analytics (opcional) |
| `CLOUDFLARE_ACCOUNT_ID` / `CLOUDFLARE_D1_DATABASE_ID` / `CLOUDFLARE_D1_TOKEN` | Opcionais, só para `drizzle-kit studio` contra o D1 remoto |

## Banco de dados (D1 / Drizzle)

- Schema: [`lib/db/schema.ts`](lib/db/schema.ts).
- `pnpm db:generate` — gera migrations SQL em `./drizzle` a partir do schema.
- `pnpm db:migrate:local` — aplica as migrations no D1 local (miniflare).
- `pnpm db:migrate:remote` — aplica futuras migrations no D1 de produção com o
  `cf` oficial e a credencial de operador ativa.
- `pnpm db:studio` — abre o Drizzle Studio contra o D1 remoto (usa as
  `CLOUDFLARE_*` env vars).

## Deploy

Este app só é publicado via **Cloudflare Workers Builds** (`git push main`) —
os scripts `deploy`/`upload` locais falham de propósito. Não faça deploy local.
Na conta Cloudflare **Juno Woz**, conecte o repositório ao Workers Builds,
configure a branch de produção `main`, o comando de build
`pnpm install --frozen-lockfile && pnpm exec opennextjs-cloudflare build` e o
comando de deploy `pnpm exec wrangler deploy`. O Worker usa o domínio
`inovatech.junowoz.com` declarado em `wrangler.jsonc`.
Faça a conexão após o commit e push desta migração: a etapa **Save and Deploy**
da importação do repositório inicia a primeira publicação.

Os recursos de dados de produção já estão preparados na conta **Juno Woz**:

- D1 `inovatech`, ID `7fd3a010-24e1-4692-be15-34932aedbb6e`, ligado como
  `DB` em `wrangler.jsonc`. As migrations `0000` e `0001` foram aplicadas.
- R2 compartilhado `junowoz-bucket`, ligado como `BUCKET`; os objetos desta
  aplicação ficam somente sob `inovatech/`.
- Os valores públicos de produção têm defaults no código e constam em
  `wrangler.jsonc`: URL `https://inovatech.junowoz.com`, mídia `/midia/` e
  contato `inbox@junowoz.com`. Se forem alterados, atualize também as variáveis
  `NEXT_PUBLIC_*` em **Workers Builds → Settings → Build → Build variables and
  secrets** antes de publicar, porque o Next.js as incorpora ao bundle durante
  o build. As `vars` do Wrangler só chegam ao runtime do Worker.
- Defina `PNPM_VERSION=10.33.2` no ambiente de build para coincidir com o
  `packageManager` do projeto. `NEXT_PUBLIC_GA_ID` é opcional.

### Dados

Os dados de produção estão no D1 remoto (65 projetos, 250 membros, lookups e o
administrador) e as imagens no R2, em `junowoz-bucket/inovatech/`. O arquivo do
pacote está em `public/files/pacote-inovatec.zip`. Não reimporte dados sobre o D1
já preenchido. A senha do administrador fica no gerenciador de senhas; troque-a
pelo painel.

## Scripts

| Script | Ação |
| --- | --- |
| `pnpm dev` | Servidor de desenvolvimento |
| `pnpm build` | Build de produção (Next.js) |
| `pnpm start` | Servir o build |
| `pnpm lint` | ESLint |
| `pnpm typecheck` | `tsc --noEmit` |
| `pnpm format` | Prettier |
| `pnpm db:generate` | Gera migrations Drizzle |
| `pnpm db:migrate:local` / `:remote` | Aplica migrations no D1 |
| `pnpm db:seed:local` | Popula lookups + admin de dev no D1 local |
| `pnpm preview:local` | Build OpenNext + preview via Wrangler (roda como Worker localmente) |

## Arquitetura

A documentação completa de arquitetura, convenções e regras do projeto está em
[AGENTS.md](AGENTS.md) (com symlink em `CLAUDE.md`). Resumo:

- `app/` — rotas (App Router). Grupo `(main)` carrega Header/Footer; `login` usa
  layout próprio. `app/midia/[...path]` serve os objetos do R2.
- `app/actions/` — Server Actions (auth, inscrição, admin).
- `components/` — `ui/` (shadcn) + componentes por domínio.
- `lib/` — `db/` (schema Drizzle + client + queries), `auth/` (sessão +
  senha), `storage.ts` (R2), `stores/`, `validations/` (zod), `types/` e
  utilitários.
- `proxy.ts` — checa a presença do cookie de sessão e protege `/dashboard`.
