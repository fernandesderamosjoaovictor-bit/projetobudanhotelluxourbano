# BUDAN Hotel & SPA · guia do site

Site no ar: https://fernandesderamosjoaovictor-bit.github.io/projetobudanhotelluxourbano/

Landing page de hotel de luxo, estática (HTML + CSS + JS, sem servidor).
Abra `index.html` num servidor estático ou hospede a pasta inteira (Netlify, Vercel, Hostinger, S3, cPanel).
Projeto fictício: todos os dados de contato e números são de exemplo.

---

## 1. Antes de publicar ou vender: o que trocar

| O quê | Onde |
|---|---|
| Número do WhatsApp | `assets/budan-6.js`, logo no início: ``var e=`5511900000000` `` (DDI+DDD+número, só dígitos) e `index.html`, texto `(11) 90000-0000` |
| E-mail | `assets/budan-6.js` (``t=`reservas@budanhotel.com.br` ``) e `index.html` (procure `reservas@`) |
| Endereço | `index.html`, procure `Rua Exemplo` (3 lugares) e o link `google.com/maps` |
| CNPJ e razão social | `index.html`, rodapé (`CNPJ 00.000.000/0001-00`) |
| Avisos "dados de exemplo" | `index.html`, procure `exemplo` e `demonstração` e remova quando os dados forem reais |
| Domínio | `index.html`, `<head>`: `og:url`, `og:image` e `canonical` apontam para o GitHub Pages; troque se usar domínio próprio |
| Mensagens prontas do WhatsApp | `assets/budan-6.js`, objeto `n={padrao:..., topo:..., plantas:...}` (uma por botão, ligada pelo atributo `data-wa` no HTML) |

---

## 2. Arquivos

```
index.html                  toda a página (seções comentadas: procure "DOBRA")
LEIA-ME.md                  este guia
assets/
  budan-7.css               todo o CSS (base do template + camada BUDAN no final)
  budan-6.js                todo o JS (GSAP + ScrollTrigger + Lenis + scripts das seções)
  topo-budan3-1600.mp4      vídeo do topo, computador/tablet/celular deitado (1600x900, 1,9 MB)
  topo-budan2-retrato.mp4   vídeo do topo, celular em pé (540x960, 0,8 MB)
  topo-budan2-poster.webp   capa do vídeo (computador)
  topo-budan2-retrato-poster.webp  capa do vídeo (celular)
  fachada-budan-*.webp      dobra 2, fachada
  suite-*.webp              dobra 2, quarto
  living-*.webp             dobra 2, sala (a "janela" que abre)
  lazer-*.webp              dobra 4, carrossel (lobby, piscina, spa, terraço)
  bairro-budan-*.webp       dobra 5, vista aérea
  maquete-budan-*.webp      dobra 6, maquete
  boska-variable.woff2      fonte do H1 e logotipo (ITF Free Font License)
  cormorant-garamond-*.woff2  fonte de H2/H3 (SIL OFL)
  instrument-sans-*.woff2   fonte do texto (SIL OFL)
  favicon-budan.svg, apple-touch-icon.png, og-budan.jpg (imagem de compartilhamento 1200x630)
```

Os números nos nomes (`budan-7.css`, `budan-6.js`) servem para o navegador não usar versão antiga em cache.
Ao editar um desses arquivos, renomeie (ex.: `budan-8.css`) e atualize o nome no `<head>` do `index.html`.

---

## 3. Mapa da página (index.html)

Cada bloco começa com um comentário `<!-- ===== DOBRA N · NOME -->`. Os `id` são usados pelo JS; **não renomeie**.

| Dobra | id | Fundo | O que tem | Classes principais |
|---|---|---|---|---|
| Navegação | `.nav` + `#menu` | transparente → vidro | logotipo, links, botão Reservar, menu de celular | `.nav-marca`, `.nav-link`, `.nav-cta`, `.menu__link` |
| 1 · Topo (hero) | `#topo` | vídeo | selo, nome BUDAN (letras separadas), texto, 2 botões, 3 destaques | `.topo-titulo`, `.topo-letra__in`, `.topo-apoio`, `.topo-cta`, `.topo-fato` |
| 2 · O hotel | `#conceito` | linho | título, fachada, texto, quarto, números 120/24/60%, "janela" da sala | `.conc-titulo`, `.conc-fachada`, `.conc-lead`, `.conc-numero__v[data-contar]`, `.conc-janela` |
| 3 · Suítes | `#plantas` | azul noite | abas Ipê/Jequitibá/Cobertura, número grande, mini-torre, planta SVG interativa, lista de ambientes, ficha | `.pl-aba`, `.pl-num__v`, `.pl-plano[data-plano]`, `.pl-amb[data-nome][data-m2]`, `.pl-chip`, `.pl-tipo` |
| 4 · Spa e lazer | `#lazer` | azul noite | carrossel horizontal de 4 painéis + lista "E mais dez espaços" | `.lz-painel`, `.lz-painel__nome`, `.lz-fim__lista`, `.lz-seta` |
| 5 · Localização | `#localizacao` | linho | lista de pontos com tempos, mapa SVG ilustrativo, foto aérea | `.loc-item[data-loc]`, `.loc-mapa__svg`, `.loc-aerea` |
| 6 · Informações | `#ficha` | linho | maquete, lista de informações práticas, bloco "Reserve direto", números 120/12/24h | `.fi-lista`, `.fi-arvo`, `.fi-dado__num` |
| 7 · Reservas + rodapé | `#contato` | terra escura | formulário (nome, datas, suíte, hóspedes, observação), prévia da mensagem, contatos, rodapé, BUDAN gigante | `.ct-form`, `#ct-entrada`, `#ct-saida`, `.ct-chip`, `.ct-dados`, `.ct-rod`, `.ct-rod__wordmark` |
| Botão flutuante | `.ct-flutua` | — | "Reservar", aparece depois do topo | `.ct-flutua__btn` |

### Suítes: ids internos x números exibidos
As abas usam ids internos `180`, `240`, `420` (atributos `data-tipo`, `data-plano="180" | "240" | "420i" | "420s"`).
O número exibido vem do mapa `bdA={180:260,240:340,420:620}` em `budan-6.js`.
Para mudar uma metragem: troque no mapa `bdA`, no texto das abas, em `.pl-num__v` / `.pl-num__prox` e nos `data-m2` dos ambientes.

### Formulário de reservas
Não envia nada a servidor (sem banco de dados, sem LGPD de armazenamento). Monta a mensagem e abre o WhatsApp.
Campos lidos: `nome`, `entrada`, `saida`, `tipologia`, `hospedes`, `observacao` (função `ll()` no JS).
Validações: nome obrigatório; check-in não aceita data passada; check-out precisa ser depois do check-in.

---

## 4. CSS (assets/budan-7.css)

Duas partes num arquivo só (menos requisições):
1. **Base do template** (minificada): layout, grade, animações de rolagem, componentes.
2. **Camada BUDAN** (no final, comentada, procure `BUDAN Hotel & SPA · camada de identidade`), em 7 blocos:
   1. Fontes e tokens · 2. Tipografia · 3. Cores por dobra · 4. Componentes · 5. Mídia responsiva · 6. Ouro laminado · 7. Acessibilidade e impressão

### Paleta
| Nome | Hex | Uso |
|---|---|---|
| Azul noite | `#0d1828` | dobras escuras, topo |
| Linho | `#eee8df` | dobras claras |
| Tinta terra | `#2e1d14` | texto nas dobras claras |
| Terra escura | `#2a190f` | reservas e rodapé |
| Ouro | `#c9a55a` | botões, detalhes, foco |
| Ouro claro | `#dfc58d` | detalhes no fundo escuro |
| Ouro texto | `#7f5c22` | texto dourado no fundo claro |

### Tipografia
- **Boska** (H1, logotipo, título e marca da última dobra): `--font-marca`
- **Cormorant Garamond** (H2, H3, números): `--font-display`
- **Instrument Sans** (texto, botões, rótulos): `--font-texto`

### Ouro laminado (a única animação de interação)
Gradiente recortado no texto (`background-clip: text`) que desliza de `0%` para `100%` no hover, foco ou toque.
Alvos: logotipo, letras do BUDAN do topo e do rodapé, H2 (linha a linha), H3, links de texto, menu, e o fundo dos botões `.btn--latao`.
Variáveis: `--ouro-lamina` (texto, versão mais escura nas dobras claras), `--lamina-botao` (botões), `--lamina-t` (duração 1,15 s).
Seleção de texto: letras douradas sem caixa (`::selection`).
**Celular e tablet (telas de toque):** como não existe cursor, a lâmina passa sozinha quando o título ou o botão entra na tela e o elemento fica dourado (classe `.is-laminado`, adicionada pelo bloco final do `budan-6.js`; regras no fim do CSS). No computador continua no hover.
Desliga sozinho em: alto contraste do Windows, impressão, navegador sem suporte; sem movimento em "reduzir movimento".

---

## 5. JavaScript (assets/budan-6.js)

Bundle minificado do template (GSAP 3.15, ScrollTrigger, Lenis) + ajustes BUDAN. Pontos editáveis (busque o texto):
- ``var e=`5511900000000`,t=`reservas@...` `` · WhatsApp e e-mail
- `n={padrao:...}` · mensagens por botão
- `function a(e={})` · texto da mensagem do formulário
- `bdA={180:260,...}` · metragens das suítes
- `data-src-retrato` / `data-src-paisagem` (no HTML) · vídeos do topo; o script escolhe pela orientação da tela (não carrega vídeo só em conexão 2G). O vídeo tem `autoplay` + `muted` + `playsinline`; se o aparelho bloquear a reprodução automática (iPhone em modo de pouca energia, navegador dentro de apps), ele começa no primeiro toque ou rolagem.
- `bdNF` (função `Gc`) · menu do topo **fixo** em telas até 1023 px (celular e tablet); no computador ele se esconde ao descer e volta ao subir.
- Bloco final `BUDAN · ouro laminado automático` · lâmina automática em telas de toque.

---

## 6. Auditoria final (30/11/2026)

**Peso no primeiro carregamento**: computador 2,4 MB (antes 5,7 MB), celular 1,3 MB (antes 2,2 MB). Página inteira rolada: 3,5 MB / 1,7 MB.
**Tempo até o maior elemento (LCP), teste local**: 1,45 s computador, 1,2 s celular. **Deslocamento de layout (CLS)**: 0.
**Responsivo, testado sem rolagem lateral em**: 320x568, 360x740, 375x667, 390x844, 412x915, 430x932, 667x375 (deitado), 768x1024, 820x1180, 1024x768, 1024x1366, 1280x800, 1366x768, 1920x1080, 2560x1440.
**Acessibilidade**: 0 problemas de contraste (AA), todas as imagens com texto alternativo e dimensões, todos os botões e campos com nome, sem ids duplicados, referências ARIA válidas, títulos em ordem (1 H1, H2 por dobra, H3 dentro), áreas de toque de 44 px nos links principais, foco visível em ouro, menu de celular com Esc e foco preso, abas navegáveis por setas/Home/End, link "Pular para o conteúdo".
**Robustez**: funciona sem JavaScript (conteúdo visível, sem animações), legível em alto contraste do Windows, estilos de impressão, 0 erros no console.
**Licenças**: Boska (ITF Free Font License, uso comercial e auto-hospedagem permitidos), Cormorant Garamond e Instrument Sans (SIL Open Font License), GSAP (licença padrão gratuita, inclui uso comercial), Lenis (MIT). Imagens e vídeo: fornecidos pelo cliente.

---

## 7. Como trocar coisas comuns

- **Uma imagem**: gere as larguras indicadas em WebP (ex.: 480/800/1200/1600) com o mesmo formato (proporção) e troque os nomes no `srcset` e no `src` da `<img>` correspondente. Mantenha `width`/`height` com a proporção real (evita a página "pular").
- **O vídeo do topo**: H.264, sem áudio, `-movflags +faststart`. Computador 1600x900 (CRF 25); celular recortado em 9:16, 540x960. Gere também a capa (primeiro quadro em WebP). Atualize `data-src-*` e o `<picture>` do topo.
- **Um texto**: edite direto no `index.html` (títulos `h2` são divididos em linhas pelo script ao carregar; escreva normalmente).
- **Uma cor**: tokens no início do CSS base (`--musgo`, `--marfim`, `--latao`...) e na camada BUDAN (`--terra`).
