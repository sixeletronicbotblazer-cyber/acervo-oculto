# Super Pack Acervo Oculto — Landing Page

Landing page de vendas do **Super Pack Acervo Oculto** (mais de 2.000 arquivos digitais de magia, bruxaria, astrologia e saberes esotéricos).

- **Produto:** Super Pack Acervo Oculto — R$ 14,90 (pagamento único)
- **Checkout:** [Cakto](https://pay.cakto.com.br/mvprm9f_1430981)
- **Stack:** HTML único (SPA React embutida, build de produção) — sem dependências de servidor

## Publicação

A página é 100% estática. Basta servir os arquivos deste diretório por qualquer host estático
(GitHub Pages, Netlify, Vercel, Cloudflare Pages, Hostinger, etc.):

```
acervo-oculto/
├── index.html   ← página completa (React + CSS embutidos)
├── cinzel-bold-BnVU4aZj.ttf
├── dm-serif-normal-DEPTIRtf.ttf
├── dm-serif-italic-BcqReR-k.ttf
├── cormorant-bold-italic-DmATBfMx.ttf
├── fira-sans-400-a0AnQzuD.woff2
├── fira-sans-600-CXKlxLG9.woff2
└── fira-sans-700-CRhwpWTq.woff2
```

> Importante: manter os arquivos de fonte na **mesma pasta** do `index.html` (referenciados por caminho relativo).

## Rastreamento configurado

| Ferramenta | ID | Eventos |
|---|---|---|
| Meta (Facebook) Pixel | `900080772936894` | `PageView` automático + `InitiateCheckout` (valor 14,90 BRL) no clique do botão de compra |
| Microsoft Clarity | `zoioldfdql` | Gravações de sessão e heatmaps (automático) |

### Validação do pixel

- Extensão [Meta Pixel Helper](https://chrome.google.com/webstore/detail/meta-pixel-helper/fdgkkebgnbjedoapcbagkkoiomcapgem) no Chrome
- Painel do Gerenciador de Eventos do Meta: https://business.facebook.com/events_manager2
- Painel do Clarity: https://clarity.microsoft.com (projeto `zoioldfdql`)

## Checkout

O botão **"Quero meu acervo completo"** aponta diretamente para a Cakto
(`https://pay.cakto.com.br/mvprm9f_1430981`) e dispara o evento `InitiateCheckout`
do pixel antes da navegação, permitindo otimizar campanhas por início de checkout.
