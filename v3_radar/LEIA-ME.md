# BRUTE_MAN // ARSENAL IA — Pacote Completo v2.2 (Schema JSON v2.1)

Versão unificada e mais atual do portal (PC + celular no mesmo arquivo HTML via CSS responsivo `@media`), com rótulos visuais alinhados para **v2.2** no Admin e **schema JSON v2.1** coerente em todos os arquivos.

## Arquivos do Pacote

1. **`HUB_ADMIN-v2.html`** — Bancada privada **ADMIN CMS v2.2** (manter apenas no seu PC ou uso próprio; PIN padrão: `1234`).
   - 7 abas: Arsenal & Casos (até 10 mídias por card, Publicado/Rascunho, Dossiê em Foco), Topo & Identidade (banner com overlay configurável), Menus & Atalhos, Categorias, Cofre de Prompts, Agentes e Carrossel & Auditoria.
   - `DEFAULT_DATA` alinhado ao schema **v2.1** (incluindo `bannerTopo`, `bannerOpacidade`, `carrosselAuto` e `carrosselSegundos`).
   - Layout PC intacto + mobile harmonizado (`≤ 900px` e `≤ 420px`) com topbar em 2 linhas, abas com degradê/`scroll-snap`, ícones SVG inline e modais em *bottom sheet*.

2. **`HUB_PUBLICO-v2.html`** — Vitrine pública **v2.2** (identidade **Black Tático**, somente leitura com camada social em `localStorage` por `id` fixo).
   - **No GitHub Pages, renomeie este arquivo para `index.html`.**
   - Rótulos internos e fallback alinhados ao catálogo **v2.1**.
   - Layout PC (`> 820px`) + mobile (`≤ 820px` e `≤ 360px`) no mesmo arquivo: barra inferior fixa, busca dedicada sem `Ctrl + K`, `overscroll-behavior: contain`, inputs em `16px`, mini-capa `16:9` na Lista, carrossel automático pausável e grades `16:9` / `1:1` sem colisão de selos.

3. **`radar_catalogo.json`** — Base oficial **v2.1** com seus dados preservados (9 registros publicados, 1 rascunho oculto, 3 prompts e 3 agentes).
   - Deve ficar na **mesma pasta** do `index.html` no GitHub Pages.

## Como Publicar / Atualizar no GitHub Pages

1. Extraia este `.zip` em uma pasta no seu computador.
2. Guarde o **`HUB_ADMIN-v2.html`** apenas localmente (não envie ao repositório público).
3. Envie ao repositório público apenas **`HUB_PUBLICO-v2.html`** (renomeado para **`index.html`**) e **`radar_catalogo.json`** na mesma pasta.
4. Aguarde ~30–60 s para o GitHub Pages publicar e teste no celular em aba anônima (ou com `?v=2` ao final da URL) para evitar cache antigo.
5. Para mídias do Google Drive, mantenha o compartilhamento como **"Qualquer pessoa com o link"**.
