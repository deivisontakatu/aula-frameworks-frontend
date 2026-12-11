# Guia Completo e Avançado de Markdown

Este documento reúne **recursos do Markdown**, do básico ao avançado, para apoiar a escrita de documentações técnicas claras, organizadas e profissionais no GitHub.

---

## Índice

1. [Texto e Listas](#texto-e-listas)
2. [Links e Imagens](#links-e-imagens)
3. [Blocos de Código](#blocos-de-código)
4. [Tabelas](#tabelas)
5. [Checklists](#checklists)
6. [Citações](#citações)
7. [Diagramas Mermaid](#diagramas-mermaid)
8. [Matemática (LaTeX)](#matemática-latex)
9. [Badges e Status](#badges-e-status)
10. [Seções Colapsáveis](#seções-colapsáveis)
11. [Blocos de Alerta](#blocos-de-alerta)
12. [Estrutura de Pastas — Projeto Web](#estrutura-de-pastas--projeto-web)

---

## Texto e Listas

### Listas não ordenadas
- Item comum
- **Item em negrito**
- *Item em itálico*
  - Subitem
    - Sub-subitem

### Listas ordenadas
1. Primeiro
2. Segundo
3. Terceiro

---

## Links e Imagens

Exemplo de link externo:

[Documentação oficial do GitHub](https://docs.github.com)

Exemplo de sintaxe de imagem:

```markdown
![Texto alternativo da imagem](caminho/ou/url/da-imagem.png)
```

---

## Blocos de Código

Exemplo de código em **JavaScript**:

```javascript
function somar(a, b) {
  return a + b;
}

console.log(somar(3, 5));
```

Exemplo de código em **Python**:

```python
def soma(a, b):
    return a + b

print(soma(3, 5))
```

---

## Tabelas

| Recurso | Finalidade | Status |
| :--- | :--- | :---: |
| Cabeçalhos | Organizar hierarquia do texto | Essencial |
| Listas | Enumerar itens e passos | Essencial |
| Tabelas | Comparar dados estruturados | Recomendado |

---

## Checklists

- [x] Criar documentação inicial
- [ ] Revisar formatação e links
- [ ] Compartilhar com o grupo de desenvolvimento

---

## Citações

> "A clareza na documentação é parte fundamental da qualidade de um software."

---

## Diagramas Mermaid

### Fluxograma

```mermaid
flowchart TD
    A[Início] --> B{Decisão?}
    B -- Sim --> C[Executa ação]
    B -- Não --> D[Fim]
```

### Diagrama de Sequência

```mermaid
sequenceDiagram
    Cliente->>API: GET /api/recursos
    API-->>Cliente: 200 OK (JSON)
```

### Diagrama de Classes

```mermaid
classDiagram
    Usuario <|-- Administrador
    Usuario : +String nome
    Administrador : +gerenciarPermissoes()
```

### Diagrama de Gantt

```mermaid
gantt
    title Cronograma de Exemplo
    dateFormat YYYY-MM-DD
    section Planejamento
    Requisitos :done, a1, 2026-03-01, 2d
    Protótipo  :active, a2, after a1, 3d
    section Execução
    Desenvolvimento : a3, after a2, 7d
    Testes          : a4, after a3, 3d
```

---

## Matemática (LaTeX)

Equação de segundo grau:

$$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$

Integral:

$$\int_0^\infty e^{-x^2} dx = \frac{\sqrt{\pi}}{2}$$

---

## Badges e Status

![Status](https://img.shields.io/badge/status-ativo-brightgreen)
![Versão](https://img.shields.io/badge/versão-1.0.0-blue)

---

## Seções Colapsáveis

<details>
  <summary>Ver mais detalhes</summary>

  Aqui dentro é possível incluir texto complementar, trechos de código ou listas extensas sem poluir a leitura principal.
</details>

---

## Blocos de Alerta

> [!NOTE]
> Este é um bloco de nota estilizado para informações complementares.

> [!TIP]
> Utilize blocos de dica para destacar boas práticas.

> [!WARNING]
> Atenção: utilize alertas de aviso para pontos críticos de configuração.

---

## Estrutura de Pastas — Projeto Web

```text
meu-projeto/
├── public/                     # Arquivos públicos acessíveis diretamente
│   ├── index.html              # Página principal
│   ├── favicon.ico             # Ícone do site
│   └── assets/                 # Imagens e ícones estáticos
│
├── src/                        # Código-fonte principal
│   ├── components/             # Componentes reutilizáveis
│   │   ├── Header.jsx
│   │   ├── Footer.jsx
│   │   └── Button.jsx
│   ├── pages/                  # Páginas da aplicação
│   │   ├── Home.jsx
│   │   └── About.jsx
│   ├── services/               # Comunicação com APIs
│   │   └── api.js
│   ├── hooks/                  # Hooks customizados
│   │   └── useAuth.js
│   ├── context/                # Contextos globais (ex.: autenticação, tema)
│   │   └── AuthContext.jsx
│   ├── styles/                 # Estilos globais e temas
│   │   └── global.css
│   ├── App.jsx                 # Componente raiz
│   └── main.jsx                # Ponto de entrada da aplicação
│
├── .gitignore                  # Arquivos ignorados pelo Git
├── package.json                # Dependências e scripts do projeto
├── vite.config.js              # Configuração do bundler (Vite)
└── README.md                   # Documentação do projeto
```
