# BRUTE_MAN // ARSENAL IA — Pacote Completo v2.3 (Schema JSON v2.2)

Versão unificada (PC + celular no mesmo arquivo HTML via `@media`) com **prévia estática de páginas HTML/protótipos no carrossel**, **Modal Stage interativo interno com Social retrátil** e **Testador de Iframe direto no cadastro do Admin**.

## Arquivos do Pacote

1. **`HUB_ADMIN-v2.html`** — Bancada privada **ADMIN CMS v2.3** (manter apenas no seu PC; PIN padrão: `1234`).
   - Botão **`🧪 Testar Iframe`** ao lado da URL de Destino (e `🧪` em cada slot de mídia) com prévia ao vivo e dois botões de decisão: **`✅ Abriu OK → Modal Interno`** vs **`↗ Bloqueou → Abrir Direto`**.
   - Nova opção **`Página / App`** (`tipo: "page"`) nos slots do carrossel (até 10 mídias misturando imagens, vídeos, Drive, YouTube e páginas HTML).
   - Chave **`▣ Abrir no Radar (Modal Iframe)`** por registro (`abrirNoRadar: true/false`).
   - Auditoria automática alertando sobre domínios conhecidos por bloquear iframe e excesso de previews HTML ao vivo.

2. **`HUB_PUBLICO-v2.html`** — Vitrine pública **v2.3** (identidade **Black Tático**).
   - **No GitHub Pages, renomeie para `index.html`.**
   - No modo `16:9` (desktop), slides `page` (`index.html`, `*.github.io`, Google Docs) aparecem como **pôster estático e imóvel escalado (`1280×720` → card)** usando `IntersectionObserver` + `ResizeObserver` para economizar RAM.
   - No mobile, Lista e `1:1`, exibe capa leve + selo `APP LIVE` (preservando performance e bateria).
   - Clicar em **`Abrir ▣`** (nos itens com `abrirNoRadar: true`) abre o **Modal Stage** centralizado (`94vw × 88dvh`, sem tela cheia total) com o app/vídeo/Drive/Docs funcional, **barra de alerta** em domínios que costumam bloquear iframe, botão **`Abrir direto em nova aba ↗`** e **painel Social retrátil (`💬 Social`)** integrado ao mesmo `SocialStore`.
   - Deep link direto: `?item=<id>&preview=1`.

3. **`radar_catalogo.json`** — Base oficial **schema v2.2** preservando todos os seus dados atuais + exemplo **`PROTÓTIPO 01 DA BRUTE_MAN tv`** apontando para `https://bruto-man.github.io/B-M_prototypes/hologram/index.html` (`abrirNoRadar: true`, slide `tipo: "page"`). *(Basta abrir o Admin e adicionar suas 2 imagens do Drive se quiser misturá-las no carrossel dele.)*

## Como Publicar / Atualizar no GitHub Pages

1. Extraia este `.zip` em uma pasta no PC.
2. Guarde **`HUB_ADMIN-v2.html`** somente localmente.
3. No repositório público, envie **`HUB_PUBLICO-v2.html`** (renomeado para **`index.html`**) e **`radar_catalogo.json`** na mesma pasta.
4. Aguarde ~30–60 s para o GitHub Pages publicar e teste com `?v=3` (ou aba anônima) para evitar cache antigo.
