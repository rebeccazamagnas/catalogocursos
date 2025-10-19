
# Catálogo de Cursos Gratuitos — GitHub Pages

Repositório: **rebeccazamagnas/catalogocursos**  
URL pública (após ativar o Pages): **https://rebeccazamagnas.github.io/catalogocursos/**

## 🚀 Publicar no GitHub Pages (GUI)

1. Acesse o repositório: `https://github.com/rebeccazamagnas/catalogocursos`.
2. Faça **Upload** de `index.html`, `README.md` e `.nojekyll` na **raiz** (caso ainda não estejam).
3. Vá em **Settings → Pages**.
4. Em **Build and deployment**, selecione **Source: Deploy from a branch**.
5. Em **Branch**, selecione **`main`** e **`/ (root)`**, depois clique em **Save**.
6. Abra: **https://rebeccazamagnas.github.io/catalogocursos/**

## 💻 Publicar via Git (CLI)

```bash
git init
git remote add origin https://github.com/rebeccazamagnas/catalogocursos.git
git checkout -b main
git add index.html README.md .nojekyll
git commit -m "Publica catálogo de cursos no GitHub Pages"
git push -u origin main
```

Depois, ative o Pages conforme os passos acima (Settings → Pages).

## 🛠️ Personalização

- **Editar cursos**: no `index.html`, procure pelo array `COURSES`.
- **Texto branco**: já habilitado para todo o site (fundo escuro).
- **Acessibilidade**: mantenha títulos semânticos e contraste.
- **Domínio customizado** (opcional): em **Settings → Pages**, adicione o domínio e crie um registro CNAME apontando para `rebeccazamagnas.github.io`.

---

Projeto de Extensão — Rebecca.
