[Repo Size](https://img.shields.io/github/repo-size/Domisnnet/GitHub-Stats-Python?style=flat&label=REPO%20SIZE&labelColor=2d333b&color=0969da)
[Stars](https://img.shields.io/github/stars/Domisnnet/GitHub-Stats-Python?style=flat&label=STARS&labelColor=2d333b&color=0969da)
[Last Commit](https://img.shields.io/github/last-commit/Domisnnet/GitHub-Stats-Python?style=flat&label=LAST%20COMMIT&labelColor=2d333b&color=2ea44f)
[Version](https://img.shields.io/github/package-json/v/Domisnnet/GitHub-Stats-Python?style=flat&label=VERSION&labelColor=2d333b&color=0969da&logo=python&logoColor=white)

<h2 id="sobre-o-projeto">1. 🧠 GitHub Stats - Gerador de Estatísticas 📊</h2>

[Status do Deploy](https://img.shields.io/badge/Status-Online-brightgreen?style=flat&logo=firebase&logoColor=white)
[Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
[Cloud Functions](https://img.shields.io/badge/Cloud_Functions-4285F4?style=flat-square&logo=google-cloud&logoColor=white)
[Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
[Licença MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)

<p align="center">
  <strong>Dashboard Dinâmico</strong><br>
  <img src="https://us-central1-github-stats-68157678-42e04.cloudfunctions.net/statsSvg?username=Domisnnet&theme=tokyonight" alt="Dashboard Animado" width="100%" />
</p>

<p align="center">
  <em>Crie e exiba um dashboard dinâmico e automatizado com suas estatísticas reais do GitHub.</em>
</p>


> Bem-vindo ao Repositório Oficial do **GitHub Stats**! Uma aplicação web em `Python` + `Cloud Functions` que cria uma imagem `SVG` com as estatísticas de um desenvolvedor. A aplicação consome os dados diretamente da `API do GitHub` e os renderiza em um card customizável. Ideal para aprender `Python` + `Serverless` + `API do GitHub` na prática.


---

<h2>📚 Tabela de Conteúdo:</h2>

| 💻 O Projeto | 🛠 Técnico | 🤝 Comunidade |
| :-----------: | :-------: | :------------: |
| [[1. Sobre](https://img.shields.io/badge/1%20-%20Sobre-4CAF50)](#sobre-o-projeto) | [[5. Destaques](https://img.shields.io/badge/5%20-%20Destaques-607D8B)](#destaques-tecnicos) | [[9. Código](https://img.shields.io/badge/9%20-%20Código-795548)](#codigo-fonte) |
| [[2. Techs](https://img.shields.io/badge/2%20-%20Techs-2196F3)](#tecnologias-utilizadas) | [[6. Como Funciona](https://img.shields.io/badge/6%20-%20Como%20Funciona-009688)](#como-funciona) | [[10. Créditos](https://img.shields.io/badge/10%20-%20Créditos-607D8B)](#creditos) |
| [[3. Acessar](https://img.shields.io/badge/3%20-%20Acessar-FF9800)](#como-acessar) | [[7. Contribuir](https://img.shields.io/badge/7%20-%20Contribuir-3F51B5)](#como-contribuir) | [[11. Licença](https://img.shields.io/badge/11%20-%20Licença-E91E63)](#licenca) |
| [[4. Funcionalidades](https://img.shields.io/badge/4%20-%20Funcionalidades-9C27B0)](#funcionalidades) | [[8. FAQ](https://img.shields.io/badge/8%20-%20FAQ-FFC107)](#faq) | [[12. Perfil](https://img.shields.io/badge/12%20-%20Perfil-212121)](#perfil-do-github) |


---

<h2 id="tecnologias-utilizadas">2. ⚙ Tecnologias Utilizadas:</h2>

| Camada | Tecnologias | Descrição |
| :----- | :---------- | :-------- |
| **Linguagem** | [Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) | Backend serverless, lógica e geração do SVG |
| **Backend** | [Cloud Functions](https://img.shields.io/badge/Cloud_Functions-4285F4?style=flat-square&logo=google-cloud&logoColor=white) | Função serverless que gera o SVG sob demanda |
| **Frontend** | [HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) [CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&labelColor=2d333b&logo=css3&logoColor=white) [JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&labelColor=2d333b&logo=javascript&logoColor=black) | Interface responsiva e manipulação de DOM |
| **Hosting** | [Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black) | Hospedagem rápida e segura |


---

<h2 id="como-acessar">3. 🚀 Como Acessar:</h2>

> Clique no botão abaixo para acessar o Dashboard agora mesmo:

<div align="left">
  <a href="https://github-stats-68157678-42e04.web.app/" target="_blank">
    <img src="public/assets/botao.webp" height="70" alt="Botão Acessar Dashboard" />
  </a>
</div>

---

<h2 id="funcionalidades">4. 🧩 Funcionalidades Principais:</h2>

<h3>As principais Funcionalidades desse Projeto:</h3>

| Funcionalidade | Descrição |
| :------------- | :-------- |
| 👤 **Card por Usuário** | Digite o nome de usuário do GitHub e gere o card |
| 🎨 **Temas Visuais** | Escolha um dos temas visuais disponíveis |
| ⚡ **SVG Dinâmico** | Imagem gerada sob demanda, com dados mais recentes da API |
| 🔒 **Só Repositórios Públicos** | Sem token do usuário, sem acesso a repositórios privados |
| 🛠 **Cache** | Evita consultas repetitivas e respeita o Rate Limit da API |
| 📋 **Pronto pro README** | Copie o link da imagem e use no seu `README.md` |


---

<h2 id="destaques-tecnicos">5. 💻 Destaques Técnicos:</h2>

<h3> ⚡ SVG Gerado sob Demanda — `Cloud Functions`:</h3>

> Cada vez que o card é solicitado, a `Cloud Function` busca os dados mais recentes diretamente da `API do GitHub` e renderiza o `SVG`. Sem imagem estática, sem atualização manual.

<h3> 🔐 Segurança sem Token do Usuário:</h3>

> O projeto não pede token do usuário e não acessa repositórios privados. Só dados públicos são contabilizados. O `.gitignore` bloqueia qualquer arquivo de credencial de ir para o Repositório.

<h3> 🚀 Cache + Rate Limit:</h3>

> Para garantir a disponibilidade e respeitar os limites da `API do GitHub` (Rate Limit), o projeto usa sistema de cache para evitar consultas repetitivas desnecessárias. Se o card não carregar, pode ser pico de tráfego — aguarde alguns instantes e tente novamente.

---

<h2 id="como-funciona">6. ⚡ Como Funciona por Dentro:</h2>

<h3>Fluxo de uma geração de card:</h3>

| Passo | O que acontece |
| :----: | :------------- |
| **01** | Usuário abre a aplicação e informa o usuário do GitHub |
| **02** | Usuário escolhe um tema visual |
| **03** | Frontend chama a `Cloud Function` (`statsSvg`) com `username` + `theme` |
| **04** | `Python` busca os dados públicos na `API do GitHub` |
| **05** | Backend renderiza o `SVG` e devolve a imagem, com cache |

> Sem token. Sem repositório privado. Sem imagem estática. É requisição + API + render + cache.

<h3>Por que `Cloud Functions` e não servidor fixo?</h3>

> A `Cloud Function` só roda quando alguém pede um card. Com servidor fixo, o custo e a manutenção seriam maiores para uma função que só gera imagem sob demanda.

---

<h2 id="como-contribuir">7. 🤝 Como Contribuir:</h2>

> Deseja melhorar o design ou adicionar um novo recurso ❓. Siga o Fluxo Oficial:

| Fase   | Ação     | Link / Comando |
| :----: | :------- | :------------- |
| **01** | **Fork** | [[Fork](https://img.shields.io/badge/-Fazer%20Fork-blue?style=flat-square&logo=github)](https://github.com/Domisnnet/GitHub-Stats-Python/fork) |
| **02** | **Branch** | `git checkout -b feature/nova-melhoria` |
| **03** | **Commit** | `git commit -m 'feat: add nova funcionalidade'` |
| **04** | **Push** | `git push origin feature/nova-melhoria` |
| **05** | **PR** | [[Abrir PR](https://img.shields.io/badge/-Abrir%20PR-green?style=flat-square&logo=git)](https://github.com/Domisnnet/GitHub-Stats-Python/compare) |

<h3>🐛 Encontrou um problema ❓</h3>

> Se algo não estiver funcionando como esperado, não hesite em abrir um Chamado:

[[Issues Abertas](https://img.shields.io/github/issues/Domisnnet/GitHub-Stats-Python?style=flat-square&color=red&logo=github)](https://github.com/Domisnnet/GitHub-Stats-Python/issues)
[[Report Bug](https://img.shields.io/badge/Reportar-Erro-critical?style=flat-square&logo=github)](https://github.com/Domisnnet/GitHub-Stats-Python/issues/new)


---

<h2 id="faq">8. 🧠 Perguntas Frequentes:</h2>

<details>
<summary><strong>As estatísticas são atualizadas em tempo real? ❓</strong></summary>
<p>
  🔄<strong>Resposta:</strong> Sim! A imagem é gerada dinamicamente via Cloud Functions. Cada vez que o card é solicitado, nosso backend busca os dados mais recentes diretamente da API do GitHub.
</p>
</details>

<details>
<summary><strong>O dashboard mostra dados de repositórios privados? ❓</strong></summary>
<p>
  🚫<strong>Resposta:</strong> Não. Por questões de segurança e limitações da API pública (e para evitar a necessidade de Tokens de Acesso do usuário), apenas dados de repositórios públicos são contabilizados.
</p>
</details>

<details>
<summary><strong>Posso utilizar o card no meu perfil do GitHub? ❓</strong></summary>
<p>
  ✅<strong>Resposta:</strong> Com certeza! Esta é a principal função do projeto. Após gerar seu card personalizado, você pode copiar o link da imagem e utilizá-lo no seu <code>README.md</code>. Exemplo: <code>![My Stats](SUA_URL_GERADA)</code>. Só não se esqueça de dar os devidos Créditos!
</p>
</details>

<details>
<summary><strong>O projeto tem limites de uso ou erro de carregamento? ❓</strong></summary>
<p>
  🛠<strong>Resposta:</strong> Para garantir a disponibilidade e respeitar os limites da API do GitHub (Rate Limit), implementamos sistema de Cache para evitar consultas repetitivas. Caso o card não carregue, pode ser um pico de tráfego. Aguarde alguns instantes e tente novamente.
</p>
</details>

<details>
<summary><strong>Posso usar este projeto como base? ❓</strong></summary>
<p>
  🤝<strong>Resposta:</strong> Com certeza! O projeto é <code>Open Source</code> sob <code>Licença MIT</code>. Sinta-se livre para clonar, estudar e adaptar. Só não se esqueça de dar os devidos Créditos ao Autor Original do Projeto.
</p>
</details>


---

<h2 id="codigo-fonte">9. 💻 Código Fonte:</h2>

<h3>Conheça a Estrutura e Organização desse Projeto:</h3>

[Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
[Cloud Functions](https://img.shields.io/badge/Cloud_Functions-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
[Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
[[Repositório](https://img.shields.io/badge/Reposit%C3%B3rio-Domisnnet%2FGitHub--Stats--Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/Domisnnet/GitHub-Stats-Python)


---

<h2 id="creditos">10. 📝 Créditos & Reconhecimentos:</h2>

<h3>Créditos aos Envolvidos no Projeto:</h3>

| Atribuição     | Responsável / Recurso | Descrição |
| :------------: | :-------------------- | :-------- |
| **Python Dev** | **DomisDev** | Backend serverless, lógica e geração do SVG |
| **Serverless** | **Cloud Functions** | Geração do SVG sob demanda |
| **Hosting** | **Firebase** | Hospedagem da aplicação |
| **Data Provider** | **GitHub API** | Fonte primária de dados e métricas |


---

<h2 id="licenca">11. 📄 Licença:</h2>

Este Projeto está Licenciado sob a:  &nbsp;[Licença MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square) &nbsp; e também é: `Open Source.`


---

<h2 id="perfil-do-github">12. 👨💻 Perfil do GitHub:</h2>

<h4>Para conhecer os meus Projetos acesse o <code>Perfil Oficial</code> no <code>GitHub:</code></h4>

<a href="https://github.com/Domisnnet">
  <img src="public/assets/DomisDev.png" width="90" alt="Acessar perfil GitHub">
</a>

<p align="center">
  <a href="#sobre-o-projeto">
    <img src="https://img.shields.io/badge/⬆%20VOLTAR%20AO%20TOPO-26FF00?style=flat&labelColor=111827&color=0A0F1C" alt="Voltar ao topo" style="height: 30px;">
  </a>
</p>
