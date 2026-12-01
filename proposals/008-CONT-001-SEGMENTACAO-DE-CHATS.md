# Continuidade entre chats e nomenclatura humanizada (CONT-001 e NOM-001)

**Estado:** homologada documentalmente em 01/12/2026; vigência no núcleo a partir da integração da PR #58 à `main`. **Base:** `a6a98884353a6df0eba77eb3c28c08c7848fa949`. **Revisão aceita:** `00cd792651a573dd6bb827bee507624566e11bc4`. **Autoridade:** responsável homologou as duas melhorias e autorizou a integração em resposta ao encaminhamento expresso de homologação e merge. Este registro ajusta somente estados documentais; não altera as regras aceitas.

## Objetivo e limites

Refinar a continuidade homologada na ORB-EVO-001/05, preservando a decisão histórica e evitando tanto fragmentação por microetapa quanto continuidade indefinida entre entregas significativas e interrupções por saturação. A identificação preventiva do ponto seguro de troca é responsabilidade do agente; a disponibilidade de telemetria exata depende da ferramenta. A regra normativa está em [docs 07](../docs/07-IA-NO-METODO.md#cont-001--continuidade-por-blocos-de-trabalho). Reforçar também a [nomenclatura humanizada (NOM-001)](../docs/08-APLICACAO-E-EVOLUCAO.md#nom-001--nomenclatura-humanizada): nome descritivo primeiro, IDs complementares quando úteis ou obrigatórios, abrangência transversal, revisão e correção preventiva antes da entrega. Preservar contratos e nomes históricos; não renomear automaticamente. Não alterar consumidores, ambientes, pins externos, releases nem gates existentes. Não importar casos de outros projetos (ISO-001).

## Plano e critérios de aceite

1. Reconciliar regra canônica, contrato, AGENTS, fluxo, anti-padrões, templates e acompanhamento.
2. Revisar cenários fictícios de continuidade e nomenclatura e coerência documental; distinguir verificação textual de teste real de agente.
3. Homologação humana e autorização de integração registradas. Conferir merge, revisão efetivamente integrada e consistência final; não presumir adoção externa.

## Cenários fictícios de decisão

| Cenário | Resultado esperado pela regra |
|---|---|
| Correção de teste de uma tarefa ainda incompleta | Mesmo chat; não encerrar bloco. |
| Implementação da entrega coesa concluída, homologação integrada planejada separadamente | Checkpoint e novo chat; implementação não equivale a homologação. |
| Gate intermediário dentro do bloco | Mesmo chat; gate preservado. |
| Próximo bloco já autorizado | Novo chat; recuperar autorização sem pedir novamente. |
| Não há próximo bloco | Encerrar sem abrir chat artificial. |
| A ferramenta não pode abrir chat | Título, prompt e AÇÃO SUA; não declarar abertura executada. |
| Trabalho não publicado ou fonte indisponível | Preservar trabalho; declarar limite e bloquear somente ação dependente. |
| Risco material de saturação antes de terminar bloco | Transição preventiva antes da próxima tarefa longa; checkpoint e prompt; bloco não concluído ficticiamente. |
| Não há contador confiável de capacidade restante, e próxima tarefa é longa após retornos volumosos | Julgamento conservador; migrar se houver risco material, sem inventar porcentagem nem prometer prevenção absoluta. |
| Conversa curta, contexto suficiente e correção pequena | Permanecer no mesmo chat; não criar troca por rotina. |
| Operação em curso ao detectar risco de interrupção | Estabilizar/preservar estado autorizado e registrar efeitos incertos antes da retomada; não repetir operação por inferência. |

## Cenários fictícios de nomenclatura

| Cenário | Resultado esperado pela regra |
|---|---|
| Título de tarefa formado apenas por código | Usar descrição primeiro, ID estável como complemento se necessário. |
| Menu de aplicativo exibe identificador interno | Usar rótulo claro; preservar chave técnica. |
| Novo script, função ou branch | Nome semântico compatível com convenções locais; evitar códigos opacos. |
| API ou banco exige nome legado | Preservar contrato; associar rótulo humano quando possível, sem renomeação automática. |
| Nome inadequado criado na entrega corrente | Corrigir antes da entrega e conferir referências/testes aplicáveis; sem novo gate. |
| Sigla reconhecível ou número de versão necessário | Manter quando pertinente ao público e à rastreabilidade. |
| Próximo chat de continuação | Título que comunica o bloco de trabalho; ID opcional secundário. |

Os 18 cenários são critérios de revisão documental; não são resultados empíricos de agentes. A conferência da revisão aceita registrou 10/10 verificações de consistência documental. A regra substitui a orientação de unidade única por iniciativa somente quando homologada e integrada. Os registros históricos da ORB-EVO-001 não são reescritos.
