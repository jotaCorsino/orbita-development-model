# 07 — IA no método

## IA como capacidade, não como autoridade

O Método ÓRBITA parte da ideia de que agentes de IA podem ampliar produtividade sem retirar do desenvolvedor a responsabilidade de compreender e governar o projeto.

## Por que separar planejamento de implementação?

Quando o mesmo agente interpreta uma necessidade, escolhe a solução, implementa e declara que terminou, há menos pontos naturais de revisão.

Ao separar funções, cria-se uma cadeia de verificação:

```text
necessidade humana
      ↓
análise e planejamento
      ↓
implementação
      ↓
evidências
      ↓
revisão
      ↓
homologação humana
```

## Ferramentas são substituíveis

O ÓRBITA define funções, não produtos específicos.

- **responsável humano** — decisão, prioridade e homologação;
- **agente de planejamento** — análise, documentação, especificação, coordenação e revisão;
- **agente de implementação** — implementação e validação técnica;
- **repositório Git** — estado persistente e histórico.

Na configuração de referência deste repositório, ChatGPT exerce o papel de planejamento e Codex o papel de implementação. Claude, Gemini ou qualquer combinação equivalente também podem cumprir esses papéis. O método deve sobreviver à substituição de qualquer IA.

## Contextos dedicados por projeto

Cada software deve manter contextos próprios para planejamento e implementação, independentemente da ferramenta escolhida.

O padrão preferido é:

```text
mesmo projeto
├── contexto do agente de planejamento — análise e coordenação
├── contexto do agente de implementação — implementação e validação
├── pasta local — working copy
└── GitHub — estado persistente
```

Usar o mesmo nome entre esses ambientes reduz ambiguidade e facilita a retomada.

Os contextos de IA são úteis para continuidade, mas podem estar incompletos ou desatualizados. Por isso, antes de decisões ou alterações relevantes, recuperar a fonte competente e a revisão aplicável; distinguir estado integrado, trabalho ativo autorizado e estado observado.

## Fundação documental antes da implementação

Em projeto novo, o agente de planejamento deve transformar o contexto inicial em documentação persistente no repositório remoto antes do primeiro trabalho funcional do agente de implementação.

A primeira tarefa do agente de implementação é o bootstrap da working copy local com o repositório já documentado. Somente depois começa a implementação de funcionalidades.

Ver [Inicialização de um novo projeto](11-INICIALIZACAO-DE-NOVO-PROJETO.md).

## Contexto e documentação

O contexto de um agente é temporário. Por isso, decisões importantes não devem permanecer exclusivamente em chats.

Documentação no repositório reduz dependência de memória conversacional e permite que outro humano ou agente retome o projeto com menor perda de contexto.

## Estado integrado e trabalho ativo em revisão

A `main` representa o estado **integrado e deliberadamente aceito** do projeto, mas não deve ser interpretada automaticamente como inventário completo de todo trabalho atualmente relevante.

Projetos podem manter documentação, planejamento ou implementação ainda em revisão em branches e Pull Requests ativos. Nesses casos, antes de concluir que uma decisão, especificação ou conteúdo “não existe”, o agente deve identificar qual conjunto de documentos rege a tarefa atual.

A distinção esperada é:

- **`main`** — estado integrado/homologado;
- **branch ou PR ativo** — trabalho em elaboração ou revisão, ainda não integrado;
- **documentação vigente para a tarefa** — conjunto explicitamente indicado pelo planejamento ou pelas dependências da tarefa, podendo incluir conteúdo ainda em revisão.

Conteúdo de branch ou PR ativo **não se torna canônico apenas por existir**. Sua autoridade depende do escopo, da relação com a tarefa e dos gates definidos pelo projeto.

Quando uma tarefa depender de trabalho ainda não integrado, o agente deve registrar de forma inequívoca a referência relevante — branch, PR, commit ou base — e evitar assumir que a ausência desse conteúdo na `main` significa perda, descarte ou inexistência.

## Consolidação documental sem perda semântica

Organizar documentação não significa reduzir conteúdo a qualquer custo.

Quando uma tarefa envolver **fusão, condensação, reorganização ou remoção de documentação não trivial**, o agente deve preservar o significado das informações ainda vigentes.

Uma consolidação não pode ser considerada bem-sucedida apenas porque:

- o número de arquivos diminuiu;
- links continuam válidos;
- títulos foram reorganizados;
- textos ficaram menores;
- documentos aparentemente duplicados foram unidos.

A validação deve considerar também se foram preservados, quando ainda vigentes:

- fatos e decisões;
- restrições e exceções;
- nomes próprios e relações;
- regras de negócio ou mecânicas;
- contexto necessário para interpretar decisões;
- detalhes únicos que não existam em outro lugar;
- conteúdo ainda em elaboração que não tenha sido explicitamente descartado.

Conteúdo incompleto, provisório ou ainda não homologado **não deve ser removido apenas por não estar finalizado**. Para remover informação material, o agente deve conseguir demonstrar ao menos uma destas condições:

1. ela foi explicitamente substituída por conteúdo identificável;
2. ela é duplicada e não contém informação exclusiva;
3. sua remoção foi autorizada pelo responsável humano.

Quando houver dúvida sobre perda semântica, a ação correta é **preservar e sinalizar a dúvida**, não resumir de forma irreversível.


### Evidência proporcional de cobertura

Em consolidações documentais extensas, a revisão deve conseguir demonstrar **onde o conhecimento relevante permaneceu**.

A forma dessa evidência não é fixa. Conforme o tamanho e o risco da mudança, ela pode ser:

- uma lista curta de documentos unidos e respectivos destinos;
- referências de origem → destino;
- uma tabela ou matriz de cobertura por arquivo ou seção;
- indicação da decisão que substituiu conteúdo removido;
- diff revisado com justificativas para exclusões relevantes.

Uma matriz completa não é obrigatória em toda consolidação. Ela se torna útil quando o volume, a fragmentação ou o risco de perda tornam difícil comprovar preservação apenas pelo diff.

O método **não exige um template específico neste momento**. O responsável e o agente devem escolher a evidência mínima suficiente para tornar a consolidação auditável sem criar documentação paralela desnecessária.

## Limites

IA pode errar, interpretar requisitos incorretamente, criar código inseguro ou declarar sucesso com validação insuficiente.

O ÓRBITA não elimina esses riscos. Ele cria pontos explícitos para detectá-los e controlá-los.

## CONT-001 — Continuidade por blocos de trabalho

Uma iniciativa pode abranger vários blocos significativos. Cada bloco reúne tarefas relacionadas com objetivo, resultado delimitado e condição verificável de saída, definidos no planejamento existente de forma progressiva. Exemplos genéricos: descoberta e requisitos, implementação de uma entrega coesa, homologação integrada ou preparação de publicação. Não impor fases fixas, quantidades de tarefas ou um chat por gate, Satélite, correção, commit ou PR.

**Regra obrigatória:** concluir o bloco atual no chat existente e iniciar o próximo bloco significativo em novo chat do mesmo projeto. A troca independe de saturação. Não avançar para o próximo bloco no chat encerrado, mesmo se houver autorização prévia para executá-lo; a autorização permanece válida em continuidade. Um bloco pode terminar com estado implementado/testado e homologação pendente quando o plano separar esses resultados; não antecipar aceite humano ou operação sensível. Se a condição de saída não estiver cumprida, continuar as correções do mesmo bloco ou registrar bloqueio real, salvo transição preventiva; não declarar conclusão fictícia.

Na transição, o agente deve reconciliar README e roadmap/registro conforme aplicabilidade, registrar evidências e limites, entregar checkpoint proporcional no registro existente, título legível e prompt autossuficiente de continuidade. O prompt identifica projeto/repositório, revisão adotada, iniciativa/bloco, escopo/autorização, ref/PR e evidência aplicável, estado comprovado, trabalho não publicado, pendências e próxima ação segura; referencia fontes canônicas, sem segredos nem transcrição integral. Se não puder abrir o chat diretamente, indicar em COM-001 que o responsável abra o novo chat no mesmo projeto e cole o prompt. Não exigir nova autorização para a troca ou tarefas já autorizadas; gates materiais permanecem independentes. Se não houver próximo bloco, encerrar sem inventar um chat.

**Prevenção ativa de saturação (responsabilidade do agente):** avaliar a margem de continuidade ao planejar cada novo trabalho material, antes de operações longas, após retornos volumosos e nos checkpoints naturais. Considerar extensão e densidade da conversa, quantidade de logs/arquivos/retornos de ferramentas, sinais de compactação, repetição ou perda de referências, complexidade do próximo trabalho e custo de interrupção. Se houver risco material ou incerteza relevante, escolher o último ponto seguro de parada antes da próxima tarefa longa; não aguardar erro, limite atingido ou solicitação do responsável. Preferir entregar o checkpoint persistente e o prompt enquanto ainda há contexto utilizável. Em bloco incompleto, manter o mesmo escopo e registrar a tarefa interrompida, estado parcial, efeitos externos incertos e próximo passo; iniciar um chat de continuação, não uma nova iniciativa. Se já houver operação em curso, estabilizar ou preservar seu estado pelo procedimento autorizado, sem repetir efeitos. Não exigir contagem fixa de mensagens, estimativas numéricas sem medição, verificações artificiais a cada resposta ou novos gates. O agente pode não ter acesso à capacidade restante ou aos limites da plataforma: usar sinais e julgamento conservador, declarar a limitação quando relevante; não prometer prevenção absoluta nem inventar telemetria. A decisão e o encaminhamento cabem ao agente; o responsável só executa a abertura quando a ferramenta não a permitir.

Nova iniciativa independente, isolamento necessário ou interrupção/contexto irrecuperável também justificam novo chat; usar recuperação seletiva e preservar trabalho. Não confundir sessão do executor com chat de coordenação. Aplicar NOM-001: título descritivo primeiro, ID apenas como complemento quando útil; não renomear/excluir chats antigos por regra.

Recuperar objetivo, autorização, fontes/revisão adotada, ref ativa, último gate e prova, estado local e remoto pertinentes, pendência e próxima ação segura. Handoff/checkpoint proporcional (no registro existente): identidade; autoridade/escopo; estado comprovado; refs; trabalho não publicado; pendência real; próxima ação autorizada; restrições/limitações. Sem transcrição, segredo ou documento novo por ritual. Mesma conversa: recuperar apenas delta/decisões; nova iniciativa: contexto do projeto + tarefa; retomada interrompida: preservar antes de sincronizar conforme [Git](06-GIT-E-GITHUB.md); ambiente existente: runbook, versão e destino. Se efeito externo incerto, verificar antes de repetir. Se fonte essencial indisponível, bloquear ação dependente e solicitar menor intervenção. Não reexecutar testes válidos por troca de chat.

## Configuração versionada dos agentes

Três partes: (1) entrada compacta do ambiente de IA: identidade, papel, ponteiro para AGENTS/equivalente, salvaguardas essenciais e COM-001/COM-002/CONT-001/NOM-001; (2) AGENTS/equivalente versionado: fontes adotadas, revisão, domínios, regras locais, índice Knowledge, procedimentos e Skills/Tools pertinentes; (3) tarefa/checkpoint: escopo, ref, critérios, dependências, prova e próximo gate. Não copiar todo método, status volátil ou segredos na configuração. Se a ferramenta não carregar AGENTS automaticamente, recuperá-lo explicitamente quando autorizado.

Exemplo de entrada: “Atue como agente de planejamento [ou implementação] do projeto identificado. Consulte AGENTS.md na revisão aplicável, respeite autorização, segurança e gates; recupere tarefa e contexto pertinente. COM-001: se houver providência humana, encerre cada resposta com um único bloco AÇÃO SUA; sem providência, omita. COM-002: explique humanamente o significado do retorno e suas consequências, antes dos detalhes quando necessário. CONT-001: antecipe risco de saturação; entregue checkpoint, título e prompt antes de perder contexto ou ao concluir bloco significativo; continue em novo chat do mesmo projeto sem reiniciar gates. NOM-001: nomes descritivos primeiro; IDs só como complemento quando necessários; revise nomes novos e preserve contratos técnicos.”

Adoção nova segue as leituras e fundação de [onboarding](../onboarding/README.md) e [docs 11](11-INICIALIZACAO-DE-NOVO-PROJETO.md); retomadas não repetem integralmente onboarding já comprovado. Distinguir revisão versionada do AGENTS, revisão efetivamente carregada, método adotado e estado de execução observado. Não declarar configuração aplicada só por commit; conferir quando possível. Legado sem revisão fixada: registrar desconhecida, regularizar com autoridade competente; não atualizar silenciosamente. [Template AGENTS](../templates/AGENTS-TEMPLATE.md).

Na recuperação e configuração, aplicar ISO-001: limitar consulta a fontes do próprio projeto, método adotado e dependências autorizadas. Não importar contexto de memória, chats, projetos, arquivos ou repositórios de outros consumidores; descartar premissas externas não autorizadas. Adoção nova inicia sem decisões particulares herdadas.

O agente deve aplicar COM-002 conforme o contrato de trabalho: tornar resultados e decisões compreensíveis sem repetir evidência técnica. Investigar abordagens profissionais proativamente diante de lacunas materiais, conforme Skills em docs 08; pesquisa não é gate adicional nem atividade obrigatória para cada detalhe rotineiro.
