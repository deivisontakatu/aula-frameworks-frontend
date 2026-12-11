# Frameworks Front-end

Repositório didático aberto para o ensino e aprendizagem de **Frameworks Front-end**, reunindo planejamento pedagógico, roteiros de aulas, atividades práticas, projetos, hackathon e materiais de apoio para o desenvolvimento de aplicações web modernas e responsivas.

> [!NOTE]
> Este material foi estruturado de forma independente e genérica, podendo ser utilizado por docentes e estudantes em qualquer instituição de ensino ou contexto de aprendizagem.

---

## Sumário

- [Apresentação](#apresentação)
- [Objetivo Geral](#objetivo-geral)
- [Objetivos de Aprendizagem](#objetivos-de-aprendizagem)
- [Conteúdos Abordados](#conteúdos-abordados)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Estrutura do Repositório](#estrutura-do-repositório)
- [Aulas Disponíveis](#aulas-disponíveis)
- [Atividades e Projetos](#atividades-e-projetos)
- [Exemplos e Templates](#exemplos-e-templates)
- [Orientações de Utilização](#orientações-de-utilização)
- [Referências Técnicas](#referências-técnicas)

---

## Apresentação

A área de **Frameworks Front-end** aborda o planejamento, a construção e a publicação de interfaces web interativas, escaláveis e responsivas. O repositório organiza conteúdos teóricos e práticos que conduzem o estudante desde a configuração do ambiente de desenvolvimento e controle de versão até a criação de aplicações completas com consumo de APIs REST e roteamento no navegador.

Mais detalhes sobre a concepção do material estão disponíveis em [docs/apresentacao.md](docs/apresentacao.md).

---

## Objetivo Geral

Capacitar estudantes a projetar, desenvolver, testar, documentar e publicar aplicações web responsivas utilizando tecnologias e frameworks front-end modernos, aplicando boas práticas de engenharia de software e experiência do usuário (UX).

---

## Objetivos de Aprendizagem

Ao concluir o percurso proposto neste repositório, espera-se que o estudante seja capaz de:

- Configurar ambientes de desenvolvimento web com controle de versão (Git/GitHub) e gerenciadores de pacotes (NPM);
- Comparar e selecionar frameworks e bibliotecas front-end de acordo com as necessidades do projeto;
- Aplicar frameworks CSS e princípios de design responsivo e acessibilidade;
- Construir interfaces modulares baseadas em componentes, propriedades (props), estado (state) e hooks;
- Integrar aplicações front-end a APIs RESTful e gerenciar rotas no lado do cliente;
- Planejar projetos em equipe utilizando backlog, histórias de usuário e versionamento colaborativo;
- Publicar aplicações web em plataformas de nuvem.

Consulte a lista completa de competências técnicas e socioemocionais em [docs/objetivos.md](docs/objetivos.md).

---

## Conteúdos Abordados

1. **Fundamentos e Ambiente de Desenvolvimento**
   - Ecossistema Front-end, Vanilla JS e arquitetura web
   - Versionamento semântico (SemVer), Git, branches, tags e GitHub
   - Node.js, NPM, editores de código e deploy contínuo
2. **Frameworks Front-end**
   - Diferença entre framework e biblioteca
   - Panorama e estrutura de projetos em React, Angular, Vue.js e Next.js
   - Componentização, JSX, Props, Virtual DOM, listas, renderização condicional
   - Estado (`useState`), formulários controlados, efeitos (`useEffect`) e roteamento (`react-router-dom`)
3. **Estilização e Frameworks CSS**
   - Fundamentos de CSS, Box Model, Flexbox e layouts responsivos
   - Abordagem Utility-First com Tailwind CSS
4. **APIs e Integração Back-end**
   - Protocolo HTTP, arquitetura REST, endpoints e JSON
   - Consumo de APIs no front-end (`fetch`) e criação de APIs CRUD com Node.js e Express
   - Documentação e testes de APIs (Postman)
5. **Gestão de Projetos Web**
   - Requisitos, User Stories, Backlog, Priorização, Definition of Done e Scrum

---

## Tecnologias Utilizadas

| Categoria | Tecnologias e Ferramentas |
| :--- | :--- |
| **Linguagens** | HTML5, CSS3, JavaScript (ES6+), TypeScript |
| **Frameworks e Bibliotecas** | React, React Router, Vue.js, Angular, Next.js |
| **Estilização** | CSS3 (Flexbox, Box Model), Tailwind CSS |
| **Build e Runtime** | Node.js, NPM, Vite |
| **Back-end de Apoio** | Express.js, APIs REST, JSON |
| **Versionamento e Gestão** | Git, GitHub, GitHub Projects / Kanban |
| **Testes e Deploy** | Postman, Vercel, Render |

---

## Estrutura do Repositório

```text
aula-frameworks-frontend/
├── README.md                              # Visão geral e guia de navegação
├── docs/                                  # Documentação pedagógica e planejamento
│   ├── apresentacao.md                    # Apresentação da disciplina
│   ├── objetivos.md                       # Objetivos e competências
│   ├── planejamento.md                    # Cronograma sugerido e metodologia
│   ├── planejamento-da-disciplina.pdf     # Versão em PDF do planejamento
│   └── referencias.md                     # Referências técnicas e bibliográficas
├── aulas/                                 # Materiais expositivos em PDF (formato A4)
│   ├── aula-01-apresentacao-e-contextualizacao.pdf
│   ├── aula-02-configuracao-do-ambiente.pdf
│   ├── aula-03-projetos-com-frameworks-frontend.pdf
│   ├── aula-04-consumindo-apis-no-frontend.pdf
│   ├── aula-05-criando-apis-para-o-frontend.pdf
│   ├── aula-06-projetos-frontend.pdf
│   ├── aula-07-frameworks-css.pdf
│   ├── aula-08-projeto-react.pdf
│   └── aula-09-projeto-react-02.pdf
├── atividades/                            # Propostas práticas e avaliativas
│   ├── hackathon.md                       # Desafio prático em equipe (4h)
│   └── projeto-pratico.md                 # Projeto prático da disciplina (mini TCC)
├── templates/                             # Modelos reutilizáveis para estudantes
│   ├── projeto-readme.md                  # Modelo de README para projetos
│   └── hackathon-readme.md                # Modelo de README para o Hackathon
└── exemplos/                              # Materiais de referência prática
    └── guia-markdown.md                   # Guia de recursos de escrita em Markdown
```

---

## Aulas Disponíveis

| Aula | Tema | Arquivo |
| :---: | :--- | :--- |
| **01** | Apresentação da Disciplina e Contextualização | [aula-01-apresentacao-e-contextualizacao.pdf](aulas/aula-01-apresentacao-e-contextualizacao.pdf) |
| **02** | Configuração do Ambiente de Desenvolvimento | [aula-02-configuracao-do-ambiente.pdf](aulas/aula-02-configuracao-do-ambiente.pdf) |
| **03** | Projetos com Frameworks Front-end | [aula-03-projetos-com-frameworks-frontend.pdf](aulas/aula-03-projetos-com-frameworks-frontend.pdf) |
| **04** | Consumindo APIs no Front-end | [aula-04-consumindo-apis-no-frontend.pdf](aulas/aula-04-consumindo-apis-no-frontend.pdf) |
| **05** | Criando APIs para o Front-end | [aula-05-criando-apis-para-o-frontend.pdf](aulas/aula-05-criando-apis-para-o-frontend.pdf) |
| **06** | Gestão de Projetos Front-end | [aula-06-projetos-frontend.pdf](aulas/aula-06-projetos-frontend.pdf) |
| **07** | Frameworks CSS | [aula-07-frameworks-css.pdf](aulas/aula-07-frameworks-css.pdf) |
| **08** | Projeto React — Fundamentos | [aula-08-projeto-react.pdf](aulas/aula-08-projeto-react.pdf) |
| **09** | Projeto React 02 — Estado, APIs e Rotas | [aula-09-projeto-react-02.pdf](aulas/aula-09-projeto-react-02.pdf) |

---

## Atividades e Projetos

- **[Hackathon — Solução Web para os ODS](atividades/hackathon.md):** Desafio intensivo de desenvolvimento em equipe para criação e publicação de uma aplicação web alinhada aos Objetivos de Desenvolvimento Sustentável (ODS) da ONU, incluindo benchmarking, proposta de valor, requisitos, user stories, prototipação e gestão ágil.
- **[Projeto Prático da Disciplina](atividades/projeto-pratico.md):** Proposta completa de planejamento, desenvolvimento, validação e documentação acadêmica (formato mini TCC) de uma aplicação web funcional em equipe, com rubrica de avaliação adaptável.

---

## Exemplos e Templates

- **[Guia Completo de Markdown](exemplos/guia-markdown.md):** Referência prática com exemplos de listas, tabelas, blocos de código, alertas, equações LaTeX e diagramas Mermaid para documentação de projetos.
- **[Template de README para Projetos](templates/projeto-readme.md):** Estrutura sugerida para documentação de repositórios do Projeto Prático.
- **[Template de README para Hackathon](templates/hackathon-readme.md):** Estrutura sugerida para entregas do Hackathon.

---

## Orientações de Utilização

### Para Docentes
- Utilize o [planejamento da disciplina](docs/planejamento.md) como referência modular, adaptando carga horária, calendário, ferramentas e pesos de avaliação às diretrizes da sua instituição de ensino.
- Os roteiros em `aulas/` estão em formato A4 neutro e podem ser apresentados em sala ou disponibilizados diretamente aos estudantes.
- As atividades em `atividades/` possuem parâmetros configuráveis (tamanho de equipe, duração, critérios de entrega e rubricas).

### Para Estudantes
- Acompanhe as aulas na ordem sugerida, replicando os exemplos práticos no seu ambiente local.
- Utilize o [Guia de Markdown](exemplos/guia-markdown.md) e os modelos em `templates/` para documentar suas entregas no GitHub.
- Mantenha um portfólio público com os projetos desenvolvidos ao longo dos estudos.

---

## Referências Técnicas

Consulte a lista completa de documentações oficiais e bibliografia de apoio em [docs/referencias.md](docs/referencias.md).
