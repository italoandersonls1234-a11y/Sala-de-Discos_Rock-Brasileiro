# Guia de Upload para GitHub

## Método 1: Via GitHub Desktop (Mais Fácil)

1. **Instale o GitHub Desktop**
   - Baixe em: https://desktop.github.com/
   - Instale e faça login com sua conta do GitHub

2. **Clone o repositório**
   - Crie um novo repositório no GitHub (https://github.com/new)
   - Nome: `rock-brasileiro` (ou o nome que preferir)
   - Marque "Public" ou "Private" conforme preferir
   - Clique em "Create repository"
   - Copie a URL do repositório

3. **No GitHub Desktop**
   - Clique em "Clone a repository from the Internet"
   - Cole a URL do repositório
   - Escolha onde salvar no seu computador
   - Clique em "Clone"

4. **Copie os arquivos do projeto**
   - Copie TODOS os arquivos da pasta `output/` para a pasta do repositório clonado
   - Inclua: `index.html`, `README.md`, `.gitignore` e a pasta `albums/`

5. **Faça commit e push**
   - No GitHub Desktop, você verá as mudanças
   - Digite uma mensagem como "Projeto inicial"
   - Clique em "Commit to main"
   - Clique em "Push origin"

## Método 2: Via Terminal/Git Bash

```bash
# 1. Crie um repositório no GitHub (https://github.com/new)
# Nome: rock-brasileiro

# 2. Clone o repositório
git clone https://github.com/SEU-USUARIO/rock-brasileiro.git
cd rock-brasileiro

# 3. Copie os arquivos do projeto para esta pasta
# (copie index.html, README.md, .gitignore e a pasta albums/)

# 4. Adicione os arquivos
git add .

# 5. Faça commit
git commit -m "Projeto inicial - Rock Brasileiro"

# 6. Envie para o GitHub
git push origin main
```

## Método 3: Upload Direto no GitHub (Sem Git)

1. Crie um novo repositório em https://github.com/new
2. Nome: `rock-brasileiro`
3. Marque "Add a README file"
4. Clique em "Create repository"
5. Na página do repositório, clique em "Add file" > "Upload files"
6. Arraste os arquivos da pasta `output/`:
   - `index.html`
   - `README.md` (substitua o existente)
   - `.gitignore`
   - Toda a pasta `albums/` (arraste os 19 arquivos de imagem)
7. Clique em "Commit changes"

## Verificar se Funcionou

Após o upload, seu repositório deve ter esta estrutura:

```
rock-brasileiro/
├── README.md
├── .gitignore
├── index.html
└── albums/
    ├── bg-store.jpg
    ├── image1.jpg
    ├── image2.jpg
    └── ... (19 arquivos no total)
```

## Visualizar o Site no GitHub Pages (Opcional)

Para publicar o site online gratuitamente:

1. Vá para o repositório no GitHub
2. Clique em "Settings" (Configurações)
3. No menu lateral, clique em "Pages"
4. Em "Source", selecione "Deploy from a branch"
5. Selecione "main" e "/ (root)"
6. Clique em "Save"
7. Aguarde alguns minutos
8. Seu site estará disponível em: `https://SEU-USUARIO.github.io/rock-brasileiro/`

## Problemas Comuns

**Problema: "Failed to push"**
- Solução: Faça `git pull` primeiro e depois `git push`

**Problema: Imagens não aparecem**
- Solução: Verifique se a pasta `albums/` foi enviada corretamente
- Verifique se os caminhos no HTML estão corretos: `albums/image1.jpg`

**Problema: Arquivos muito grandes**
- O total é 7.2MB, bem dentro do limite do GitHub (100MB)
- Se ainda assim tiver problemas, considere usar Git LFS

## Dicas

- Mantenha o README.md atualizado
- Use commits descritivos
- Não envie arquivos temporários ou desnecessários
- O .gitignore já está configurado corretamente

---

**Precisa de ajuda?** 
- Documentação do Git: https://git-scm.com/doc
- Suporte do GitHub: https://support.github.com/
