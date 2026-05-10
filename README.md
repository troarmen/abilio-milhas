# A+ Milhas — Site oficial do curso

Landing page de venda do curso **A+ Milhas** (Abilio Milhas), com checkout 100% via Hotmart.

## Estrutura

```
.
├── index.html          # Página única (todas as seções de venda)
├── styles.css          # CSS mobile-first com a identidade roxo/amarelo
├── script.js           # Header sticky, smooth scroll, FAQ, animações
├── robots.txt          # SEO
├── sitemap.xml         # SEO
├── site.webmanifest    # PWA básico
├── assets/
│   ├── favicon.svg     # Favicon (logo A+)
│   └── og-image.svg    # Imagem de compartilhamento social
└── README.md
```

## Como rodar localmente

Não há build. Basta abrir o `index.html` no navegador, ou subir um servidor local:

```bash
# Python 3
python3 -m http.server 8000

# ou Node (npx)
npx serve .
```

Depois acesse <http://localhost:8000>.

## Deploy

Funciona em qualquer hospedagem de site estático. Recomendados:

- **Netlify** — arrasta a pasta no painel ou conecta um repositório Git.
- **Vercel** — `vercel` na pasta, ou via GitHub.
- **Cloudflare Pages** — conecta ao Git.
- **Hostinger / GoDaddy / Locaweb** — sobe os arquivos via FTP.

### Configuração do domínio

1. Aponte o domínio (ex: `amaismilhas.com.br`) para o provedor de hospedagem.
2. Atualize as URLs canônicas no `index.html`, `sitemap.xml` e `og:image` se o domínio for diferente.

## CTAs / Hotmart

Todos os botões de compra apontam para:

```
https://pay.hotmart.com/N97214022M
```

Para trocar essa URL no futuro (ex: novo link de oferta, cupom, upsell), basta abrir `index.html` e usar **Localizar e substituir** com a string acima.

## SEO — Checklist do que já está pronto

- [x] `<title>` e `<meta description>` otimizados
- [x] Open Graph + Twitter Cards
- [x] Schema.org `Course` (rich snippet de curso no Google)
- [x] Schema.org `FAQPage` (rich snippet de perguntas no Google)
- [x] Idioma `pt-BR` declarado
- [x] URL canônica
- [x] `robots.txt` + `sitemap.xml`
- [x] Mobile-first responsivo (testado em 360px+)
- [x] Acessibilidade básica (skip link, ARIA labels, foco visível)
- [x] Performance: CSS e JS pequenos, sem dependências externas pesadas

### O que ajustar antes de publicar

1. **Domínio**: trocar `https://amaismilhas.com.br/` pelo domínio real em:
   - `index.html` (canonical, og:url, og:image, schema.org)
   - `sitemap.xml`
   - `robots.txt`

2. **Imagem de compartilhamento (OG)**: o arquivo `assets/og-image.svg` funciona em alguns canais, mas Facebook/WhatsApp preferem PNG/JPG.
   Para gerar a versão raster (1200×630):
   - Online: <https://cloudconvert.com/svg-to-png> (faça upload do SVG e baixe como PNG/JPG)
   - Ou Inkscape: `inkscape og-image.svg --export-type=png --export-width=1200`
   - Salve como `assets/og-image.jpg` e troque a extensão nas meta tags.

3. **Foto do instrutor**: hoje há um placeholder com a logo. Para substituir por uma foto real:
   - Coloque a foto em `assets/abilio.jpg`
   - No `index.html`, troque o bloco `.photo-placeholder` por `<img src="assets/abilio.jpg" alt="Abilio Milhas" />`.

4. **Depoimentos**: os 3 depoimentos atuais são exemplos genéricos. Substituir por depoimentos reais (com permissão dos alunos) aumenta muito a conversão.

5. **Pixel/analytics**: adicionar antes do `</head>`:
   - Google Analytics 4
   - Meta Pixel (Facebook/Instagram Ads)
   - Hotmart Pixel (para rastrear conversão)

## Identidade visual

| Cor                | Uso                       |
|--------------------|---------------------------|
| `#5B189A` (roxo)   | Primária — header, fundos |
| `#2D0A5C` (roxo escuro) | Backgrounds e contraste |
| `#FFC72C` (amarelo) | CTAs, destaques, logo    |
| `#FF8A00` (laranja) | Gradiente em CTAs        |
| Branco / cinza     | Fundos e textos           |

Fontes: **Poppins** (títulos) e **Inter** (corpo) — carregadas do Google Fonts.

## Licença / direitos

Conteúdo e identidade visual pertencem a Abilio Milhas / A+ Milhas.
