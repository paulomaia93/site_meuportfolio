# Portfólio Profissional — Paulo Estevão Freitas Maia

Portfólio pessoal responsivo que apresenta minha trajetória profissional, competências, formação, certificações e projetos. O site reúne projetos de dados, automação, desenvolvimento web, operações e gestão em uma única experiência de navegação.

A interface usa fundo escuro, tons de roxo e lavanda, tipografia clara e ilustrações próprias para manter uma identidade visual consistente entre as seções.

## Acessar

[paulomaia93.github.io/site_meuportfolio](https://paulomaia93.github.io/site_meuportfolio/)

## Conteúdo do site

- **Home:** apresentação e acesso às principais seções.
- **Sobre:** resumo profissional e contexto da minha atuação.
- **Perfil:** experiências, formações, certificados e competências.
- **Projetos:** projetos com filtros, cartões, galerias e informações técnicas.
- **Contato:** canais profissionais e formulário de mensagem.

### Competências

A visão geral organiza nove categorias em cards com ícones e acesso a detalhes:

1. Ferramentas e tecnologias
2. Dados e integração
3. Business Intelligence e análise
4. Inteligência artificial e automação
5. Sistemas e integrações
6. Negócios e projetos
7. Qualidade e melhoria contínua
8. Operações, logística e supply chain
9. Relacionamento e liderança

A categoria de ferramentas reúne recursos de dados e BI, desenvolvimento, produtividade e inteligência artificial. Cada categoria abre uma janela com contexto, conhecimentos e aplicações.

### Projetos

Os seis primeiros destaques são **Benchmarking Regional de Clientes**, **Destinação de Materiais Obsoletos**, **Gerenciador de Tarefas**, **Gestão Empresarial no ChatGPT**, **Site Institucional** e **Meu Portfólio Profissional**.

A lista também inclui **Controle Administrativo e Orçamentário**, **Análise Financeira**, **Estoque e Suprimentos**, **Desempenho do Emprego Formal (CAGED)** e **Gestão e Análise de Vagas**. Os cartões podem ser filtrados por tipo de solução, área e tecnologia. Os detalhes apresentam o contexto, objetivos, execução e resultados de cada projeto, conforme o material disponível.

O projeto de benchmarking possui capturas técnicas e uma arquitetura em SVG. O repositório público correspondente contém exemplos demonstrativos; seus dados de amostra são fictícios.

## Como funciona

O site é implementado em uma página HTML, com CSS e JavaScript no próprio arquivo. O JavaScript controla o menu para celular, as abas do perfil, os filtros dos projetos, a expansão da lista, as galerias, as janelas de detalhes e o envio do formulário.

A página usa Tailwind CSS via CDN, Font Awesome 6.4.0 e as fontes Inter e Hanken Grotesk do Google Fonts. Portanto, a conexão à internet é necessária para carregar esses recursos externos.

O formulário usa Formspree e está configurado no HTML. Antes de reutilizar este código em outro portfólio, substitua e valide o endpoint e os dados de contato.

## Executar localmente

Como o projeto é estático, pode ser aberto diretamente pelo arquivo `index.html`. Para testar por um servidor local com Python, execute na pasta do projeto:

```bash
python -m http.server 8000
```

Depois, acesse [http://localhost:8000](http://localhost:8000).

## Publicação

O código-fonte está neste repositório e o endereço público usa GitHub Pages. Os commits e a publicação são feitos manualmente; alterações locais só aparecem no site após serem enviadas ao GitHub e publicadas pelo Pages.

## Estrutura

```text
site_meuportfolio/
├── index.html
├── README.md
└── imagens/
    ├── certificados/
    ├── competencias/
    ├── ferramentas/
    ├── formacao/
    └── projetos/
        └── <pasta-do-projeto>/
```

- `index.html`: conteúdo, estilos e comportamento do site.
- `imagens/certificados/`: certificados e reconhecimentos exibidos no Perfil.
- `imagens/competencias/`: ícones SVG e documentação da arte das competências.
- `imagens/ferramentas/`: ícones usados na categoria de ferramentas.
- `imagens/formacao/`: imagens de apoio à formação.
- `imagens/projetos/`: capas e imagens das galerias, separadas por projeto.

Algumas pastas de projetos mantêm materiais arquivados que não aparecem nos cartões ativos. Consulte as referências em `index.html` antes de remover ou renomear imagens.

## Tecnologias

- HTML5, CSS e JavaScript
- Tailwind CSS via CDN
- Font Awesome 6.4.0
- Google Fonts: Inter e Hanken Grotesk
- Formspree para o formulário de contato
- GitHub Pages para hospedagem estática
