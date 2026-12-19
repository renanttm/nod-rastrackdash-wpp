# Personalização deste fork (LeadTrip)

Identidade visual da LeadTrip aplicada em 18/12/2026, feito por PalmUP.
Painel claro, com detalhes em roxo (#6c47ff) e login dividido meio a meio.

## O que foi personalizado

| Arquivo | O que mudou |
|---|---|
| `apps/web/src/styles/custom-theme.css` | Tema claro (`@import "./themes/light.css"`), cores roxo/navy/cream, fonte Plus Jakarta Sans, botões e item ativo da sidebar em roxo, números em destaque, login meio a meio (navy à esquerda, cream à direita), barras de investimento do gráfico em roxo claro, seletores dos Relatórios em fundo claro |
| `apps/web/public/brand/logo.svg` | Símbolo da LeadTrip (navy com roxo, para fundo claro) |
| `apps/web/public/brand/favicon.svg` | Ícone da aba: símbolo branco sobre quadrado roxo arredondado |
| `apps/web/public/brand/fonts/` | Plus Jakarta Sans (fonte variável, licença OFL em `OFL.txt`) |
| `docs/PERSONALIZACAO.md` | Este registro |

### Variáveis da Vercel

Não são segredo: deixe **Sensitive desligado**. Marque **Production** e **Preview**.

| Variável | Valor |
|---|---|
| `BRAND_NAME` | `LeadTrip` |
| `BRAND_PRIMARY_COLOR` | `#6c47ff` |
| `BRAND_LOGO_URL` | `/brand/logo.svg` |
| `BRAND_FAVICON_URL` | `/brand/favicon.svg` |

O rodapé "LeadTrip · RastrackDash · powered by PalmUP" aparece sempre e não pode ser escondido.

## Como atualizar (o normal)

1. No GitHub do fork, clique em **Sync fork** e depois em **Update branch**.
2. Faça o deploy da API no Dokploy. As migrations rodam sozinhas quando a API sobe. Quando as notas da versão falarem em migration, faça backup do Postgres antes.
3. A Vercel faz o deploy do painel sozinha, porque está ligada ao fork.

## Se o GitHub mostrar conflito ou "Discard commits"

**NUNCA clique em Discard.** Esse botão apaga a personalização.

Peça ao Claude: "Quero atualizar o sistema para a versão nova sem perder a personalização".

Roteiro do Claude:

1. Criar a branch `backup/antes-da-atualizacao-AAAA-MM-DD`.
2. `git fetch upstream`.
3. Fazer `merge` (nunca rebase, nunca push forçado).
4. Nos conflitos, manter a versão do fork **só** em `custom-theme.css`, `apps/web/public/brand/` e `docs/PERSONALIZACAO.md`. Em todo o resto (lógica, migrations, `pnpm-lock.yaml`), trazer a versão do upstream.
5. Rodar o build: `pnpm --filter @wpptrack/web build`.
6. Fazer o push.
7. Conferir o painel e o rodapé "powered by PalmUP".

Detalhes em `docs/AI_AGENTS.md`, seção "Atualizar um fork personalizado".

## Para mudar o visual de novo

Mexa **só** em `apps/web/src/styles/custom-theme.css` e em `apps/web/public/brand/`. Nunca edite os outros CSS do repositório (`globals.css`, `glass.css`, `layout-system.css`, `crm.css`, `public-report.css` e semelhantes): eles mudam a cada versão e voltam a dar conflito.
