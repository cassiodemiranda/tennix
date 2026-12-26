# Análise de forehand — contexto

Versão 0.2 para aprovação. Ver spec.md para os critérios.

## Feature Boundary

O tenista intermediário envia um vídeo e recebe orientações sustentadas por momentos observáveis do forehand. A primeira entrega inclui o fluxo funcional completo até a consulta do resultado.

## Decisions

As respostas R1.1 a R1.4 estão em spec.md. O uso pessoal precede a comercialização. O jogador não precisa cadastrar conta, perfil esportivo ou equipamentos.

R2.5 — O jogador pretende gravar com celular em tripé atrás da linha de fundo. Esse é o ângulo de referência do piloto.

R2.6 a R2.10 — Partida real de até cinco minutos, com identificação automática de forehands, análise condicionada à qualidade e sem histórico.

R3.11 a R3.16 — O tenista informa a mão dominante e recebe uma análise consolidada do jogador mais próximo, com exemplos em imagens e classificação qualitativa.

R3.17 — O jogador recebe credenciais de uma conta criada manualmente no banco. O login não altera a decisão de excluir o histórico. Requisito de segurança proposto para a criação manual de contas — armazenar somente o hash da senha, sem gravar a senha em texto puro.

## Fundamentals

| ID | Fundamento |
|---|---|
| F01 | Posição de espera |
| F02 | Split step |
| F03 | Movimentação e ajuste dos pés |
| F04 | Preparação antecipada da raquete |
| F05 | Rotação dos ombros e quadril |
| F06 | Flexão dos joelhos |
| F07 | Distância entre corpo e bola |
| F08 | Ponto de contato com a bola |
| F09 | Transferência de peso |
| F10 | Trajetória da raquete |
| F11 | Equilíbrio corporal |
| F12 | Finalização do movimento |
| F13 | Recuperação após o golpe |
| F14 | Consistência entre execuções |

## Report

R4.17 a R4.22 — Relatório técnico e didático, disponível na aplicação e em PDF.

| ID | Conteúdo |
|---|---|
| REL01 | Resumo geral |
| REL02 | Quantidades de forehands identificados e analisados |
| REL03 | Pontos fortes |
| REL04 | Oportunidades de melhoria, distinguindo ocorrências pontuais, ocasionais e recorrentes |
| REL05 | Avaliação qualitativa dos 14 fundamentos |
| REL06 | Imagens que sustentam as observações |
| REL07 | Possíveis consequências dos erros |
| REL08 | Recomendações de correção |
| REL09 | Exercícios com objetivo, execução, repetições e erros comuns |
| REL10 | Até três prioridades para o próximo treino, com preferência para padrões recorrentes |
| REL11 | Limitações e confiabilidade da análise |

## Operations

R5.23 a R5.31 — A execução local admite IA externa nos limites definidos em spec.md. Fechar o navegador após o envio não interrompe a análise. Isso pressupõe que o computador e o processamento local continuem ativos. O prazo de 24 horas começa na geração do relatório. Cópias baixadas pelo usuário ficam sob seu controle.

## Quality and billing

R6.32 a R6.39 — Separar a aptidão do vídeo antes da chamada externa, a suficiência das evidências por fundamento e o direito de debitar um crédito após gerar o relatório. Uma análise sem débito ainda pode gerar gasto de API.

Parâmetros iniciais ajustáveis — verificar localmente leitura e duração, iluminação, enquadramento, visibilidade do jogador próximo e presença de forehands aproveitáveis. Rejeitar se nenhum golpe permitir avaliação. Com 1–2 golpes, limitar a observações individuais. Com 3–4, emitir relatório parcial. A partir de 5, consolidar quando houver evidência suficiente.

Parâmetro inicial ajustável por fundamento — exigir 5 execuções observáveis antes de classificar frequência. Para problemas observados, usar a proporção sem arredondar. Abaixo de 30% é pontual, de 30% até menos de 60% é ocasional, a partir de 60% é recorrente. Com amostra menor, mostrar apenas contagens. Exemplo — 3 ocorrências em 5 execuções observáveis entre 10 golpes representam 60%.

## Round 7

Q40–Q42 — As faixas acima são ajustáveis após validação. Com 3 ou mais golpes e ao menos uma recomendação sustentada por imagem, o relatório parcial disponível custa um crédito. Desconsiderar todo o vídeo a partir da primeira troca de lado, inclusive para determinar a amostra cobrável.

Q43–Q46 — MP4 e MOV, até 1 GB provisoriamente. Revisar a distribuição de tamanhos de vídeos reais, incluindo rejeitados por tamanho. Consentimento, autorização de terceiros, exclusão antecipada e proibição de reuso sem autorização específica. Disponibilizar todos os resultados das últimas 24 horas, sem comparação histórica.

Q47–Q49 — Tennix em português brasileiro, com outros idiomas previstos para o futuro. Visual esportivo premium e minimalista inspirado em Wimbledon. Proposta de identidade própria com verde profundo, marfim, acentos violeta e títulos serifados. Priorizar a leitura das imagens e recomendações no celular.

## Final review

- Q50 — Salvaguardas N1–N7 de spec.md confirmadas.
- Q51 — Se houver dois possíveis jogadores próximos ou perda de identidade, usar só o trecho seguro anterior. Sem golpe aproveitável nesse trecho, rejeitar localmente.
- Q52 — Para cada fundamento, contar golpes com evidência legível. Confiança alta com 5 ou mais, média com 3–4 e baixa com 1–2. Zero implica insuficiente para avaliar. Proposta adicional para revisão — para consistência, exigir ao menos dois golpes. A confiança geral é a mediana inferior das 14 classificações ordenadas (7ª). Essa régua experimental mede cobertura, sem estimar probabilidade de acerto. Priorizar por recorrência, depois confiança e por fim ordem F01–F14.
- Q53 — Limite de 1 GB decimal (1.000.000.000 bytes), 24 horas desde a geração e exclusão antes de reabrir resultados expirados após desligamento. Login inválido mantém a tela com erro genérico. Logout encerra sessão. Desativação revoga acesso. Em falha, mostrar causa e liberar novo envio manual. Sem repetição externa automática. Confirmar exclusão, permitir cancelar mantendo dados. Lista vazia orienta novo envio. Durante carregamento, indicar espera e evitar duplo envio. Validar em 360, 768 e 1440 px com rolagem vertical. Somente ângulo traseiro previsto no piloto.
- E1 — Verificar com o provedor futuro o limite de custo por chamada e tratamento de dados. Prever hash de senhas, criptografia em trânsito e armazenamento e registros sem conteúdo pessoal. O prazo local não comprova exclusão pelo provedor.

## Billing examples

| Golpes aproveitáveis | Resultado | Créditos |
|---|---|---|
| 0 | Rejeição local | 0 |
| 2 | Observações individuais | 0 |
| 3 | Parcial sem recomendação fundamentada | 0 |
| 3 | Parcial com uma recomendação fundamentada | 1 |
| 5 | Completo disponível | 1 |
| 5 | Falha antes da entrega | 0 |

## Decision register


- R1.1 — Resolver uma necessidade pessoal como tenista e posteriormente comercializar o produto.
- R1.2 — Atender inicialmente tenistas intermediários.
- R1.3 — Entregar um MVP funcional de ponta a ponta com envio de vídeo, análise automatizada e relatório. R2.10 retira o histórico.
- R1.4 — Oferecer análise qualitativa com evidências visuais localizadas no vídeo.
- R2.5 — Gravação com celular em tripé atrás da linha de fundo.
- R2.6 — Analisar trechos de partidas reais.
- R2.7 — Limite de cinco minutos por vídeo (interpretação da resposta numérica).
- R2.8 — Identificar automaticamente os forehands e ignorar os demais golpes.
- R2.9 — Avaliar somente aspectos observáveis, explicitar limitações se a análise for parcial e orientar nova gravação se não houver evidência suficiente.
- R2.10 — Sem histórico permanente nesta versão.
- R3.11 — Analisar somente o jogador mais próximo da câmera. Usar o trecho anterior à primeira troca de lado.
- R3.12 — Antes do envio, o jogador informa se é destro ou canhoto. Essa escolha vale para o vídeo.
- R3.13 — Considerar os 14 fundamentos listados em context.md, conforme a visibilidade de cada um.
- R3.14 — Apresentar imagens extraídas do vídeo como evidência. Marcações e câmera lenta ficam para versões futuras.
- R3.15 — Consolidar a análise com exemplos representativos de acertos e erros.
- R3.16 — Classificar cada fundamento como “adequado”, “precisa melhorar” ou “insuficiente para avaliar”, sem nota numérica.
- R3.17 — Exigir login com usuário e senha para acessar a análise. Criar contas manualmente via banco, sem cadastro público.

- R4.17 — Usar linguagem técnica e didática, explicando o significado das observações e suas possíveis consequências.
- R4.18 — Exibir resumo inicial e seções expansíveis, cobrindo REL01 a REL11 de context.md.
- R4.19 — Destacar até três correções prioritárias e manter as demais disponíveis para consulta.
- R4.20 — Descrever objetivo, execução, repetições e erros comuns de cada exercício.
- R4.21 — Distinguir ocorrências pontuais de padrões recorrentes e priorizar estes últimos.
- R4.22 — Disponibilizar o relatório na aplicação e para download em PDF.

## Operations

- R5.23 — Executar o MVP inicialmente no computador do usuário.
- R5.24 — Priorizar qualidade e medir o tempo real de processamento. Os cinco minutos sugeridos no PRD são uma referência experimental.
- R5.25 — Exibir barra de progresso com percentual.
- R5.26 — Continuar a análise após o fechamento do navegador e permitir recuperar o resultado ao retornar.
- R5.27 — Excluir o vídeo original após o processamento. Disponibilizar relatório e imagens por 24 horas, sem histórico permanente.
- R5.28 — Limitar o custo das APIs de IA a R$ 0,50 por análise. Viabilidade ainda não demonstrada.
- R5.29 — Atribuir créditos manualmente pelo banco e permitir no máximo uma análise em andamento por conta.
- R5.30 — Criar contas, alterar senhas e desativar usuários manualmente pelo banco.
- R5.31 — Limitar o envio a serviços externos de IA a imagens selecionadas e dados técnicos extraídos.

## Quality and billing

- R6.32 — Permitir amostras pequenas e limitar as conclusões à quantidade de forehands aproveitáveis.
- R6.33 — Classificar a recorrência por faixas, considerando apenas os golpes observáveis para cada fundamento.
- R6.34 — Apresentar confiança qualitativa geral e por fundamento, separada da avaliação técnica.
- R6.35 — Antes da primeira chamada à API de IA, validar localmente se o vídeo permite análise. Explicar limitações e orientar nova gravação quando faltar evidência.
- R6.36 — Começar pela avaliação pessoal do responsável pelo produto e posteriormente validar com professores.
- R6.37 — Debitar um crédito somente após gerar o relatório. Para relatório parcial, exigir também amostra mínima e recomendações úteis. Aplicar Q41.
- R6.38 — Aplicar o teto inicialmente às APIs de IA. Evoluir posteriormente para custo operacional completo.
- R6.39 — Reduzir o custo preservando a qualidade mínima. Se isso for inviável dentro do teto, interromper sem consumir crédito.


