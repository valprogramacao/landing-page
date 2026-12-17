# ☕ Vall&Coffe

Site estático sobre receitas de café, feito com **HTML** e **CSS** puros. Tem uma página inicial com destaque visual e páginas de receitas, novidades e ranking das mais bem avaliadas.

## 📄 Páginas

| Página | Arquivo | Conteúdo |
| --- | --- | --- |
| Home | [`index.html`](index.html) | Hero com galeria de imagens e as últimas receitas |
| Receitas | [`receitas.html`](receitas.html) | Todas as receitas, com ingredientes e avaliação |
| Novidades | [`novidades.html`](novidades.html) | Receitas novas, dicas e curiosidades |
| Melhor Avaliados | [`melhor-avaliados.html`](melhor-avaliados.html) | Ranking das receitas favoritas |

Todas as páginas compartilham o mesmo menu, rodapé e folha de estilo ([`style.css`](style.css)). Cada receita tem uma âncora própria (por exemplo `receitas.html#cappuccino`), usada pelos links das páginas de Novidades e Melhor Avaliados.

## 🗂️ Estrutura

```
landing-page/
├── index.html             # Home
├── receitas.html          # Lista completa de receitas
├── novidades.html         # Novidades e dicas
├── melhor-avaliados.html  # Ranking
├── style.css              # Estilos de todas as páginas
├── assets/                # Imagens e ícones
├── LICENSE
└── README.md
```

## 🚀 Como rodar

Não precisa instalar nada. Basta abrir o arquivo `index.html` no navegador.

Se preferir um servidor local (por exemplo, com a extensão **Live Server** do VS Code, ou com Python):

```bash
python -m http.server 8000
```

Depois acesse <http://localhost:8000>.

## 🎨 Tecnologias e design

- HTML5 semântico (`header`, `nav`, `main`, `section`, `article`, `footer`)
- CSS3 com Flexbox, Grid e `column-count` (galeria do hero)
- Layout responsivo com media query para telas de até 768px
- Fontes do Google Fonts: **Inter**, **Montserrat**, **Epilogue** e **Teko**

Paleta principal:

| Cor | Uso |
| --- | --- |
| `#1f1517` | Fundo |
| `#181012` | Fundo do hero e cabeçalhos |
| `#241a1c` | Cards |
| `#a45a49` | Destaques e botões |
| `#e7a80e` | Tags e links de ação |
| `#fff2e7` | Títulos |
| `#c7bab3` | Textos secundários |

## 👩‍💻 Autora

Feito com ❤️ por **Valdirene Bombini** · [GitHub](https://github.com/valprogramacao)

## 📝 Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
