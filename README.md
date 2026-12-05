# **Victor Queiroz Bazarim** · Portfólio de Análise de Dados

Site de portfólio pessoal que apresenta minha atuação em **análise de dados, BI e automação de processos**: dashboards publicados em Power BI, uma análise exploratória de dados, automações em Python e os certificados que conquistei.

O site é **estático** (HTML, CSS e JavaScript puros, sem frameworks e sem etapa de build) e é publicado no **GitHub Pages**.

## Páginas

| Página | Conteúdo |
| --- | --- |
| `index.html` | Início, competências com evidências, projetos com filtros (o Dashboard de Gestão de Vendas é o card principal, com prévia "Por loja"/"Por pagamento"; o selo do Bazarim Score, no topo da seção, conta sozinho os projetos e certificados publicados), certificados de dados, sobre mim com a trajetória profissional (traço de circuito que acompanha a rolagem), perguntas rápidas ao robô e contato sem formulário |
| `projeto1.html` | Todos os projetos com problema, dados, ferramentas e resultado (filtro também pela URL, ex.: `projeto1.html?filtro=powerbi`) |
| `dashboard.html` | Os 3 dashboards do Power BI, com os indicadores de cada um; o relatório carrega só quando o visitante pede (o robô acende o visor e aponta para um minigráfico enquanto o Power BI carrega) |
| `certificados.html` | 14 certificados com filtro por área, ampliação e download do PDF (o robô fecha uma gaveta e acena ao abrir a página e carimba uma folha a cada download) |
| `datalhes-projetoanalise.html` | Estudo de caso: análise exploratória de 5.570 municípios |
| `detalhes-projeto.html` | Estudo de caso: robô de automação (PyAutoGUI + Pandas), com a simulação "Testar com um exemplo" (dados fictícios) |
| `detalhes-projetocert.html` | Estudo de caso: junção de PDFs (PyPDF2) |
| `Chat.html` | Estudo de caso: chat em tempo real (Flet) |
| `cases.html` | Case da Dexco: o fluxo de contratos por e-mail e Smartsheet substituído por aceite digital via WhatsApp (ElevaSign). Antes × depois alternável, linha do tempo, base jurídica e depoimento com link para o post original, mais perguntas rápidas ao robô sobre o case. Quando houver um segundo case, esta página vira a lista e o da Dexco passa para `case-dexco.html` |
| `bazarim-score.html` | Endereço antigo do Bazarim Score: redireciona para a seção Projetos da página inicial |
| `projeto2.html`, `projeto3.html`, `webdevelopment.html`, `backend.html` | Páginas antigas: só redirecionam para `projeto1.html` (podem ser apagadas) |

## Estrutura de pastas

```text
/
├── index.html e demais páginas .html
├── favicon.svg
├── css/style.css      → todo o visual (cores e tamanhos ficam no topo, em :root)
├── js/script.js       → todo o comportamento (menu, filtros, ampliação, perguntas ao robô…)
├── img/               → foto, capas dos projetos, recortes do dashboard de vendas (dashboard-vendas-*.webp) e certificados
├── pdfs/              → currículo e certificados em PDF
├── videos/            → vídeos de funcionamento dos projetos
└── scripts/           → scripts dos projetos em Python
```

Todos os caminhos são **relativos** (sem `/` no início), então o site funciona tanto em `usuario.github.io` quanto em `usuario.github.io/nome-do-repositorio/`.

## Tecnologias

- **HTML5** semântico, com navegação por teclado e textos alternativos
- **CSS3**: layout responsivo com Grid e Flexbox, variáveis CSS, foco visível e respeito a "reduzir movimento"
- **JavaScript** puro, sem bibliotecas
- **Google Fonts** (Poppins)
- **Ícones SVG** embutidos no HTML, no estilo [Feather Icons](https://feathericons.com) (licença MIT), sem fonte de ícones externa
- **Power BI** (publicar na web) para os dashboards

## Como atualizar

**Novo projeto:** copie um `<li class="project-card">` em `index.html` e um `<li class="case-row">` em `projeto1.html`. Em `data-tags`, use as palavras dos filtros (`analise`, `powerbi`, `python`, `automacao`); as contagens dos filtros se atualizam sozinhas. Para a página de detalhes, copie `detalhes-projeto.html` como modelo.

**Novo certificado:** copie um `<li class="cert-card">` em `certificados.html`, troque título, imagem e PDF e escolha a área em `data-tags` (`dados`, `programacao`, `gestao` ou `redes`). Se for de dados, inclua também na lista da seção "Certificados" do `index.html` e ajuste o número total no texto.

**Cores e fontes:** altere as variáveis no início de `css/style.css`. A regra de cores do site:

- tema escuro todo em preto: fundo `--c-bg` (#050505), cards `--c-surface` (#141414) e texto `--c-text` (#F4F2EE); no tema claro, o destaque é azul-petróleo (#0A6B82);
- dourado fosco `--c-gold` (#C8A76A) só em detalhes: moldura do retrato, marcadores de seção e carimbo do robô;
- ciano `--c-accent` (#00D9F5) só no que responde à pessoa: botões, links, controles ativos e gráficos que mudam com a interação.

**Prévia do dashboard de vendas:** os recortes `img/dashboard-vendas-loja-*.webp`, `img/dashboard-vendas-pagamento-*.webp` e `img/dashboard-vendas-painel-*.webp` vêm de `img/Primeiro Dash_page-0001.jpg`. Nessa imagem o filtro de produto "Bolsa" está selecionado, por isso os valores do card (R$ 12,9 mi, Matriz R$ 5,4 mi, cartão de crédito 61,39%) indicam esse filtro; sem filtro, as vendas somam R$ 40,1 mi. Se o painel mudar, gere novos recortes com os mesmos nomes e atualize os valores do texto.

**Robô:** é um SVG desenhado no próprio HTML (sem imagens nem bibliotecas). As animações ficam em `css/style.css` (seção "Robô das páginas internas") e só acontecem ao abrir a página de certificados ou depois de um clique; com "reduzir movimento" ativo, a mudança aparece sem animação. O download de "Baixar PDF" é o do próprio link: a animação não bloqueia nada.

## Testar localmente

Abra a pasta no VS Code e use a extensão **Live Server**, ou rode na pasta do projeto:

```bash
python -m http.server 8000
```

e acesse `http://localhost:8000`.

## Publicar no GitHub Pages

1. Envie as alterações para o repositório (`git add .`, `git commit -m "..."`, `git push`), ou use **Add file → Upload files** no site do GitHub.
2. Em **Settings → Pages**, a fonte deve continuar como a branch principal (pasta `/root`).
3. Aguarde alguns minutos e atualize o site com **Ctrl + F5** para não ver a versão em cache.

Atenção: o GitHub Pages diferencia **maiúsculas de minúsculas** e acentos nos nomes dos arquivos (`Chat.html` ≠ `chat.html`).

## Contato e telefone

O contato não tem formulário: são cartões com e-mail (com botão de copiar), LinkedIn e currículo. Para mostrar o WhatsApp, preencha `PHONE` em `build/common.py` (só dígitos, com DDI e DDD) e gere as páginas de novo; ou copie um `<li class="contact-card">` em `index.html` e use o link `https://wa.me/55DDDNUMERO`.

## Perguntas ao robô

As respostas ficam escritas no próprio HTML (`index.html` e `cases.html`), dentro de `<div class="ask__a">`. Não há IA nem chamada externa: para mudar uma resposta, edite o texto ali (e a tradução em `js/i18n-en.js`).

## Segurança

- Sem chaves, senhas ou serviços externos no código; o único JavaScript é o do próprio site.
- Cada página tem uma **Content-Security-Policy** em `<meta>`: só carrega scripts do próprio site (mais o script de tema, liberado pelo hash), fontes do Google Fonts e os painéis do Power BI. Se adicionar um serviço externo novo, inclua o domínio dele nessa política (`build/common.py`, constante `CSP`).
- `referrer` limitado e todos os links externos com `rel="noopener noreferrer"`.
- No GitHub, deixe ativado **Settings → Pages → Enforce HTTPS**.
