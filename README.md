<div align="center">

# Raony Togneri

**Estudante de Ciência da Computação na UFES (8º período) construindo pipelines de Dados e Machine Learning com rigor estatístico e sistemas Backend prontos para produção.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/raonytog/)
[![E-mail](https://img.shields.io/badge/E--mail-raonytog%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:raonytog@gmail.com)
[![Localização](https://img.shields.io/badge/Vitória%2C%20ES-Brasil-1F2937?style=for-the-badge)](#)
[![Status](https://img.shields.io/badge/Aberto%20a%20estágio-Dados%20%7C%20IA%2FML%20%7C%20Backend-16A34A?style=for-the-badge)](#vamos-conversar)

</div>

---

### Foco atual

- **Pesquisa aplicada em IA/ML:** classificação de ITU via espectroscopia FTIR de urina (`PyTorch`, `scikit-learn`, `XGBoost`, testes estatísticos pareados DeLong e Bootstrap).
- **Engenharia de software em produção:** atuação no sistema de gestão financeira da **AMAES** (`Spring Boot`, `Next.js`, `TypeScript`, `Docker` — *repositório institucional privado*).
- **Próximo passo:** buscando oportunidade de **estágio** em **Dados**, **IA/ML** ou **Backend** onde eu possa transformar problemas reais em sistemas confiáveis.

---

### Projetos em destaque

| Projeto | Foco | Problema, abordagem e evidência | Stack |
| :--- | :---: | :--- | :--- |
| **[`spectroscopy-v3`](https://github.com/raonytog/spectroscopy-v3)** | Dados / IA / ML | Triagem rápida de ITU por espectroscopia FTIR (`650–4000 cm⁻¹`, `10-fold CV` estratificado). Compara modelos clássicos vs. ResNet50 2D (CWT, GAF, MTF) com **DeLong + bootstrap pareado (2000×) + correção de Holm**. **Resultados no teste (350 amostras):** SVM RBF **AUC `0,815`** vs. ResNet50 `0,727` (v1); PCA-LDA **`0,766–0,767`** vs. ensemble CNN `0,750` (v2). | `Python` `PyTorch` `XGBoost` `scikit-learn` |
| **[`rent-price-prediction`](https://github.com/raonytog/rent-price-prediction)** | Dados / ML | Pipeline ponta a ponta para estimar aluguéis na Grande Vitória: web scraping (OLX e NetImóveis), normalização de bairros, *Target* e *One-Hot Encoding*, tuning com `RandomizedSearchCV` e inferência reprodutível (`joblib` + `Makefile`). | `Python` `XGBoost` `Pandas` `Playwright` |
| **[`analise-de-dados-introcomp`](https://github.com/raonytog/analise-de-dados-introcomp)** | Dados | Consolidação, limpeza e geração de gráficos ao longo de **3 edições (`2024–2026`)** do projeto de extensão Introcomp (UFES), com evolução modular (`csv_handle.py`, `graph.py`) e histórico sanitizado sob **LGPD**. | `Python` `CSV` `Makefile` |
| **[`boa-pizza-estoque`](https://github.com/raonytog/boa-pizza-estoque)** | Backend / Full-Stack | PWA em produção para controle de estoque e balancete de custos. Baixas atômicas (`FOR UPDATE`), estorno e auditoria imutável diretamente no **PostgreSQL** via funções RPC e **RLS**, CI com **Vitest + Playwright E2E** (mobile 360px). | `TypeScript` `React` `Supabase` `PostgreSQL` |
| **[`CNN-learning`](https://github.com/raonytog/CNN-learning)** | IA / Deep Learning | Trilha progressiva em **PyTorch** indo de MLP, tensores e `autograd` até CNNs, checkpoints, *data augmentation*, validação e arquitetura **ResNet**. | `Python` `PyTorch` `Jupyter` |
| **[`chat-server`](https://github.com/raonytog/chat-server)** | Backend / Redes | Servidor de chat multi-sala em Python puro sobre sockets **TCP protegidos com TLS**, arquitetura multi-thread, controle de acesso por sala e script de teste de estresse (`stress.py`). | `Python` `TCP/TLS` `Makefile` |

<details>
<summary><b>Ver outros projetos públicos e fundamentos de Ciência da Computação</b></summary>
<br>

- **[`AI`](https://github.com/raonytog/AI)** — Implementações em Python de busca e otimização: `A*`, *Hill Climbing*, *Simulated Annealing*, Algoritmo Genético, Evolução Diferencial, PSO e ATOPSIS.
- **[`btree-implementation`](https://github.com/raonytog/btree-implementation)** — **Árvore B persistida em disco em C** (`diskRead`/`diskWrite`), base da indexação em SGBDs como PostgreSQL e MySQL, com validação via `valgrind`.
- **[`sistema-eleitoral-java`](https://github.com/raonytog/sistema-eleitoral-java)** — Sistema de apuração e relatórios eleitorais em **Java 17**, aplicando POO, `Comparator` e build com Apache Ant.
- **[`lote-suprimento-tracker`](https://github.com/raonytog/lote-suprimento-tracker)** — dApp de rastreabilidade de lotes de suprimentos em **Solidity / Hardhat** (Sepolia) com padrão Factory, máquina de estados e testes automatizados.
- **[`huffman`](https://github.com/raonytog/huffman)** — Compactador e descompactador de arquivos em **C** com codificação de Huffman e manipulação bit a bit.

</details>

---

### Ecossistema técnico

| Categoria | Tecnologias e ferramentas |
| :--- | :--- |
| **Dados & ML** | <img src="https://skillicons.dev/icons?i=py,pytorch,sklearn&theme=dark" height="30" alt="Python, PyTorch, scikit-learn" /><br>Pandas, NumPy, SciPy, XGBoost, Matplotlib, Seaborn, pybaselines, chemotools |
| **Backend & Banco de Dados** | <img src="https://skillicons.dev/icons?i=java,spring,nodejs,postgres,supabase,mysql&theme=dark" height="30" alt="Java, Spring Boot, Node.js, PostgreSQL, Supabase, MySQL" /><br>REST APIs, Row Level Security (RLS), RPC SQL/PLpgSQL, TCP/TLS |
| **Sistemas & Fundamentos** | <img src="https://skillicons.dev/icons?i=c,cpp,linux,bash&theme=dark" height="30" alt="C, C++, Linux, Bash" /><br>Estruturas de dados em disco, algoritmos, redes, compiladores, Valgrind |
| **Frontend & Qualidade** | <img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,docker,git&theme=dark" height="30" alt="TypeScript, JavaScript, React, Next.js, Docker, Git" /><br>Vitest, Playwright (E2E), GitHub Actions (CI), Makefile |

---

### Atividade no GitHub

<div align="center">

<img height="155" src="https://github-readme-stats.vercel.app/api?username=raonytog&show_icons=true&hide_border=true&theme=transparent&title_color=58a6ff&text_color=8b949e&icon_color=58a6ff&count_private=true" alt="Estatísticas do GitHub de Raony" />
<img height="155" src="https://github-readme-stats.vercel.app/api/top-langs/?username=raonytog&layout=compact&hide_border=true&theme=transparent&title_color=58a6ff&text_color=8b949e&langs_count=6" alt="Linguagens mais usadas por Raony" />

</div>

---

### Vamos conversar

Se você busca um estagiário que **entende os fundamentos**, **questiona métricas antes de acreditar nelas** e **entrega software funcional com testes e documentação clara**, me chame por aqui:

- **LinkedIn:** [linkedin.com/in/raonytog](https://www.linkedin.com/in/raonytog/)
- **E-mail:** [raonytog@gmail.com](mailto:raonytog@gmail.com)
