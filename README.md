<!-- Manutenção: este é o README do perfil (repo larissakcarvalho/larissakcarvalho); ele aparece na página inicial do GitHub. Comentários HTML como este não são exibidos para visitantes — servem só para quem edita o arquivo. -->
<!-- Cabeçalho centralizado: nome, título profissional, links principais e selos (badges) das tecnologias centrais. Ao trocar um link aqui, confira também o rodapé, que repete os contatos. -->
<div align="center">

# Olá, eu sou a Larissa! 👋

### Desenvolvedora Full Stack Júnior | React, TypeScript, Next.js, Node.js e APIs REST

Crio aplicações web completas, da interface à integração com APIs.

[Portfólio](https://muse.ai/s/site-portfolio-pessoal-xmxe6xwxaxixg8emxo/tltco81BxSHwxtWLnH7hP29PLrcnF0A7_-RHNXl0rl8) · [Projetos](#projetos-em-destaque) · [LinkedIn](https://www.linkedin.com/in/larissa-carvalho-b77b4a1a2) · [Instagram](https://instagram.com/dev.larissakcarvalho) · [Contato](mailto:larissak.decarvalho@gmail.com)

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

<!-- Sobre mim: resumo curto e honesto; cidade é Jaguaruana/CE (não Fortaleza). -->
## Sobre mim

Sou desenvolvedora Full Stack Júnior, de Jaguaruana/CE. Concluí a Formação Intensiva em Desenvolvimento Web Full-Stack (Projeto Geração Tech 4.0/IEL-CE, 192h) em 2026 e o Google IT Support Professional Certificate (via Coursera) em novembro de 2026. Atualmente curso o Tecnólogo em Análise e Desenvolvimento de Sistemas (ADS) na Estácio, em formato EAD, com previsão de conclusão em julho de 2028 — ou seja, a graduação ainda está em curso.

Gosto de resolver problemas e acompanhar um projeto da interface ao backend: modelar os dados, construir a API e entregar uma experiência funcional para quem usa.

Trabalho com React, TypeScript, Next.js, Node.js, JavaScript, Express, APIs REST, MySQL, HTML, CSS, Git e GitHub. TypeScript e Next.js entram na minha stack pelo Match Vagas, projeto próprio que migrei e publiquei — não por experiência em emprego. Busco oportunidades profissionais e projetos freelance, somente em regime remoto.

📍 Jaguaruana, Ceará, Brasil

<!-- O que busco: deixar explícito o regime somente remoto, para filtrar propostas incompatíveis. -->
## O que busco

Minha primeira oportunidade como desenvolvedora Full Stack Júnior, estágio em desenvolvimento ou suporte técnico, em regime somente remoto. Sou baseada em Jaguaruana/CE e busco projetos que me permitam crescer construindo produtos reais e apoiando quem usa tecnologia no dia a dia.

<!-- Formação: manter datas e situação (concluída/em andamento) sempre atualizadas. -->
## Formação

- 🎓 **Formação Intensiva em Desenvolvimento Web Full-Stack** — Projeto Geração Tech 4.0/IEL-CE, 192h (concluída em 2026)
- 🎓 **Google IT Support Professional Certificate** — Certificado Profissional de Suporte de TI do Google, via Coursera (concluído em novembro de 2026)
- 🎓 **Tecnólogo em Análise e Desenvolvimento de Sistemas (ADS)** — Estácio, EAD (em curso, início em agosto de 2025, previsão de conclusão em julho de 2028)

<!-- Projetos em destaque: cada projeto segue o mesmo padrão — descrição, link para testar, código-fonte e tecnologias — para facilitar a leitura de recrutadores. -->
## Projetos em destaque

<!-- Match Vagas: projeto próprio em TypeScript ponta a ponta com Next.js 16 (App Router); o número de fontes (14, incluindo as páginas oficiais de 24 empresas), de testes (194) e as rotas públicas devem acompanhar o app se mudarem. -->
### 🔎 Match Vagas

Aplicação web para buscar oportunidades em 14 fontes públicas — incluindo vagas brasileiras da Adzuna, as páginas oficiais de carreiras de 24 empresas consultadas direto nos ATS públicos de cada uma e projetos freelance do 99Freelas e do Guru —, acompanhar candidaturas e ver a compatibilidade de cada vaga com o meu perfil, com currículo anexado, ranking por compatibilidade com score explicado, tags de busca geradas do currículo, plano de estudos, carta de apresentação, tracker de candidaturas, alerta de vagas novas e acessibilidade para todos os tipos de deficiência. Tem IA local opcional no navegador (modelo aberto Qwen2.5-0.5B via Transformers.js, baixado só quando a pessoa pede), sem enviar dados para servidor. Migrei o projeto para TypeScript de ponta a ponta com Next.js 16 (App Router): landing pública, páginas /como-funciona e /privacidade, route handlers no servidor e o app rodando no cliente em /app, para os dados pessoais ficarem no navegador de quem usa. São 194 testes automatizados.

O método do Match Vagas também virou uma skill gratuita publicada: **[Honest Job Match Coach](https://agensi.io/skills/honest-job-match-coach)**, na Agensi — compatibilidade honesta entre currículo e vaga, sem inventar experiência.

**[▶ Testar o Match Vagas](https://match-vagas-tau.vercel.app)**

**Código-fonte:** [Acessar projeto](https://github.com/larissakcarvalho/match-vagas)

**Tecnologias:** Next.js 16 (App Router), React, TypeScript, route handlers e Vercel.

<!-- Digital Store: deixar claro que o frontend partiu de base da Digital College e que cadastro/pedidos/pagamentos são demonstrativos, sem checkout real. -->
### 🛍️ Digital Store

Loja virtual demonstrativa integrada de ponta a ponta: o frontend em React consome uma API própria em Node.js e Express (serverless na Vercel), que lê os produtos de um banco MySQL na nuvem (TiDB Cloud) — catálogo conectado à API, com produtos reais vindos do banco. Na API, escrever no catálogo (produtos e categorias) é restrito a administradores definidos por variável de ambiente, e a consulta de perfil exige autenticação: estar cadastrado e logado não dá poder de escrita.

**Aplicação:** [Abrir loja](https://frontend-projeto-scne.vercel.app)

**Frontend:** [Ver código](https://github.com/larissakcarvalho/digital-store-frontend)

**API:** [Ver código](https://github.com/larissakcarvalho/digital-store-api) · [Documentação](https://backend-store-projeto.vercel.app/api-docs)

**Tecnologias:** React, Vite, JavaScript, Node.js, Express, MySQL (TiDB Cloud), Sequelize, Swagger e Vercel.

**Minha contribuição:** O frontend partiu de um projeto-base da Digital College. Desenvolvi a aplicação da loja, a navegação e o catálogo responsivos, a API REST e a integração completa entre frontend, API e banco de dados na nuvem (deploy serverless, variáveis de ambiente, conexão segura com TLS, migrations e seed). Cadastro, pedidos e pagamentos são demonstrativos; não há checkout real.

<!-- BuildCerta WR: projeto de fã, sem afiliação com a Riot Games; manter esse aviso sempre visível. -->
### 🛡️ BuildCerta WR

Assistente de builds do Wild Rift feito para ajudar quem está começando no jogo: escolha seu campeão, a rota, as equipes 5v5 e o modo de jogo (Normal, Ranqueada com sugestão de ban e ARAM com fluxo próprio) e receba a ordem de compra explicada em linguagem simples. São 144 campeões e todas as rotas, com tutorial de Rotas para quem está aprendendo onde cada função joga, retratos e ícones oficiais, preços dos itens, modo rápido, glossário para iniciantes, favoritos, compartilhamento de build e leitura de print da tela de carregamento — PWA que funciona offline, acessível, com dados versionados por patch e 87 testes automatizados.

**[▶ Abrir o BuildCerta WR](https://buildcerta-wr.vercel.app)**

**Código-fonte:** [Acessar projeto](https://github.com/larissakcarvalho/buildcerta-wr)

**Tecnologias:** React, Vite, JavaScript, PWA e Vercel.

*Projeto de fã, sem afiliação com a Riot Games.*

<!-- Migo: projeto em desenvolvimento, ainda sem repositório público; citar como em construção, sem link de código. -->
### 🌱 Migo *(em desenvolvimento)*

Companheiro digital adulto em construção: conversa, memória estruturada visível, editável e apagável pela pessoa usuária e um "cérebro" local com traços de personalidade que evoluem com a convivência — tudo no aparelho, sem fingir ser um modelo treinado. Ainda sem repositório público; entra aqui como projeto em desenvolvimento.

<!-- Tecnologias: listar só o que é usado de verdade nos projetos; não inflar a stack. TypeScript e Next.js vêm do Match Vagas, projeto próprio publicado. -->
## Tecnologias

React, TypeScript, Next.js, Node.js, JavaScript, Express, APIs REST, MySQL, HTML, CSS, Git e GitHub.

<!-- Mais projetos: link para a lista completa de repositórios públicos. -->
## Mais projetos

**Outros repositórios:** [Explorar projetos](https://github.com/larissakcarvalho?tab=repositories) — estudos, experimentos e projetos em andamento.

<!-- Contato: e-mail é o canal principal; manter igual ao cabeçalho e ao rodapé. -->
## Vamos conversar?

Tenho interesse em oportunidades, freelas e boas ideias de projeto.

[Entre em contato por e-mail](mailto:larissak.decarvalho@gmail.com)

<!-- Rodapé assinado: ano, nome, cidade e contatos repetidos para fechar a página. -->
---

<div align="center">

© 2026 Larissa Carvalho · Jaguaruana/CE

[GitHub](https://github.com/larissakcarvalho) · [LinkedIn](https://www.linkedin.com/in/larissa-carvalho-b77b4a1a2) · [Instagram](https://instagram.com/dev.larissakcarvalho) · [E-mail](mailto:larissak.decarvalho@gmail.com) · [Portfólio](https://muse.ai/s/site-portfolio-pessoal-xmxe6xwxaxixg8emxo/tltco81BxSHwxtWLnH7hP29PLrcnF0A7_-RHNXl0rl8)

</div>
