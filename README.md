<div align="center">

# Método ÓRBITA

### Desenvolvimento de Software Assistido por IA com Governança Humana

**Um modelo prático de organização, rastreabilidade e controle do desenvolvimento de software assistido por IA.**


![Idioma](https://img.shields.io/badge/idioma-PT--BR-green)
![Modelo](https://img.shields.io/badge/modelo-Human--in--the--Loop-purple)

</div>

---

## Situação da especificação

**Revisão metodológica homologada — ORB-EVO-001 concluída, 14 de 14 etapas.** Inclui ISO-001, COM-002, descoberta proativa de Skills, Satélites e planejamento incremental. A validação prática limitada em cenários fictícios foi concluída; não comprova maturidade V1.0, ganho causal de eficiência ou adoção externa. O método é desenvolvido para uso próprio do autor e apresentado publicamente como portfólio; outras pessoas podem conhecer e aplicar o método. Não se exige licença formal ou release empacotada para essa finalidade. A etapa 12 foi homologada e integrada ao repositório público existente pela PR #55. Consultar [integração metodológica](proposals/007-10-INTEGRACAO-METODOLOGICA.md), [roadmap](ROADMAP.md) e a revisão efetivamente adotada pelo projeto.

O núcleo pode ser adotado diretamente ou combinado com HUB organizacional e métodos especializados explicitamente aplicáveis. [Knowledge](docs/08-APLICACAO-E-EVOLUCAO.md) preserva aprendizados; [Skills](skills/README.md) apoia seleção humana de abordagens; [Tools](tools/README.md) orienta consumo governado de ferramentas. Essas capacidades não são camadas obrigatórias nem conferem autoridade. Os [Satélites](docs/03-PAPEIS-E-RESPONSABILIDADES.md#satélites) são unidades profissionais adaptáveis, propostas pelo agente e homologadas pelo responsável, que compartilham fontes canônicas do próprio projeto e trabalham incrementalmente. Consulte [papéis e composição](docs/03-PAPEIS-E-RESPONSABILIDADES.md).

**Evolução da continuidade entre chats e da nomenclatura humanizada (CONT-001 e NOM-001):** evolução documental homologada pelo responsável em 01/12/2026, com segmentação por blocos significativos, prevenção ativa de saturação e revisão obrigatória dos nomes novos ou alterados. Vigência no núcleo a partir da integração da [PR #58](https://github.com/jotaCorsino/orbita-development-model/pull/58) à `main`; adoção em consumidores depende da revisão efetivamente adotada. Não constitui validação empírica dos agentes nem garantia de prevenção absoluta. [Registro e critérios](proposals/008-CONT-001-SEGMENTACAO-DE-CHATS.md).

## Neutralidade e isolamento de contexto — ISO-001

O ÓRBITA fornece método, instruções genéricas, templates e referências profissionais independentes. Não fornece contexto de projetos de terceiros ou do mantenedor, ainda que anonimizado, nem exige acesso a repositórios externos de projetos. Novo projeto começa com identidade, requisitos, decisões, backlog e Knowledge próprios; Knowledge inicial vazio. HUB, métodos, perfis, ferramentas e fontes externas só são incorporados por escolha explícita do responsável daquele projeto, no escopo definido. Não consultar memória, chats, arquivos, integrações ou repositórios de outros projetos para fundamentar decisões sem autorização própria. Não importar contexto por associação de conta, titular, organização ou semelhança. [Regra de isolamento](docs/12-SEGURANCA-E-INTEGRIDADE.md).

## Como funciona

O ÓRBITA parte de uma ideia simples: **o desenvolvimento assistido por IA funciona melhor quando cada parte do trabalho tem um papel e um lugar definidos**.

O objetivo é evitar que o projeto exista apenas dentro de uma conversa ou que a implementação avance sem contexto suficiente para ser compreendida depois. Um projeto bem organizado deve permitir retomar o trabalho dias ou semanas depois e entender com clareza **o que está sendo construído, por que certas decisões foram tomadas, o que já foi concluído, o que ainda falta e qual é o próximo passo**.

Por isso, cada software é tratado como um projeto coerente entre os ambientes usados para planejá-lo, implementá-lo e registrá-lo. Sempre que possível, esses ambientes usam **o mesmo nome**.

Na prática:

- **o agente de planejamento** ajuda a compreender o problema, planejar, revisar e administrar o projeto;
- **o agente de implementação** trabalha na implementação e nas validações técnicas;
- **a pasta local** contém a working copy do software;
- **o GitHub** mantém o registro persistente do código, da documentação e da evolução do projeto;
- **o responsável humano** mantém decisões, prioridades e homologação.

Esses espaços não competem entre si. Eles se complementam.

### Configuração de referência

Na configuração usada como referência neste repositório, **ChatGPT** atua como agente de planejamento e **Codex** como agente de implementação. Essa combinação é apenas um exemplo de aplicação, não uma exigência do ÓRBITA.

Quem adotar o método pode usar **Claude, Gemini ou qualquer outra IA/agente** capaz de cumprir esses papéis. Também é possível trocar as ferramentas ao longo do tempo sem alterar o método, desde que as responsabilidades, a rastreabilidade e os gates permaneçam claros.

A eficiência do modelo não vem de entregar tudo para a IA. Ela vem de **reduzir ambiguidade**: cada agente sabe qual é o seu papel, cada projeto possui um lugar definido, as mudanças são pequenas o suficiente para serem acompanhadas e o conhecimento importante volta para o repositório em vez de desaparecer dentro de uma conversa.

É isso que o ÓRBITA procura preservar: **usar a velocidade da IA sem perder organização, entendimento e controle humano.**

## Visão geral

O **Método ÓRBITA** é uma sistematização prática para manter projetos de software assistidos por Inteligência Artificial **organizados, rastreáveis e sob governança humana**.

Ele nasceu de uma necessidade prática: usar agentes de IA para aumentar capacidade de análise e implementação sem perder clareza sobre **quem decide, quem planeja, quem executa, o que foi alterado e quando uma etapa pode realmente ser considerada concluída**.

O modelo não pretende substituir metodologias consolidadas de engenharia de software nem reivindicar ineditismo sobre práticas já conhecidas. Ele organiza Git, branches, commits, Pull Requests, testes, documentação e desenvolvimento incremental em um fluxo com separação explícita de responsabilidades entre humano e agentes de IA.

> **Princípio central:** Planejar → Executar → Evidenciar → Homologar.

## Motivação

Ferramentas de IA conseguem produzir código rapidamente. O problema é que velocidade sem processo pode gerar outro tipo de dívida: decisões implícitas, alterações difíceis de rastrear, escopo crescente, documentação desatualizada e perda de compreensão do próprio projeto.

O ÓRBITA foi criado para evitar isso.

No ÓRBITA, a IA **não recebe autoridade irrestrita sobre o projeto**. Cada participante possui um papel definido, o trabalho é dividido em unidades controláveis e mudanças importantes dependem de evidências e homologação.

## Identidade do projeto

Na aplicação prática atual do ÓRBITA, cada software recebe uma identidade coerente nos ambientes usados para desenvolvê-lo:

| Espaço | Organização esperada | Função principal |
|---|---|---|
| **Contexto do agente de planejamento** | projeto/conversa/workspace próprio com o nome do software | planejamento, análise, decisões, coordenação e revisão |
| **Contexto do agente de implementação** | projeto/workspace próprio com o mesmo nome | implementação, testes e produção de evidências |
| **Pasta local** | pasta com o mesmo nome do projeto | working copy do Git, arquivos locais e execução técnica |
| **Repositório GitHub** | repositório correspondente ao mesmo projeto | fonte persistente da verdade, histórico e documentação |

A regra prática é:

> **um projeto → um nome reconhecível → um contexto próprio em cada ferramenta → um repositório canônico.**

Essa padronização reduz trocas de contexto, nomes divergentes, uso acidental do repositório errado e perda de continuidade entre planejamento e implementação.

O GitHub continua sendo a fonte persistente da verdade. Os ambientes dos agentes de planejamento e implementação são contextos de trabalho; a pasta local é a working copy sincronizada com o repositório remoto.

A especificação completa está em [Identidade e ambiente do projeto](docs/10-IDENTIDADE-E-AMBIENTE-DO-PROJETO.md).

## Inicialização de um projeto

A organização começa **antes da primeira linha de código**.

O responsável humano cria um contexto dedicado no agente de planejamento, inicia a conversa, apresenta a ideia e informa dois repositórios: o do Método ÓRBITA e o repositório remoto reservado ao novo software.

A partir daí, o fluxo inicial é:

```text
Contexto do agente de planejamento
        ↓
ideia + Método ÓRBITA + repositório do projeto
        ↓
agente de planejamento entende o método e estrutura o software
        ↓
README + planejamento + documentação inicial no GitHub
        ↓
agente de planejamento confirma a fundação
        ↓
primeira tarefa: bootstrap do agente de implementação
        ↓
pasta local criada pelo responsável humano
        ↓
agente de implementação inicializa/valida Git e sincroniza com o remoto
        ↓
planejamento + implementação + pasta local + GitHub
estão vinculados ao mesmo projeto
        ↓
começa a primeira tarefa funcional
```

Esse detalhe é importante: **o agente de planejamento funda e documenta o projeto antes da implementação; o agente de implementação primeiro conecta a working copy local ao projeto já documentado; só depois começa o desenvolvimento funcional.**

A especificação está em [Inicialização de um novo projeto](docs/11-INICIALIZACAO-DE-NOVO-PROJETO.md).

## Papéis

| Elemento | Responsabilidade principal |
|---|---|
| **Responsável humano** | Define objetivos, prioridades, restrições e dá a aprovação final |
| **Agente de planejamento** | Analisa, estrutura, especifica, revisa e coordena o processo |
| **Agente de implementação** | Altera código, executa testes, builds e produz evidências técnicas |
| **Git/GitHub** | Mantém o estado canônico, histórico, documentação e rastreabilidade |

Na configuração de referência deste repositório, esses papéis correspondem a **responsável humano + ChatGPT + Codex + GitHub**. Essa combinação é apenas um exemplo de implementação; o método é independente das ferramentas específicas.

## Segurança

No ÓRBITA, segurança não é uma revisão deixada para o final. Planejamento, implementação, testes, evidências e homologação devem considerar os riscos proporcionais ao projeto.

Isso inclui segurança do software, proteção de informações, uso adequado de dados, tratamento de segredos, dependências e boas práticas de Git/GitHub.

Testes continuam sendo parte fundamental do método, mas **testes aprovados não significam ausência de vulnerabilidades**. Projetos de maior risco podem exigir validações negativas, revisão de código, análise de dependências, verificação de segredos ou revisão especializada.

A referência completa está em [Segurança e integridade do projeto](docs/12-SEGURANCA-E-INTEGRIDADE.md).

## Fluxo

```mermaid
flowchart LR
    A[Necessidade] --> B[Análise]
    B --> C[Planejamento]
    C --> D[Tarefa]
    D --> E[Branch]
    E --> F[Implementação]
    F --> G[Testes e evidências]
    G --> H[Pull Request]
    H --> I[Revisão]
    I --> J{Homologado?}
    J -- Não --> F
    J -- Sim --> K[Merge]
    K --> L[Documentação / Release]
    L --> M[Próxima tarefa]
```

## Princípios ÓRBITA

| Letra | Princípio |
|---|---|
| **O** | **Orquestração humana** |
| **R** | **Repositório como fonte da verdade** |
| **B** | **Blocos incrementais de trabalho** |
| **I** | **Implementação por agentes especializados** |
| **T** | **Testes e rastreabilidade** |
| **A** | **Aprovação antes do avanço** |

## Regras fundamentais

1. A decisão final permanece humana.
2. Planejamento e implementação são responsabilidades separáveis.
3. O trabalho avança em tarefas pequenas e verificáveis.
4. O repositório representa o estado técnico do projeto.
5. Mudanças relevantes precisam deixar evidências.
6. Código executado não é automaticamente código homologado.
7. A documentação acompanha a evolução do projeto.
8. A `main` deve representar um estado conhecido e aprovado.
9. Segurança deve ser considerada de forma proporcional ao risco durante todo o ciclo.
10. Se houver tarefa humana no encaminhamento de uma resposta, o agente deve **terminar com `AÇÃO SUA`** e o resumo do que cabe ao responsável; sem tarefa humana, não incluir esse bloco. [Contrato COM-001](onboarding/CONTRATO-DE-TRABALHO.md).
11. Explicar humanamente o significado e as consequências da resposta, antes dos detalhes quando necessário (COM-002). Investigar proativamente abordagens profissionais pertinentes, inclusive além do catálogo Skills, sem burocratizar passos rotineiros. [Contrato](onboarding/CONTRATO-DE-TRABALHO.md) e [Skills](docs/08-APLICACAO-E-EVOLUCAO.md).

12. [Continuidade entre chats (CONT-001)](docs/07-IA-NO-METODO.md#cont-001--continuidade-por-blocos-de-trabalho): concluir cada bloco significativo com checkpoint e handoff; iniciar o próximo em novo chat do mesmo projeto ou migrar preventivamente antes de risco material de saturação, sem fragmentar tarefas nem criar novos gates.

13. [Nomenclatura humanizada (NOM-001)](docs/08-APLICACAO-E-EVOLUCAO.md#nom-001--nomenclatura-humanizada): nomes descritivos primeiro, IDs complementares quando necessários, revisão proporcional dos nomes novos ou alterados antes da entrega e preservação dos contratos técnicos.

## Anti-padrões

O método foi desenhado para reduzir alguns padrões que podem comprometer clareza, rastreabilidade e controle no desenvolvimento assistido por IA:

- entregar um problema amplo a um agente e aceitar uma grande alteração sem decomposição;
- permitir que o mesmo agente defina, implemente e aprove sozinho a solução;
- tratar uma conversa como única fonte de documentação;
- avançar para novas funcionalidades sem homologar a etapa anterior;
- confundir “o código rodou” com “a necessidade foi atendida”;
- permitir expansão silenciosa de escopo;
- perder a relação entre requisito, implementação, evidência e decisão.

A discussão completa está em [Anti-padrões](docs/09-ANTI-PADROES.md).

## Validação proporcional

Escolher execução local, CI ou ambiente isolado conforme risco, recursos, independência e requisitos do projeto. Nenhuma plataforma, coleção visual ou preferência pessoal é padrão obrigatório. Aplicar [governança](docs/05-GOVERNANCA-E-HOMOLOGACAO.md) e [segurança](docs/12-SEGURANCA-E-INTEGRIDADE.md).



## Adoção

Para aplicar o método em um novo software sem precisar reexplicar todo o processo a cada conversa, existe uma área permanente de **onboarding para agentes de IA**:

**[Começar pelo onboarding](onboarding/README.md)**

Ela define a ordem de leitura, o contrato de trabalho esperado, o checklist de início de projeto e um prompt reutilizável para apresentar o Método ÓRBITA em um novo chat.

O objetivo é permitir que um novo agente compreenda **como trabalhar** antes de receber a descrição do software e o repositório específico que será desenvolvido.

## Exemplos independentes

O método é autônomo e aplicável desde o início de um projeto. Os exemplos são fictícios, construídos para explicar conceitos ou testar controles; não carregam informações, código, arquitetura, identidade, decisões ou dados de outros projetos. [Exemplo de adoção](examples/01-APLICACAO-FICTICIA.md).

## Troubleshooting e aprendizados observados

Ocorrências observadas em projetos que utilizam o método são registradas exclusivamente em seus próprios contextos. O troubleshooting do núcleo reúne diagnósticos independentes e ocorrências do próprio método, sem dados ou referências de consumidores (ISO-001). Um troubleshooting não altera automaticamente o ÓRBITA; quando gera refinamento metodológico, a incorporação depende de análise, homologação humana e merge na `main`.

- [TRB-001 — `.git` somente leitura no sandbox do Codex](troubleshooting/001-BOOTSTRAP-GIT-CODEX-SANDBOX-SOMENTE-LEITURA.md) — diagnóstico entre sandbox e filesystem real incorporado ao método pelo PR #2.
- [TRB-002 — Deploy/preview sem recuperação do fluxo operacional](troubleshooting/002-DEPLOY-PREVIEW-FLUXO-OPERACIONAL-NAO-RECUPERADO.md) — preflight operacional e dependências entre projetos incorporados pelo PR #7.
- [TRB-003 — Interrupção do agente com trabalho material ainda local](troubleshooting/003-INTERRUPCAO-CODEX-TRABALHO-LOCAL.md) — retomada segura e preservação do estado local incorporadas pelo PR #9.
- [TRB-004 — Encerramento sem sincronização documental final](troubleshooting/004-ENCERRAMENTO-SEM-SINCRONIZACAO-DOCUMENTAL.md) — verificação final proporcional de consistência incorporada pelo PR #19.

## Propostas de melhoria do método

As propostas registram evoluções candidatas formuladas de modo independente; a experiência pode motivar melhorias, mas não autoriza importar registros ou referências de outros projetos (ISO-001). Enquanto estão em análise, **não são regras oficiais**. Quando homologadas e integradas à `main`, tornam-se parte do método e o arquivo permanece como registro histórico da decisão.

- [PROP-001 — Painel visual de acompanhamento no README](proposals/001-README-ACOMPANHAMENTO-VISUAL.md) — acompanhamento proporcional e estados visuais incorporados pelo PR #3.
- [PROP-002 — Preflight operacional e dependências entre projetos](proposals/002-PREFLIGHT-OPERACIONAL-E-DEPENDENCIAS-ENTRE-PROJETOS.md) — verificação condicional antes de operações em ambientes existentes incorporada pelo PR #7.
- [PROP-003 — Consolidação documental sem perda semântica](proposals/003-CONSOLIDACAO-DOCUMENTAL-SEM-PERDA.md) — preservação de conhecimento e distinção entre `main` e trabalho ativo incorporadas pelo PR #11.
- [PROP-004 — Gates de fidelidade visual e qualidade artística para entregas 3D](proposals/004-GATES-FIDELIDADE-VISUAL-3D.md) — princípio geral de aceite multidimensional incorporado pelo PR #13, mantendo protocolos 3D específicos fora do núcleo.
- [PROP-005 — Backlog de evolução do projeto](proposals/005-BACKLOG-DE-EVOLUCAO.md) — backlog padrão no README para capturar necessidades futuras sem autorizar implementação, incorporado pelo PR #19.
- [PROP-006 — Knowledge: base de conhecimento operacional do projeto](proposals/006-KNOWLEDGE-BASE-DE-CONHECIMENTO-OPERACIONAL.md) — memória operacional externa e reutilizável incorporada pelo PR #21.

- [PROP-007 — ORB-EVO-001: refinamento e evolução metodológica](proposals/007-ORB-EVO-001-PLANO-DE-EVOLUCAO.md) — planejamento aprovado com ampliação Skills/Tools; [etapa 01 — auditoria integral](proposals/007-01-AUDITORIA-INTEGRAL.md) homologada e integrada pela PR #27; [etapa 02 — avaliação da composição metodológica](proposals/007-02-AUDITORIA-HUB-E-PROJETOS.md) homologada e integrada pela PR #29; [etapa 03 — arquitetura metodológica](proposals/007-03-ARQUITETURA-METODOLOGICA.md) homologada como arquitetura candidata e integrada pela PR #31; [etapa 04 — limpeza operacional](proposals/007-04-LIMPEZA-OPERACIONAL.md) homologada como protocolo candidato e integrada pela PR #33; [etapa 05 — chats e continuidade](proposals/007-05-CHATS-E-CONTINUIDADE.md) homologada como protocolo candidato e integrada pela PR #35; [etapa 06 — configuração de projetos IA](proposals/007-06-CONFIGURACAO-DE-PROJETOS-IA.md) homologada como configuração candidata e integrada pela PR #37; [etapa 07 — evolução do Knowledge](proposals/007-07-EVOLUCAO-DO-KNOWLEDGE.md) homologada como refinamento candidato e integrada pela PR #39; [etapa 08 — documentação e nomenclatura](proposals/007-08-DOCUMENTACAO-E-NOMENCLATURA.md) homologada como refinamento candidato e integrada pela PR #41; [etapa 09 — eficiência e autonomia](proposals/007-09-EFICIENCIA-E-AUTONOMIA.md) homologada como refinamento candidato e integrada pela PR #43; [etapa 09A — ÓRBITA Skills](proposals/007-09A-ORBITA-SKILLS.md) homologada documentalmente e integrada pela PR #45, com [catálogo piloto](skills/README.md); [etapa 09B — ÓRBITA Tools](proposals/007-09B-ORBITA-TOOLS.md) homologada documentalmente e integrada pela PR #47, com [catálogo independente](tools/README.md); [etapa 10 — integração metodológica](proposals/007-10-INTEGRACAO-METODOLOGICA.md) homologada documentalmente e integrada pela PR #49; etapa 11 concluída no escopo de validação limitada; [correção de neutralidade e isolamento](proposals/007-11-NEUTRALIDADE-E-ISOLAMENTO.md) homologada e integrada pela PR #52; [validação prática independente](proposals/007-11-VALIDACAO-PRATICA.md) homologada e integrada pela PR #51, incluindo COM-002, descoberta proativa de Skills, Satélites e planejamento incremental; [etapa 12 — auditoria final e publicação](proposals/007-12-AUDITORIA-E-PUBLICACAO.md) concluída, homologada e integrada pela PR #55; 14/14 etapas homologadas. A iniciativa está encerrada; os critérios de maturidade do método permanecem independentes.

## Backlog

Necessidades identificadas para evolução futura deste repositório.

> Registrar um item aqui **não autoriza sua implementação**. O backlog captura evolução potencial; roadmap e tarefas controlam planejamento e execução.

| ID | Tipo | Item | Prioridade | Origem | Status |
| --- | --- | --- | --- | --- | --- |
| CONT-001 | Refinamento metodológico | Continuidade entre chats e prevenção de saturação | Alta | Decisão do responsável | Homologada documentalmente; integração PR #58 |
| NOM-001 | Reforço de regra | Nomenclatura humanizada e revisão de nomes | Alta | Decisão do responsável | Homologada documentalmente; integração PR #58 |

## Knowledge

Este repositório também utiliza a base [`knowledge/`](knowledge/) para preservar conhecimento operacional reutilizável.

O índice deve ser consultado antes de tarefas relevantes; entradas `KN-xxx` são criadas apenas quando existir uma conclusão comprovada que possa evitar redescoberta ou reincidência de erro.

> **Knowledge registra o que já aprendemos e devemos reutilizar.**

## Documentação

| Documento | Conteúdo |
|---|---|
| [Visão geral](docs/01-VISAO-GERAL.md) | Origem, objetivo e escopo do modelo |
| [Princípios](docs/02-PRINCIPIOS.md) | Fundamentos que orientam o método |
| [Papéis e responsabilidades](docs/03-PAPEIS-E-RESPONSABILIDADES.md) | Quem decide, planeja, executa e registra |
| [Fluxo de desenvolvimento](docs/04-FLUXO-DE-DESENVOLVIMENTO.md) | Ciclo operacional de ponta a ponta |
| [Governança e homologação](docs/05-GOVERNANCA-E-HOMOLOGACAO.md) | Gates, evidências e critérios de avanço |
| [Git e GitHub](docs/06-GIT-E-GITHUB.md) | Uso do repositório como fonte canônica |
| [IA no método](docs/07-IA-NO-METODO.md) | Como os agentes são usados sem retirar controle humano |
| [Aplicação e evolução](docs/08-APLICACAO-E-EVOLUCAO.md) | Como adotar, adaptar e evoluir o modelo |
| [Anti-padrões](docs/09-ANTI-PADROES.md) | Comportamentos que o método procura evitar |
| [Onboarding para novos projetos](onboarding/README.md) | Entrada permanente para novos agentes e novos projetos |
| [Identidade e ambiente do projeto](docs/10-IDENTIDADE-E-AMBIENTE-DO-PROJETO.md) | Organização do mesmo projeto entre agentes, pasta local e GitHub |
| [Inicialização de um novo projeto](docs/11-INICIALIZACAO-DE-NOVO-PROJETO.md) | Fundação documental remota e primeiro bootstrap local do agente de implementação |
| [Segurança e integridade](docs/12-SEGURANCA-E-INTEGRIDADE.md) | Baseline transversal de segurança de software, informação e repositório |
| [Roadmap](ROADMAP.md) | Maturidade e próximas evoluções do próprio método |

Também existem [templates](templates/) para tarefas, bootstrap local, prompts de implementação, homologação e Knowledge, além de uma área de [exemplos](examples/) com exemplos fictícios.

## Objetivo do repositório

Este repositório cumpre dois objetivos.

O primeiro é **operacional**: registrar e evoluir um processo de desenvolvimento assistido por IA de forma reutilizável.

O segundo é **demonstrativo**: tornar visíveis não apenas resultados de software, mas também práticas de planejamento, governança, rastreabilidade, segurança e homologação.

## Autoria

A sistematização e a documentação do Método ÓRBITA neste repositório foram organizadas por **João Corsino**, a partir de experiência prática em projetos de software assistidos por IA.

O modelo é evolutivo. A experiência prática pode motivar novas regras autônomas, verificadas independentemente, sem importar contexto de outros projetos (ISO-001).

---

<div align="center">

**Método ÓRBITA**

*Organizar o uso da IA para que velocidade não substitua controle.*

</div>
