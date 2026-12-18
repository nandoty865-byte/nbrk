# Comandos de projeto · v1

Interprete `/comando [projeto] tarefa` e `[comando] [projeto] tarefa` como pedidos em linguagem natural. O nome do projeto é opcional quando o repositório ativo é inequívoco. Se houver conflito de destino, confirme o alvo antes de escrever. Use somente o escopo solicitado.

## Consulta

- `/ajuda` — Liste estes atalhos, o repositório ativo e exemplos de uso.
- `/status` — Identifique branch e revisão consultadas, entregas verificadas, pendências e próximo passo. Compare o registro com commits e PRs acessíveis.
- `/sincronizar` — Releia as fontes da branch selecionada, compare com o contexto atual e relate diferenças, sem trocar de branch nem alterar arquivos.
- `/analise` — Identifique problema, requisitos, impactos, riscos e critérios de aceite.
- `/planejamento` — Ordene etapas, dependências, validações e decisões pendentes.
- `/arquitetura` — Mapeie componentes, interfaces, dados e alternativas com suas consequências.
- `/revisao` — Priorize problemas por gravidade, com arquivo, evidência e teste sugerido. Não corrija durante a revisão.

## Execução

- `/design` — Consulte o padrão visual local. Entregue proposta ou protótipo com navegação, estados, acessibilidade, desktop e celular. Identifique o que aguarda aprovação.
- `/codigo` — Implemente a tarefa em branch própria, reutilize componentes e valide a alteração.
- `/banco` — Avalie esquema e integridade. Quando solicitado, prepare migração, teste e reversão sem aplicá-la em produção.
- `/teste` — Execute verificações pertinentes em ambiente seguro. Informe comandos, resultados, falhas e o que não pôde executar.
- `/documentar` — Atualize as fontes afetadas e o registro de continuidade com evidências.
- `/decisao` — Registre decisão aprovada com data, motivo e impacto no histórico local. Marque propostas pendentes.
- `/continuar` — Confira a última passagem de trabalho e retome a primeira tarefa autorizada ainda aberta. Se não houver tarefa definida, apresente o estado e peça o objetivo.
- `/completo` — Combine análise, planejamento, design quando aplicável, implementação, testes, revisão e documentação. Observe os pontos de aprovação locais.

## Continuidade entre ChatGPT, Work e Codex

Leia AGENTS.md, .ai/STATUS.md e a documentação relevante na mesma revisão. Respeite as instruções específicas do projeto. Consulte o GitHub antes de assumir que o estado local está atualizado. Declare limitações de acesso. Não infira desempenho, aprovação, execução ou transferência entre ferramentas sem evidência.

Após mudanças relevantes, registre em .ai/STATUS.md a tarefa, a branch ou PR, as decisões, as validações e o próximo passo. Preserve o histórico útil. Se só puder ler, entregue o texto pronto com destino e critérios de aceite para o ambiente seguinte. Evite duplicar registros existentes, prefira links. Nunca inclua segredos, dados pessoais ou informações privadas de outros projetos. Não faça merge, deploy ou ações destrutivas sem autorização explícita.
