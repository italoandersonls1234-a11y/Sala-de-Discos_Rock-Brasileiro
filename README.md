# Rock Brasileiro - Uma História Visual

Uma experiência web imersiva que conta a história do rock brasileiro através das capas dos álbuns mais influentes de cada década.

## 📀 Sobre o Projeto

Este site foi desenvolvido como uma homenagem à história do rock brasileiro, apresentando 17 álbuns icônicos que marcaram diferentes épocas do gênero no país. A experiência inclui:

- **Tela de boas-vindas** com introdução contextual
- **Sala de Discos** imersiva com som ambiente de loja
- **17 capas de álbuns** ordenadas cronologicamente (1959-2005)
- **Player Spotify** embutido com músicas representativas
- **Informações detalhadas** sobre cada álbum
- **Referências bibliográficas** para cada disco
- **Som ambiente** opcional (ativado por padrão)

## 🎵 Álbuns Incluídos

### Anos 50 — Herança e Pioneirismo
- Estúpido Cupido (1959) - Celly Campelo
- É Proibido Fumar (1964) - Roberto Carlos
- Em Ritmo de Aventura (1967) - Roberto Carlos
- Ronnie Von (1969) - Ronnie Von

### Anos 70 — Psicodelia, ditadura e poesia
- A Divina Comédia ou Ando Meio Desligado (1970) - Os Mutantes
- Secos e Molhados (1973) - Secos e Molhados
- Krig-ha, Bandolo! (1973) - Raul Seixas
- Fruto Proibido (1975) - Rita Lee e Tutti Frutti

### Anos 80 — O estouro do Rock Nacional
- Legião Urbana (1985) - Legião Urbana
- Cabeça Dinossauro (1986) - Titãs

### Anos 90 — Peso, mistura regional e humor
- O Papa é Pop (1990) - Engenheiros do Hawaii
- Da Lama ao Caos (1994) - Chico Science & Nação Zumbi
- Holy Land (1996) - Angra
- Roots (1996) - Sepultura
- Transpiração Continuada Prolongada (1997) - Charlie Brown Jr.

### Anos 2000 — Rock alternativo moderno
- Admirável Chip Novo (2003) - Pitty
- Um Minuto para o Fim do Mundo (2005) - CPM22

## 🚀 Como Usar

### Visualização Local

1. Clone o repositório:
```bash
git clone https://github.com/SEU-USUARIO/NOME-DO-REPO.git
cd NOME-DO-REPO
```

2. Abra o arquivo `index.html` no navegador:
```bash
# No Linux/Mac
open index.html

# No Windows
start index.html

# Ou simplesmente arraste o arquivo para o navegador
```

### Servidor Local (opcional)

Se preferir usar um servidor local:

```bash
# Python 3
python -m http.server 8000

# Node.js (com npx)
npx serve .

# PHP
php -S localhost:8000
```

Depois acesse: `http://localhost:8000`

## 📁 Estrutura do Projeto

```
.
├── index.html          # Página principal do site
├── albums/             # Pasta com as imagens das capas
│   ├── bg-store.jpg    # Imagem de fundo da loja
│   ├── image1.jpg      # Capa 1
│   ├── image2.jpg      # Capa 2
│   └── ...             # Demais capas
├── .gitignore          # Arquivos ignorados pelo Git
└── README.md           # Este arquivo
```

## 🎨 Características Técnicas

- **Design responsivo** adaptado para diferentes tamanhos de tela
- **Animações CSS** suaves para hover e transições
- **Web Audio API** para som ambiente procedural
- **Spotify Embed** para reprodução das músicas
- **Sem dependências externas** - HTML, CSS e JavaScript puros
- **Fontes do Google** (Playfair Display, Inter, Special Elite)

## 🎮 Interatividade

- **Arrastar** para navegar pelos discos
- **Setas laterais** para scroll
- **Teclado** (← →) para navegar entre álbuns
- **Clique** em um disco para ver detalhes
- **Toggle de som** no canto superior direito
- **Referências** acessíveis em cada álbum

## 👥 Produção

Projeto produzido por:
- **Gabriel de Sousa**
- **Ítalo Anderson**

## 🤖 Uso de Inteligência Artificial

Este site foi criado com o auxílio de Inteligência Artificial, utilizada tanto na concepção e desenvolvimento do design e código, quanto na curadoria e seleção dos discos apresentados. A IA atuou como ferramenta de apoio na organização do acervo e na construção da experiência interativa, sempre sob orientação e conteúdo fornecidos pelos produtores.

## 📄 Licença

Este projeto é de uso educacional. Todas as capas de álbuns e músicas pertencem aos seus respectivos detentores de direitos autorais.

## 🔗 Tecnologias Utilizadas

- HTML5
- CSS3 (com animações e transições)
- JavaScript (Vanilla)
- Spotify Web API (embed)
- Web Audio API

---

**Aproveite a viagem pela história do rock brasileiro!** 🎸
