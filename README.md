# Currículo Vitor

Site pessoal de currículo de **Vítor da Cunha Pereira** — Engenheiro de Controle e Automação com foco em Dados & Python. Feito para reunir formação, projetos e contato num único lugar fácil de compartilhar com recrutadores.

🔗 **Site no ar:** [vitor-cunha-pereira.netlify.app](https://vitor-cunha-pereira.netlify.app/)

---

## Sobre

Página única (single page) com:

- **Início** — apresentação, botão de download do currículo em PDF e esteira animada com as tecnologias
- **Formação & Experiência** — linha do tempo com graduação, TCC e estágio
- **Projetos** — cards com descrição, tecnologias usadas e link para o repositório no GitHub
- **Habilidades** — organizadas por categoria (Dados, Engenharia, Ferramentas, Idiomas)
- **Cursos & Certificações** — lista ordenada automaticamente por ano
- **Contato** — e-mail, WhatsApp, LinkedIn e GitHub

Inclui menu lateral fixo com ícones, alternância entre modo claro/escuro e animações leves ao rolar a página.

## Tecnologias

Site estático, sem frameworks nem build — só abrir e funciona:

- HTML5 + CSS3 (variáveis CSS para os temas claro/escuro)
- JavaScript puro (vanilla) para renderizar cursos, esteira de tecnologias, tema e navegação
- Fontes via Google Fonts (Sora + Inter + IBM Plex Mono)
- Ícones de tecnologia via [Simple Icons](https://simpleicons.org/)

## Estrutura

```
.
├── index.html                     # site completo (HTML + CSS + JS em um único arquivo)
├── curriculo-vitor-pereira.pdf    # currículo para download
└── README.md
```

## Como atualizar o conteúdo

Não é preciso saber programar para manter o site atualizado. Dentro de `index.html`, na tag `<script>`, existem listas comentadas e fáceis de editar:

**Adicionar um curso** — edite o array `cursos`:
```js
{ titulo: "Nome do curso", instituicao: "Instituição", carga: "10h", ano: 2026 },
```
A lista se reordena sozinha, sempre do ano mais recente para o mais antigo.

**Adicionar um projeto** — duplique um bloco `<div class="pcard">...</div>` na seção `#projetos` e ajuste o texto, as tecnologias e o link do repositório.

**Adicionar uma etapa de formação/experiência** — duplique um bloco `<div class="tl-item">...</div>` na seção `#formacao`.

**Tecnologias da esteira animada do topo** — edite o array `stackMarquee`.

Depois de editar, é só salvar o arquivo e subir a nova versão (upload no GitHub ou arrastar de novo no Netlify).

## Hospedagem

O site é hospedado gratuitamente e pode ser publicado em qualquer serviço de arquivos estáticos, como [Netlify](https://netlify.com) ou [GitHub Pages](https://pages.github.com/) — basta subir o `index.html` e o PDF juntos, sem necessidade de build ou servidor.

## Contato

- E-mail: [vitorcunhapereira27@gmail.com](mailto:vitorcunhapereira27@gmail.com)
- LinkedIn: [linkedin.com/in/vítor-da-cunha-pereira](https://www.linkedin.com/in/vítor-da-cunha-pereira-0a8169248)
- GitHub: [github.com/vitorcunhap](https://github.com/vitorcunhap)
