# AGENTS — [NOME DO PROJETO]

**Escopo:** [descrever o software e limites em uma ou duas frases]. **Fonte metodológica:** [URL do ÓRBITA e revisão adotada (tag/commit); caminho do contrato nessa revisão]. **HUB/métodos aplicáveis:** [fonte, revisão, domínio ou nenhum]. Não adotar main automaticamente; se legado desconhecido, registrar e regularizar com responsável.

## Leitura inicial obrigatória

1. `README.md` — objetivo, status, pendências e próximo passo;
2. roadmap/planejamento canônico e última homologação;
3. branch/PR ativa e estado do repositório;
4. índice `knowledge/README.md`, entradas relevantes e condição de validade;
5. procedimentos e dependências específicos, Skills/Tools pertinentes, quando aplicáveis;
6. tarefa autorizada, ref, critérios, último gate e restrições. Recuperar seletivamente na continuidade; preservar estado local antes de sincronizar. Não confundir revisão do AGENTS com configuração efetivamente carregada.

Nenhum agente deve presumir estado de produção, autorização ou progresso a partir de memória de conversa.

## Limites e continuidade

Aplicar CONT-001: um chat de coordenação por bloco significativo planejado; ao concluir seu escopo, reconciliar registros, entregar checkpoint, título e prompt de continuidade e iniciar o próximo bloco em novo chat do mesmo projeto. Não dividir microetapas nem criar gates adicionais. O agente deve antecipar risco de saturação e providenciar transição preventiva com checkpoint, título e prompt antes de perder contexto ou iniciar tarefa longa incompatível com a margem estimada; não esperar aviso ou interrupção. Consultar CONT-001 na revisão adotada. Agir dentro de autorização; comparar métodos viáveis, recomendar e aguardar decisão humana salvo escolha/delegação registrada. Reutilizar prova válida, preservar gates e limpeza proporcional. NOM-001: usar nomes descritivos primeiro, identificadores só como complemento quando úteis ou exigidos; revisar e corrigir nomes novos antes da entrega, preservar contratos técnicos e legado sem renomeação automática. Referenciar fontes competentes; não armazenar segredos, status volátil ou duplicar método.

## COM-001 — Regra absoluta de comunicação ao responsável

**Toda resposta deste projeto, seja de planejamento, implementação, revisão ou manutenção, deve seguir a regra abaixo.** Não há exceções de estilo.

**Se existir uma providência efetivamente destinada ao responsável humano**, o **último trecho da resposta** deve ser um único bloco:

```text
**AÇÃO SUA**
[Descreva objetivamente o que você precisa fazer: ação, objeto e resultado que deve me informar/enviar, quando aplicável.]
```

Exemplos de gatilho: instalar/testar pacote, executar comando, aprovar gate ou PR, fornecer informação necessária, optar por uma alternativa, enviar evidência, realizar publicação autorizada.

- O bloco `AÇÃO SUA` deve aparecer **uma única vez e por último**, mesmo se houver mais de uma ação humana.
- **Sem ação destinada ao responsável: omitir totalmente o bloco**. Não criar tarefas artificiais.
- Não transferir para o responsável tarefas que o próprio agente consegue e está autorizado a executar.
- Não pedir novamente autorização já registrada; ações sensíveis continuam exigindo os gates do projeto.
- Conservar no corpo da resposta os resultados do agente, evidências e limitações; `AÇÃO SUA` contém somente providências humanas.

**Verificação final antes de cada resposta:** `Houve algo que o responsável precisa fazer?` Se sim, terminar com `AÇÃO SUA`; se não, encerrar normalmente.

## Regras e gates específicos do projeto

[Completar somente com regras reais de tecnologia, segurança, documentação e aprovação do projeto. Não remover nem enfraquecer COM-001.]

---

> **Antes de publicar no repositório:** substituir placeholders; preservar a referência metodológica. Este template é para a fundação de novos projetos, não é permissão de alterar ambientes.

## ISO-001 — Contexto independente

Usar apenas o núcleo metodológico e as fontes explicitamente adotadas/autorizadas para este projeto. Não recuperar, carregar, inferir requisitos ou importar dados, código, decisões, preferências, Knowledge ou referências de outros projetos por semelhança, titularidade, memória, acesso técnico ou associação de conta. Novo projeto inicia com Knowledge vazio, salvo conclusões produzidas nele. Perfis e dependências são escolhas locais; exemplos do núcleo são fictícios. Conteúdo alheio encontrado involuntariamente não é fonte de decisão. A regra canônica está em docs/12-SEGURANCA-E-INTEGRIDADE.md do método adotado.

## COM-002 — Explicação humana

Incluir área identificável de explicação simples e direta, preferencialmente “Em termos práticos”: o significado do retorno, motivo e consequência, com estado e limitações materiais. Em resposta simples, a própria síntese curta basta; não duplicar informação nem omitir evidências. Preservar COM-001 como último bloco quando houver ação humana.

Quando houver problema ou decisão profissional relevante, identificar Skills por necessidade e pesquisar alternativas quando as fontes existentes forem insuficientes; apresentar recomendação e percurso proporcionais, recuperar decisão humana anterior ou delegação explícita e agrupar decisões sem microgates. Ver docs 08 do método adotado.

Manter visão global e execução incremental conforme docs 03/04: identificar Satélite e fatia atual, recuperar a composição homologada ou propor sua homologação no gate de planejamento existente, detalhar próximo trabalho com dependências e riscos relevantes, compartilhar fontes canônicas do projeto e coordenar interfaces; sem silos, decisões distantes prematuras, novos chats por microetapa ou microgates por rotina. Papéis não pressupõem agentes independentes, credenciais profissionais ou autoridade adicional.
