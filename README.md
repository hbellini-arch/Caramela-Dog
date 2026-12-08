# Caramela — Doação Retro (GitHub Pages)

Site estático com visual retro para arrecadação de doações via Pix destinadas aos cuidados da cadela **Caramela**, incluindo página principal de campanha e página de Termos e Política de Doações Pix.

## Estrutura do Projeto

```text
caramela-doacao/
├── .github/workflows/deploy.yml  # Workflow automático para GitHub Pages
├── .gitignore
├── .nojekyll                     # Desativa processamento Jekyll no GitHub Pages
├── 404.html                      # Página de erro 404 no mesmo estilo retro
├── index.html                    # Página principal (Caramela — Doação Retro)
├── termos.html                   # Termos e Política de Doações Pix
├── package.json                  # Script opcional para preview local
├── server.js                     # Servidor HTTP local (zero dependências)
└── README.md
```

## Preview Local

Com Node.js instalado, execute dentro da pasta `caramela-doacao`:

```bash
npm start
```

Depois acesse `http://127.0.0.1:4173` no navegador.

## Como Publicar no GitHub Pages

1. Crie um novo repositório no GitHub (por exemplo, `caramela-doacao`).
2. Dentro da pasta `caramela-doacao`, conecte o repositório remoto e envie a branch `main`:

```bash
git remote add origin https://github.com/SEU_USUARIO/caramela-doacao.git
git branch -M main
git push -u origin main
```

3. No GitHub, acesse **Settings → Pages**:
   - Em **Build and deployment → Source**, selecione **GitHub Actions** (recomendado, usa `.github/workflows/deploy.yml`) ou **Deploy from a branch** (`main` / `/ (root)`).
4. Aguarde a publicação e acesse `https://SEU_USUARIO.github.io/caramela-doacao/`.
