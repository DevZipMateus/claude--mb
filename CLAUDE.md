# CLAUDE.md — Sertpel

## Projeto
Site institucional da **Sertpel Comércio de Materiais de Higiene e Limpeza LTDA**.
- **Pasta:** `/home/ramal421/Documentos/sites calude/sertpel/`
- **CNPJ:** 07.778.698/0001-10
- **Endereço:** Rua Humberto Ortolan, 1290 — Sertãozinho–SP
- **Horário:** Seg–Sex 7h30–17h30
- **E-mail:** pascuti_5@hotmail.com
- **WhatsApp:** a confirmar com o cliente (placeholder atual: `https://wa.me/5516999999999`)
- **Instagram:** https://www.instagram.com/sertpelhigieneelimpeza/
- **Facebook:** https://www.facebook.com/search/top?q=sertpel%20sistema%20de%20higiene%20e%20limpeza

---

## Regras gerais (sempre seguir)

- `lang="pt-BR"` obrigatório em todas as páginas
- Links WhatsApp sempre no formato `https://wa.me/55XXXXXXXXXXX` (compatível com GTM)
- Nunca usar `target="_blank"` sem `rel="noopener"`
- Badge MonteSite sempre no rodapé:
  ```html
  <div id="montesite-footer-badge"></div>
  <script src="https://vaabpicspdbolvutnscp.supabase.co/functions/v1/get-footer-iframe"></script>
  ```
- Sempre incluir `script.js` antes de fechar o `</body>`

---

## Paleta de cores

```css
--green:       #1c7d2c
--green2:      #1a7028
--green3:      #228f33
--green-light: #38b84f
--green-pale:  #eaf7ec
--black:       #0d0d0d
--white:       #ffffff
```

Fontes: **Montserrat** (títulos/botões) + **Inter** (corpo)

---

## Perguntas obrigatórias ANTES de criar um novo site

Ao iniciar um novo projeto de site, sempre perguntar ao cliente:

1. **Nome completo da empresa** e ramo de atuação
2. **Telefone / WhatsApp** (com DDD) para o botão flutuante e CTAs
3. **E-mail de contato**
4. **Endereço completo** (rua, número, cidade, estado)
5. **Horário de atendimento**
6. **Redes sociais** (Instagram, Facebook, LinkedIn etc.)
7. **CNPJ** (para rodapé)
8. **Logo** — pedir o arquivo; se não tiver, usar placeholder
9. **Imagem hero** — perguntar se tem arquivo ou usar Unsplash temático
10. **Slogan / frase de impacto** para o hero
11. **Cores preferidas** ou referência de site
12. **Seções desejadas** (sobre, produtos, galeria, depoimentos etc.)
13. **Domínio** (para sitemap.xml e robots.txt)

---

## Estrutura padrão de seções

```
Header fixo → Hero → Stats banner → Sobre → Produtos → Empresa (MVV)
→ Segmentos → CTA → Contato → Footer → WPP float → Badge MonteSite
```

---

## Efeitos visuais padrão (incluir em todos os sites)

- **Page fade-in:** `body { animation: pageIn .5s ease both; }`
- **Scroll progress bar** no topo
- **Hero particles** (20 partículas flutuantes)
- **Reveal / reveal-left / reveal-right** com IntersectionObserver
- **Smooth scroll** para âncoras
- **Stagger** nos grids (transition-delay por filho)
- **Spotlight** nos cards (radial-gradient no mousemove)
- **Ripple** nos botões
- **Typewriter** no `.hero-slogan`
- **Contador animado** nos `.stat-num`
- **WPP float pulse** (dois anéis pulsando)
- ~~Cursor personalizado~~ — **REMOVIDO a pedido do cliente**

---

## Responsividade — breakpoints padrão

| Breakpoint | Largura  | Principais ajustes                                      |
|------------|----------|---------------------------------------------------------|
| Tablet     | ≤1023px  | Menu hamburguer, logo 60px, header 68px, mvv 2 colunas  |
| Mobile L   | ≤768px   | Logo 48px, seg-grid 3 colunas, mvv 2 colunas            |
| Mobile M   | ≤580px   | Botões hero em coluna, seg/mvv 1 coluna, stats empilhado |
| Mobile S   | ≤480px   | Padding cards reduzido, logo 40px, header 60px          |
| Mobile XS  | ≤360px   | Logo 34px, header 56px, fontes menores, footer compacto  |

- Desativar `background-attachment: fixed` em ≤1023px (parallax)
- Desativar WPP pulse rings em ≤768px

---

## Galeria de imagens

Quando o site tiver galeria:
- Pasta: `images/galeria/` (nomear: `galeria-01.jpg`, `galeria-02.jpg` etc.)
- Verificar sempre se todas as imagens da pasta estão referenciadas no HTML
- Layout padrão: grid 4 colunas → 3 → 2 → 1 (por breakpoint)
- Adicionar lightbox ou zoom ao clicar (confirmar com cliente)

---

## Carrossel

Quando o site precisar de carrossel:
- Usar **Swiper.js** (CDN) — sem dependências extras
- Configuração padrão: loop, autoplay 4s, pagination dots, navigation arrows
- Responsivo: slidesPerView 1 no mobile, 2 no tablet, 3 no desktop
- Sempre testar loop + autoplay + swipe touch

---

## Git — fluxo obrigatório após cada sessão de trabalho

### 1. Login GitHub (se necessário)
```bash
gh auth login
# Escolher: GitHub.com → HTTPS → Login with a web browser
```

### 2. Sempre dar push ao final de cada sessão
```bash
git add -A
git commit -m "descrição das alterações"
git push
```

### 3. Se o repositório ainda não existir
```bash
git init
git remote add origin https://github.com/USUARIO/REPO.git
git branch -M main
git push -u origin main
```

> **Regra:** Ao terminar qualquer trabalho no site, sempre perguntar ao usuário se deseja fazer o commit e push. Não fazer sem confirmação.

---

## Página Vitrine

- Arquivo: `vitrine.html`
- Iframe src: `https://sertpel.egestor.com.br/vitrine/`
- Header 80px, sem footer, sem scroll (`overflow: hidden`)
- Altura iframe = `window.innerHeight - 80 - 63` (calculado via JS)
- Links do header apontam para `index.html#seção`

---

## Arquivos do projeto

| Arquivo        | Descrição                          |
|----------------|------------------------------------|
| `index.html`   | Página principal                   |
| `vitrine.html` | Página da vitrine online           |
| `style.css`    | Todos os estilos                   |
| `script.js`    | Todos os scripts                   |
| `sitemap.xml`  | Sitemap (atualizar lastmod)        |
| `robots.txt`   | Allow + Sitemap                    |
| `images/`      | Logo, hero-bg e demais imagens     |
