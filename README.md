# Spanholi Móveis Planejados — Landing Page

Protótipo de prospecção: landing page institucional + captura de lead qualificado para orçamento via WhatsApp.

## Como abrir

Descompacte o ZIP e clique duas vezes em **`index.html`** — abre direto no navegador. Sem build, sem servidor, sem dependências locais. Só requer conexão à internet (Google Fonts).

## O que está aqui

```
spanholi-site/
├── index.html              ← single-file: HTML + CSS + JS
├── README.md               ← este arquivo
└── images/                 ← 7 fotos convertidas para WebP
    ├── logo-spanholi.webp
    ├── cozinha-laca-cinza.webp
    ├── sala-painel-ripado.webp
    ├── dormitorio-painel-ripado.webp
    ├── cozinha-revestimento-3d.webp
    ├── sala-tv-ripado-claro.webp
    └── cozinha-verde-sage.webp
```

Peso total: ~165 KB. Carrega instantâneo mesmo em 4G.

## Pontos para destacar na apresentação

**1. A paleta verde-floresta + dourado é a marca.**
Os concorrentes locais (vide `vertical-playbooks.md` e `uberlandia-context.md`) padronizam em branco/cinza/madeira. O Spanholi tem um logo distintivo em verde profundo com dourado — esse site honra isso e transforma em diferenciação visual real. O hero verde escuro com depoimentos em verde reforça memorabilidade; as seções creme dão respiro e legibilidade.

**2. Estrutura conduz para um único objetivo: orçamento.**
Cinco CTAs estratégicos para o WhatsApp ao longo do scroll (nav, hero, formulário, footer + redes). O formulário pré-qualifica o lead com chips de ambiente (cozinha/dormitório/sala/closet/etc.) e prazo de início — quando o WhatsApp abre, a primeira mensagem já chega estruturada com nome, contato, ambientes selecionados e prazo. Reduz fricção do Jean ao responder.

**3. Os depoimentos são reais, do Google.**
Seis avaliações verídicas de clientes (Nathalia, Cleuza, Douglas, Vânia, Giovan, Vânia Maria) renderizadas em layout editorial, não carrossel. É prova social com peso, sem invenção.

**4. Detalhes finos da identidade.**
- Losangos decorativos (motif do logo) reaparecem nos marcadores de etapa do "Processo"
- Tipografia: Cormorant Garamond (serif art-deco) + DM Sans (sans refinada) — ecoa o estilo do logo
- Marcadores numerados das seções: "001 — Portfólio", "002 — Processo", "003 — Depoimentos", "004 — Vamos conversar"
- Hover suave nas cartas do portfólio (zoom 1.05× em 1100ms) — sutil mas presente
- Itálico dourado nas headlines como assinatura recorrente

**5. Mobile-first de verdade.**
Menu hambúrguer, grid responsivo, formulário com inputs amplos, botão primário 44px de altura. Testar no celular durante a reunião — funciona limpo.

## Próximos passos sugeridos para Jean (Phase 2)

- Substituir descrições/bairros placeholder dos projetos pelos dados reais (nomes/bairros que ele queira citar)
- Trocar 1–2 fotos do portfólio pelas mais recentes
- Adicionar Google Analytics ou Meta Pixel no `<head>` para medir lead-rate
- Considerar domínio próprio (`spanholiplanejados.com.br`)
- O formulário hoje abre WhatsApp; pode evoluir para enviar também por e-mail/Sheets se a operação crescer

## Como isso escalaria para produção

Single-file HTML é ideal para um lançamento rápido. Pode ser hospedado direto em Netlify, Vercel ou GitHub Pages com domínio próprio em ~30 minutos. Quando o Jean quiser editar conteúdo sem mexer no código, dá para migrar a lista de projetos para um CMS leve (Decap, Sanity) mantendo a mesma estrutura visual. Nenhum reescrever necessário.

---

Feito com cuidado em Uberlândia.
