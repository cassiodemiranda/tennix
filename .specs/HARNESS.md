# Harness

## Working agreements

- Registrar a origem e o estado de cada decisão. Uma proposta do PRD permanece aberta até confirmação. Preservar as respostas literais e vincular cada decisão aos requisitos afetados.
- Distinguir aprovação da especificação e autorização para implementar. Exigir autorização explícita antes de escrever código, inclusive para uma prova de conceito.
- Associar cada requisito a um critério observável, com identificador estável. Registrar separadamente metas do piloto, com amostra, período e método de medição.

## Lessons

### 001 — Divergências entre seções de um documento

O RF03 propõe dois minutos e o apêndice sugere testar cinco. O RF06 menciona comparações e a tabela classifica a comparação automática como P1.

Prática proposta para outros projetos — comparar requisitos, prioridades e apêndices antes de fechar o escopo. Registrar as alternativas e perguntar qual comportamento deve ser testado. Verificar se a decisão aparece de forma consistente nos critérios de aceite.

Estado — observação da leitura inicial. A eficácia da prática ainda será avaliada.

### 002 — Revisar dependências quando o escopo muda

Na rodada 1, a retirada do cadastro manteve o histórico no escopo. Ficou em aberto como o jogador recupera resultados anteriores.

Prática proposta — ao remover uma funcionalidade, revisar as jornadas que dependiam dela. Registrar quais capacidades permanecem, quais decisões precisam ser reabertas e quais cenários de acesso e perda de dados precisam de critérios de aceite.

### 003 — Separar decisões de acesso e retenção

Na rodada 3, o login voltou ao escopo com criação manual de contas. O histórico continuou fora. Ao revisar requisitos de acesso, distinguir criação de contas, autenticação, autorização sobre cada recurso e retenção dos dados. Incluir um cenário de teste com dois usuários para verificar o isolamento.

### 004 — Medir custo e qualidade da mesma execução

Na rodada 5, o custo por análise virou um limite obrigatório e o tempo permaneceu experimental. Prática proposta para avaliação futura — registrar duração por etapa, versões de modelo, prompt e motor, quantidades de imagens, golpes e tokens, falhas, tentativas e custos estimados e apurados. Separar gasto com serviços de débito de créditos do usuário. Evitar guardar imagens, credenciais ou conteúdo pessoal nos registros de medição.

### 005 — Verificar efeitos externos separadamente

Na rodada 6, a rejeição local deve impedir chamadas externas. Uma falha posterior pode ter gerado gasto sem autorizar cobrança. Prática proposta — para cada caso de referência, definir separadamente o resultado esperado, a quantidade de chamadas externas, o gasto acumulado e a variação do saldo. Incluir vídeos inutilizáveis, falhas após uma chamada e consultas repetidas ao mesmo relatório. Não reutilizar vídeos pessoais como casos permanentes sem autorização específica.

### 006 — Testar limites combinados

Uma troca de lado altera o conjunto de golpes válidos, o denominador de recorrência e a cobrança. Caso proposto — vídeo com dois golpes antes da troca e oito depois. Esperar que apenas os dois primeiros golpes sustentem observações individuais, sem classificação de recorrência nem cobrança. Verificar que nenhuma imagem posterior entra na requisição externa.
