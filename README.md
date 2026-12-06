<div align="center">

![Pré-visualização do Jordan Shoes](/img/image.png)

# 👟 Jordan Shoes

**Landing page de uma loja fictícia de tênis Air Jordan**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)
![Font Awesome](https://img.shields.io/badge/Font_Awesome-528DD7?logo=fontawesome&logoColor=white)

</div>

---

## 📖 Sobre o projeto

O **Jordan Shoes** é uma página de vitrine de e-commerce que apresenta uma seleção de tênis Air Jordan. A página tem um banner de frete grátis animado, uma seção hero com imagem de fundo e uma grade de produtos com nome, marca e preço.

O projeto foi criado para praticar HTML semântico, CSS (animações e responsividade) e o uso do Bootstrap.

## ✨ Funcionalidades

- Aviso de **frete grátis** com animação de entrada
- Seção hero com imagem de fundo e texto animado (`slidein`)
- Vitrine com **6 modelos** de Air Jordan 1 (nome, marca e preço)
- Efeito *hover* nos textos dos cards
- Layout **responsivo** com media queries para telas grandes, tablets e celulares

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| HTML5 | Estrutura da página |
| CSS3 | Estilo, animações e responsividade |
| [Bootstrap 5 (tema Sandstone)](https://bootswatch.com/sandstone/) | Grid e componentes (via CDN) |
| [Font Awesome 5](https://fontawesome.com/) | Ícones (via CDN) |

## 📁 Estrutura do projeto

```
projetoJordanShoes/
├── .vscode/
│   └── settings.json     # Porta do Live Server (5501)
├── css/
│   └── style.css         # Estilos, animações e media queries
├── html/
│   └── index.html        # Página principal
└── img/                  # Imagens dos tênis, hero e ícones
```

## 🚀 Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/claubercorrea/projetoJordanShoes.git
   ```
2. Abra a pasta no **VS Code**.
3. Com a extensão **Live Server**, abra a pasta raiz do projeto e inicie o servidor (porta `5501`).
4. Acesse `http://127.0.0.1:5501/html/index.html`.

> ⚠️ Os caminhos de CSS e imagens são absolutos (`/css/style.css`, `/img/...`). Por isso, o servidor precisa ser iniciado **na pasta raiz** do projeto. Abrir o `index.html` com duplo clique não carrega os estilos.

## 📱 Responsividade

| Largura da tela | Comportamento |
|---|---|
| ≥ 1281px | Desktop grande |
| 1025px – 1280px | Desktop |
| 769px – 1024px | Tablet |
| 481px – 768px | Tablet pequeno / celular grande |
| ≤ 480px | Celular |

## 🔮 Melhorias futuras

- [ ] Carrinho de compras
- [ ] Filtros por modelo e preço
- [ ] Página de detalhes do produto
- [ ] Usar caminhos relativos para publicar no GitHub Pages
- [ ] Corrigir `alt` das imagens para melhorar a acessibilidade

## 👨‍💻 Autor

**Clauber Correa**
Estudante de Ciência da Computação

[![GitHub](https://img.shields.io/badge/GitHub-claubercorrea-181717?logo=github)](https://github.com/claubercorrea)

---

<div align="center">

Projeto com fins educacionais. Jordan e Nike são marcas de seus respectivos proprietários.

</div>
