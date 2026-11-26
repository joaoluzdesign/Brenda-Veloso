# Brenda Veloso · Links

Página de links (link na bio) da [@brendaveloso12](https://instagram.com/brendaveloso12), no formato bento box, com a identidade visual da [landing do mídia kit](https://brendaveloso.vercel.app). Substitui o Linktree.

É HTML + CSS + JS puro, sem build, sem dependências. Funciona direto no GitHub Pages.

## Estrutura

```
.
├── index.html     # a página inteira (HTML, CSS e JS num arquivo só)
├── assets/        # imagens usadas na página
├── .nojekyll      # diz ao GitHub Pages para servir os arquivos como estão
├── .gitignore
└── README.md
```

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo `brenda-links`) e envie **o conteúdo desta pasta** para a raiz dele.
   - Pelo site: **Add file → Upload files**, arraste `index.html`, `.nojekyll`, `.gitignore`, `README.md` e a pasta `assets`.
   - Ou pelo terminal, dentro da pasta:
     ```powershell
     git init
     git add .
     git commit -m "Página de links"
     git branch -M main
     git remote add origin https://github.com/SEU-USUARIO/brenda-links.git
     git push -u origin main
     ```
2. No repositório: **Settings → Pages → Build and deployment**.
3. Em **Source**, escolha **Deploy from a branch**; em **Branch**, `main` e `/ (root)`; clique em **Save**.
4. Em cerca de um minuto a página fica em `https://SEU-USUARIO.github.io/brenda-links/`.

Os caminhos das imagens são relativos (`assets/...`), então funciona tanto em `usuario.github.io/repo/` quanto em domínio próprio (**Settings → Pages → Custom domain**).

## Editar

Tudo está em `index.html`.

- **Trocar um link:** procure o endereço antigo (Ctrl+F) e troque o `href`.
- **Cupom de parceiro:** cada card tem `data-code="..."` no botão (é o que é copiado) e o mesmo texto escrito dentro do botão.
- **Cores e fontes:** variáveis no começo do `<style>` (`:root`), as mesmas da landing.
- **Trocar uma imagem:** substitua o arquivo em `assets/` mantendo o nome, ou ajuste o `src` no HTML.

## Observações

- As fotos e recortes da Brenda (hero, câmera, microfone, passaporte, chave, vestido vinho, perfume) são carregados de `https://brendaveloso.vercel.app/m/`. Se a landing mudar esses arquivos de lugar, esses cards ficam sem imagem.
- As fontes (Anton, Geist e Instrument Serif) vêm do Google Fonts.
- A imagem de pré-visualização (WhatsApp, Instagram, etc.) é a `og.jpg` da landing. Para ter uma própria, coloque um arquivo 1200×630 em `assets/` e aponte `og:image` para a URL pública dele.
- O link da loja Bêvê tem `?preview_theme_installation_id=14565143`, parâmetro de pré-visualização de tema da Nuvemshop. Foi mantido igual ao do Linktree, mas provavelmente pode ser removido.
