# BRUTE_MAN AI RADAR™ — Pacote Final v1.0

Arquitetura desacoplada, ultra-leve (Zero-Base64) e 100% independente da BRUTE_MAN TV™.

## Arquivos do Pacote

1. **`HUB_ADMIN.html` (Bancada Privada — Fica somente no seu PC)**
   - Protegido por PIN (padrão: `1234`).
   - Permite cadastrar ferramentas e estudos de caso (`⚡ Puxar Info`), colar capas (links diretos ou Google Drive), reordenar itens (`↑` / `↓`), fixar o destaque principal (`★`) e gerenciar o Cofre de Prompts.
   - Ao terminar as edições, clique em **`⬇ Baixar radar_catalogo.json`**.

2. **`HUB_PUBLICO.html` (Vitrine Pública — Sobe para o GitHub Pages)**
   - Interface limpa apenas para visitação e consulta (sem botões de cadastro, edição ou exclusão).
   - Possui os 3 modos de visualização responsivos (`☰ LISTA`, `▭ 2 COL · 16:9` e `⊞ 5 COL · 1:1`), temas `HUD MODE` e `TAAFT DARK`, busca rápida (`Ctrl + K`), cópia de prompts e compartilhamento por link direto.
   - *Dica:* Se o repositório do GitHub Pages for exclusivo deste portal, renomeie `HUB_PUBLICO.html` para **`index.html`**.

3. **`radar_catalogo.json` (Base Oficial — Sobe junto com o `HUB_PUBLICO.html`)**
   - Deve ficar na mesma pasta do `HUB_PUBLICO.html` (ou `index.html`) no GitHub Pages.
   - Sempre que atualizar sua lista no `HUB_ADMIN.html`, basta substituir este arquivo no repositório.
