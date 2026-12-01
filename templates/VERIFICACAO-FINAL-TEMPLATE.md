# Verificação final — encerramento de mudança

Use este checklist **somente na extensão necessária ao impacto da mudança**.

Ele não cria novo estado no fluxo do ÓRBITA e não exige varredura integral do repositório para toda tarefa.

## Identificação

- **Tarefa / registro:**
- **Branch / PR:**
- **Responsável pela revisão:**
- **Superfícies derivadas esperadas:** [README / roadmap / índice / tabela / changelog / documentação / nenhuma / outras]

## A. Antes da integração

- [ ] artefato ou registro canônico identificado;
- [ ] branch comparada com a `main` atual;
- [ ] diff permanece no escopo autorizado;
- [ ] arquivos derivados relevantes identificados;
- [ ] IDs, nomes, títulos e estados relacionados conferidos;
- [ ] links/caminhos afetados conferidos;
- [ ] busca por referências antigas relacionadas à mudança executada quando aplicável;
- [ ] nenhuma inconsistência conhecida ficou ocultada antes da homologação.

### Evidências / observações

[registrar somente o necessário]

## B. Depois do merge ou aplicação (sem PR, confirmar fonte/destino final)

- [ ] PR confirmado como mergeado quando houver; sem PR, registro/artefato final comprovado;
- [ ] commit de integração identificado;
- [ ] arquivos canônicos verificados diretamente na linha integrada ou destino pertinente;
- [ ] README/roadmap/índices/painéis relevantes conferidos quando aplicável;
- [ ] busca por estados ou referências antigas repetida quando aplicável;
- [ ] links/caminhos principais afetados continuam válidos;
- [ ] nenhum resumo contradiz o estado integrado;
- [ ] necessidades futuras relevantes descobertas durante o ciclo foram registradas no backlog quando aplicável;
- [ ] nenhum item de backlog foi tratado como autorização implícita para nova implementação;
- [ ] conclusões comprovadas, reutilizáveis e operacionalmente relevantes descobertas no ciclo foram registradas ou atualizadas em `knowledge/` quando aplicável;
- [ ] nenhuma hipótese não confirmada foi promovida a Knowledge Vigente.

## C. Resíduos operacionais (quando aplicável)

- [ ] alvos inventariados/classificados, identidade e dependências verificadas;
- [ ] autoridade, preservação e recuperação adequadas; não excluir por nome/idade/merge;
- [ ] pós-check confirma resultado e preservação dos demais recursos;
- [ ] exceções/falhas parciais registradas com responsável, risco e condição de saída;
- [ ] sem PR adicional por ritual quando não há resíduo; mudança material retorna ao gate.

## Nomenclatura humanizada — NOM-001 (nomes novos ou alterados)

- [ ] títulos, rótulos e nomes novos comunicam finalidade sem depender de códigos; nome humano primeiro, ID complementar quando pertinente;
- [ ] nomes técnicos são semânticos e compatíveis com convenções e contratos; nomes inadequados criados na entrega foram corrigidos no escopo autorizado;
- [ ] contratos/IDs legados preservados; referências e testes afetados verificados conforme risco, limitações materiais registradas.

## Continuidade — CONT-001 (ao concluir bloco ou migrar preventivamente)

- [ ] motivo da transição identificado (conclusão ou prevenção); estado real comprovado, sem declarar bloco incompleto concluído; README/roadmap/registro reconciliados conforme aplicabilidade;
- [ ] risco de saturação considerado antes de trabalho longo; se houver risco material, checkpoint e prompt preparados antes da interrupção, sem inventar medição do limite;
- [ ] se houver trabalho a continuar, checkpoint proporcional, título legível e prompt entregues; novo chat do mesmo projeto reservado ao próximo bloco ou à retomada do bloco incompleto;
- [ ] nenhuma autorização ou homologação presumida, nenhum gate válido repetido; COM-001 se a abertura exigir ação humana.

## Verificação de comunicação — COM-001 e COM-002

- [ ] COM-002: explicação humana identificável do retorno, significado e consequências/limitações pertinentes, sem duplicação desnecessária; COM-001 preservado por último se houver ação humana.

- [ ] se a resposta final atribui uma ação ao responsável humano, existe **um único bloco terminal `AÇÃO SUA`** com ação e retorno claros;
- [ ] se a resposta não requer providência humana, o bloco foi omitido;
- [ ] as autorizações previamente dadas não foram solicitadas novamente; nenhuma ação sensível foi apresentada como executada sem evidência.

## Resultado do encerramento

Escolha um:

- [ ] **CONSISTENTE — encerramento confirmado**
- [ ] **RESÍDUO DOCUMENTAL — correção curta necessária**
- [ ] **INCONSISTÊNCIA MATERIAL — retornar ao fluxo normal de revisão/homologação**

## Regra prática

Pergunta de controle:

> **Que outros lugares podem continuar contando a versão anterior desta mesma informação?**

A resposta define o alcance proporcional da verificação.
