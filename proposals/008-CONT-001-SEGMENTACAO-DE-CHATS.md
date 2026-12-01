# CONT-001 — Segmentação de chats por blocos significativos

**Estado:** candidata documental; homologação e integração pendentes. **Base:** `a6a98884353a6df0eba77eb3c28c08c7848fa949`. **Autoridade:** evolução autorizada pelo responsável; homologação da revisão e merge permanecem gates distintos.

## Objetivo e limites

Refinar a continuidade homologada na ORB-EVO-001/05, preservando a decisão histórica e evitando tanto fragmentação por microetapa quanto continuidade indefinida entre entregas significativas. A regra normativa candidata está em [docs 07](../docs/07-IA-NO-METODO.md#cont-001--continuidade-por-blocos-de-trabalho). Não alterar consumidores, ambientes, pins externos, releases nem gates existentes. Não importar casos de outros projetos (ISO-001).

## Plano e critérios de aceite

1. Reconciliar regra canônica, contrato, AGENTS, fluxo, anti-padrões, templates e acompanhamento.
2. Revisar cenários fictícios e coerência documental; distinguir verificação textual de teste real de agente.
3. Submeter candidato à homologação humana e integrar somente com autorização. Após integração, reconciliar o estado sem presumir adoção externa.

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
| Saturação antes de terminar bloco | Retomada seletiva em chat de continuação; bloco não concluído ficticiamente. |

Os cenários são critérios de revisão documental; não são resultados empíricos de agentes. A regra substitui a orientação de unidade única por iniciativa somente quando homologada e integrada. Os registros históricos da ORB-EVO-001 não são reescritos.
