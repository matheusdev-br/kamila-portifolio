# Portfólio — Kamila Cristina

Site estático hospedado no **GitHub Pages** para apresentar projetos de design de embalagens em formato contínuo.

## Como adicionar uma nova apresentação

1. Crie uma pasta com as imagens `.jpg` em `assets/projetos/<nome-do-projeto>/`.
2. Abra `data/projects.json` e adicione um novo bloco com:
   - `slug` (identificador na URL)
   - `titulo`, `subtitulo`, `categoria`, `ano`, `skus`, `formatos`
   - `capa` (imagem exibida na página inicial)
   - `completo` (imagem vertical única, opcional)
   - `resumo` e `descricao` (textos curtos em PT-BR)
   - `paleta` (lista de `{ nome, hex }`)
   - `laminas` (lista ordenada das imagens JPG)
3. Faça commit e push na branch `main`. O GitHub Pages atualiza o site automaticamente.
