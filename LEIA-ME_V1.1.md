# BRUTE_MAN AI RADAR™ — Estrutura Front-End & Social v1.1

Arquitetura desacoplada, ultra-leve (Zero-Base64) e independente da BRUTE_MAN TV™.

## O que há de novo nesta versão v1.1

1. **Carrossel de até 3 Mídias por Card:**
   - Suporte para links externos diretos (imagem ou vídeo MP4/WebM), links do Google Drive (convertidos automaticamente para miniatura de imagem ou player de vídeo `/preview`) e carregamento de arquivos locais (`📁 Local` via `blob:` em memória para testes rápidos sem pesar o JSON).
   - Setas `◀ / ▶` e indicadores de slide diretamente nos cards **16:9** e **1:1 (Estudo de Caso)**.

2. **Interação Social nos Conteúdos (`localStorage`):**
   - Barra social em todos os modos de exibição (`☰ LISTA`, `▭ 2 COL · 16:9` e `⊞ 5 COL · 1:1`) com **👍 Curtir**, **👎 Não curtir** e **💬 Mensagens**.
   - Modal dedicado de leitura e envio de comentários com identificação do autor salva localmente no navegador (base estruturada para futura sincronização em `.txt` ou banco de dados).

## Arquivos do Pacote

- **`HUB_ADMIN.html` (Bancada Privada — fica apenas no seu PC):** Protegida por PIN (`1234`), permite cadastrar/editar os 3 slots de mídia, testar arquivos locais, reordenar itens e baixar o `radar_catalogo.json`.
- **`HUB_PUBLICO.html` (Vitrine Pública — sobe para o GitHub Pages):** Página limpa para visitação, consulta e interação social local. (Pode ser renomeada para `index.html` no repositório).
- **`radar_catalogo.json` (Base Oficial — sobe junto com o `HUB_PUBLICO.html`):** Catálogo JSON leve sem Base64.
