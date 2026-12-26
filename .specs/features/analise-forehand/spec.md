# Tennix — Especificação do MVP 0.2

**Estado** — Entrevista concluída. Aguarda aprovação formal. Implementação não autorizada.

## Problem Statement

O tenista intermediário precisa reconhecer padrões no próprio forehand durante partidas reais. O Tennix deve transformar uma gravação curta em exemplos visuais e orientações que ele consiga aplicar no próximo treino.

## Goals

- Completar localmente o fluxo de login, envio, análise, consulta e PDF em português brasileiro.
- Sustentar cada correção com evidência do jogador certo e respeitar R$ 0,50 por análise em APIs de IA.
- Validar primeiro com o próprio tenista. Antes de comercializar, avaliar utilidade e concordância com professores. As metas experimentais do PRD não são critérios de entrega.

## Out of Scope

| Funcionalidade | Motivo |
|---|---|
| Autocadastro, perfil esportivo e equipamentos | Entrada reduzida a credenciais e lateralidade |
| Histórico permanente, evolução e comparações | Resultados temporários por 24 horas |
| Outros golpes, estatísticas de partida, chat, marcações e câmera lenta | Primeira versão focada em forehand e imagens |
| Pagamentos, assinaturas, internacionalização completa e nuvem | Piloto local com créditos manuais |

## Must never

| # | Risco a impedir | Criterion |
|---|---|---|
| N1 | Expor dados de outra conta | AC-02 |
| N2 | Enviar vídeo completo, áudio ou material sem consentimento ou validação local | AC-12, AC-13, AC-30 |
| N3 | Misturar jogadores após troca de lado | AC-28 |
| N4 | Inventar correções sem evidência ou emitir diagnóstico médico | AC-03, AC-04, AC-39 |
| N5 | Cobrar em duplicidade, em falha ou sem relatório elegível | AC-15, AC-17, AC-34 |
| N6 | Ultrapassar o teto de IA, inclusive em novas tentativas | AC-16 |
| N7 | Conservar arquivos expirados ou reutilizar imagens sem autorização específica | AC-10, AC-36 |

## External behavior

| Dependência | Verified by | Evidence |
|---|---|---|
| IA externa aceita imagens e dados técnicos dentro de limites previsíveis de custo, repetição e retenção | assumed | E1 blocks — provedor ainda não escolhido. Verificar preços, cotas, limites de saída, cobrança em falha e retenção antes de integrar. |

## Assumptions & Open Questions

**Open questions:** E1 blocks — viabilidade do provedor externo ainda não verificada. O teto de custo continua obrigatório. As 53 perguntas de produto foram respondidas.

## Answers

- Q1 — "1-B" — AC-40
- Q2 — "2-A" — AC-40
- Q3 — "3-opção B, mas sem cadastro, perfil sportivo e equipamentos" — AC-09 / Out of Scope
- Q4 — "4-B" — AC-04
- Q5 — "5 = A 6 =" — AC-18
- Q6 — "6 = c" — AC-20
- Q7 — "7 = 5" — AC-19
- Q8 — "8 = A" — AC-20
- Q9 — "9 = C" — AC-13
- Q10 — "10 = por hr, sem histórico" — AC-10 / Out of Scope
- Q11 — "11 = A" — AC-20
- Q12 — "12 = A" — AC-18
- Q13 — "13 = A" — AC-21
- Q14 — "14 = B (nas próximas versões evoluímos isso)" — AC-04
- Q15 — "15 = C" — AC-06
- Q16 — "16 = B" — AC-21
- Login — "Obs: add logins, criando neste momento usuário e senha manualmente via banco" — AC-26
- Q17 — "17 = D\" — AC-22
- Q18 — "18 = C\" — AC-05
- Q19 — "19 = D\" — AC-06
- Q20 — "20 = B\" — AC-07
- Q21 — "21 = C\" — AC-23
- Q22 — "22 = B" — AC-08
- Q23 — "23 = A\" — AC-09
- Q24 — "24 = E\" — AC-24
- Q25 — "25 = B\" — AC-25
- Q26 — "26 = B\" — AC-09
- Q27 — "27 = E\" — AC-10
- Q28 — "28 = A\" — AC-16
- Q29 — "29 = D+E\" — AC-11
- Q30 — "30 = A\" — AC-26
- Q31 — "31 = B" — AC-12
- Q32 — "32 = E\" — AC-27
- Q33 — "33 = D\" — AC-23
- Q34 — "34 = D\" — AC-14
- Q35 — "35 = D, importante a aplicação validar antes de chamar a api da IA se o vídeo esta bom para análise\" — AC-13
- Q36 — "36 = D\" — AC-40
- Q37 — "37 = C, com relatório gerado\" — AC-17
- Q38 — "38 = D\" — AC-16
- Q39 — "39 = D" — AC-16
- Q40 — "40 =A\" — AC-23
- Q41 — "41 =A\" — AC-17
- Q42 — "42 =B\" — AC-28
- Q43 — "43 =B\" — AC-19
- Q44 — "44 =C, mas depois precisamos ver que tamanhos os vídeos tem ficado\" — AC-29
- Q45 — "45 = A\" — AC-30
- Q46 — "46 =B\" — AC-31
- Q47 — "47 =D\" — AC-32
- Q48 — "48 =D,  com inspirações em wilbledom a catedral do tenis\" — AC-33
- Q49 — "49 =A" — AC-32
- Q50 — "50 =A\" — N1–N7, AC-02, AC-03, AC-04, AC-10, AC-12, AC-13, AC-15, AC-16, AC-17, AC-28, AC-30, AC-34, AC-36, AC-39
- Q51 — "51 =A\" — AC-42, AC-13
- Q52 — "52 =A\" — AC-14, AC-43
- Q53 — "53 =A\" — AC-19, AC-33, AC-38, AC-41, AC-44, AC-45, AC-46

## User Stories

Os identificadores AC são estáveis. WHEN indica o evento, IF a exceção, WHILE o estado e SHALL o comportamento obrigatório. Os catálogos F01–F14 e REL01–REL11 estão no [contexto](context.md).
### P1 — Acesso e envio

Quero enviar uma partida com minha conta e indicar minha mão dominante.

**Acceptance Criteria**

1. **AC-01** IF não houver sessão ativa THEN Tennix SHALL exigir login antes do envio.
2. **AC-02** IF outra conta solicitar vídeo, status, relatório, imagem ou PDF THEN Tennix SHALL negar acesso.
3. **AC-26** WHEN uma conta criada manualmente no banco usar sua senha vigente THEN Tennix SHALL permitir acesso apenas se a conta estiver ativa.
4. **AC-41** WHEN o jogador sair ou a conta for desativada THEN Tennix SHALL invalidar a sessão.
5. **AC-18** WHEN o jogador abrir o envio THEN Tennix SHALL mostrar o guia de câmera em tripé atrás da linha de fundo e exigir a seleção destro ou canhoto.
6. **AC-19** WHEN o jogador selecionar um vídeo legível THEN Tennix SHALL aceitar para triagem MP4 ou MOV de até 300 segundos e 1.000.000.000 bytes inclusive.
7. **AC-29** IF formato, duração, leitura ou tamanho forem inválidos THEN Tennix SHALL indicar o limite violado antes da análise.
8. **AC-30** IF faltar consentimento para tratamento e envio externo de imagens selecionadas ou confirmação de autorização dos terceiros filmados THEN Tennix SHALL bloquear o envio.
9. **AC-11** IF a conta estiver sem saldo ou já tiver análise ativa THEN Tennix SHALL rejeitar nova análise sem débito, inclusive em envios simultâneos.

**Independent Test** — Usar duas contas e arquivos nos limites de duração e tamanho.

### P1 — Triagem e análise

Quero avaliar somente meus forehands, entendendo os limites da gravação.

**Acceptance Criteria**

1. **AC-20** WHEN receber uma partida THEN Tennix SHALL identificar automaticamente somente os forehands do jogador próximo conforme a lateralidade informada.
2. **AC-28** WHEN ocorrer a primeira troca de lado THEN Tennix SHALL excluir desde o início da troca até o fim do vídeo de contagens, evidências e chamadas externas.
3. **AC-42** IF a identidade do jogador se tornar ambígua THEN Tennix SHALL limitar a análise ao trecho anterior seguro.
4. **AC-13** IF a triagem local não encontrar um forehand aproveitável THEN Tennix SHALL rejeitar o vídeo com motivo e orientação de regravação, sem chamada externa nem débito.
5. **AC-12** WHEN solicitar análise externa THEN Tennix SHALL enviar somente imagens selecionadas e dados técnicos após aprovação local.
6. **AC-27** WHEN houver golpes aproveitáveis THEN Tennix SHALL limitar o resultado a observações individuais com 1–2 golpes, parcial com 3–4 e consolidado com 5 ou mais quando houver evidência suficiente.
7. **AC-23** WHEN houver problema observado THEN Tennix SHALL aplicar as faixas de recorrência de context.md usando o denominador observável de cada fundamento.
8. **AC-03** IF faltar evidência de um fundamento THEN Tennix SHALL omitir correções para ele.
9. **AC-39** WHEN produzir orientações THEN Tennix SHALL excluir diagnósticos médicos e conclusões biomecânicas definitivas.

**Independent Test** — Usar uma partida anotada com troca de lado e um vídeo sem golpe observável.

### P1 — Processamento e créditos

Quero acompanhar o progresso e pagar apenas pelo resultado elegível.

**Acceptance Criteria**

1. **AC-25** WHILE a análise estiver ativa Tennix SHALL mostrar progresso percentual entre 0 e 99, reservando 100 para relatório disponível.
2. **AC-09** WHEN o jogador retornar após fechar o navegador depois do envio THEN Tennix SHALL mostrar o progresso ou resultado da mesma análise enquanto o serviço local permanecer ativo e o resultado estiver vigente.
3. **AC-16** IF o gasto acumulado mais o custo máximo da próxima chamada superar R$ 0,50 THEN Tennix SHALL permitir apenas uma solicitação reduzida que preserve evidências mínimas e caiba no saldo ou encerrar sem débito se inviável.
4. **AC-15** IF ocorrer falha local, indisponibilidade ou resposta externa inválida sem relatório utilizável THEN Tennix SHALL encerrar sem consumir crédito.
5. **AC-17** WHEN disponibilizar resultado parcial ou individual THEN Tennix SHALL cobrar uma única vez por análise, um crédito somente com três ou mais forehands analisados e pelo menos uma recomendação fundamentada, cobrando zero nos demais casos.
6. **AC-34** WHEN disponibilizar relatório completo THEN Tennix SHALL debitar exatamente um crédito por análise, mesmo diante de conclusão repetida.
7. **AC-35** WHEN reabrir ou baixar um resultado THEN Tennix SHALL preservar o saldo.
8. **AC-24** WHEN terminar uma tentativa THEN Tennix SHALL registrar duração, tamanho em bytes, resultado e custo de API acumulado sem imagens ou credenciais para revisar o limite de 1 GB com vídeos reais.
9. **AC-44** IF uma chamada externa falhar THEN Tennix SHALL encerrar a tentativa sem repetir a chamada automaticamente.
10. **AC-45** WHEN a tentativa terminar em falha THEN Tennix SHALL oferecer novo envio manual com indicação da causa.

**Independent Test** — Simular duas solicitações simultâneas, falha da API e orçamento de R$ 0,49 com próxima chamada de R$ 0,02.

### P1 — Relatório e treino

Quero entender os acertos e praticar as correções prioritárias.

**Acceptance Criteria**

1. **AC-05** WHEN abrir o relatório THEN Tennix SHALL mostrar REL01 e permitir expandir e recolher REL02 a REL11.
2. **AC-21** WHEN gerar REL05 THEN Tennix SHALL classificar cada fundamento F01–F14 como adequado, precisa melhorar ou insuficiente para avaliar.
3. **AC-14** WHEN gerar REL11 THEN Tennix SHALL indicar confiança geral e individual, explicando limitações e como ajustar a gravação.
4. **AC-43** WHEN contabilizar execuções observáveis por fundamento THEN Tennix SHALL indicar insuficiência com zero, confiança baixa com 1–2, média com 3–4 e alta com 5 ou mais, sem converter cobertura em probabilidade de acerto.
5. **AC-04** WHEN destacar um acerto ou erro THEN Tennix SHALL exibir imagem representativa do golpe correspondente.
6. **AC-06** WHEN consolidar oportunidades THEN Tennix SHALL destacar até três correções priorizando recorrentes e manter todas as demais consultáveis.
7. **AC-22** WHEN explicar um problema THEN Tennix SHALL traduzir a observação técnica em linguagem didática com sua possível consequência.
8. **AC-07** WHEN sugerir exercício THEN Tennix SHALL especificar objetivo, execução, repetições e erros comuns.
9. **AC-08** WHEN o usuário selecionar Baixar PDF THEN Tennix SHALL entregar o relatório com todas as seções e imagens, inclusive as recolhidas.

**Independent Test** — Abrir um relatório com seis oportunidades e comparar a visualização recolhida ao PDF.

### P1 — Privacidade e resultados

Quero acessar meus relatórios temporários e poder excluí-los antes do prazo.

**Acceptance Criteria**

1. **AC-37** WHEN a tentativa terminar em sucesso, rejeição ou falha THEN Tennix SHALL excluir o vídeo original e os arquivos temporários não usados no resultado.
2. **AC-31** WHEN abrir resultados THEN Tennix SHALL listar todos os relatórios da conta com menos de 24 horas desde a geração, indicando o prazo restante.
3. **AC-10** WHEN um relatório completar 24 horas com o serviço ativo THEN Tennix SHALL excluir relatório, imagens e PDF gerenciado pela aplicação.
4. **AC-38** WHEN o titular confirmar a exclusão antecipada THEN Tennix SHALL excluir o resultado e seus arquivos associados.
5. **AC-36** IF não houver autorização específica THEN Tennix SHALL impedir reutilização de imagens para testes ou treinamento.
6. **AC-46** WHEN reiniciar após desligamento THEN Tennix SHALL excluir resultados expirados antes de permitir qualquer consulta.

**Independent Test** — Gerar dois resultados com uma hora de diferença e observar cada expiração.

### P1 — Experiência e validação

Quero usar o Tennix pelo celular e avaliar se as orientações ajudam no treino.

**Acceptance Criteria**

1. **AC-32** WHEN o jogador acessar o produto THEN Tennix SHALL apresentar o nome Tennix e todo o fluxo e PDF em português brasileiro.
2. **AC-33** WHEN visualizar o fluxo em 360, 768 ou 1440 px THEN Tennix SHALL preservar os controles sem rolagem horizontal e seguir a direção visual de context.md.
3. **AC-40** WHEN o responsável avaliar o piloto THEN a revisão SHALL registrar utilidade para o tenista intermediário primeiro por avaliação pessoal e posteriormente por comparação com professores, separando as duas etapas.

**Independent Test** — Revisar a jornada em celular e desktop com um relatório conhecido.

## Differences from the source

R3.17 inclui autenticação e criação manual de contas. Permanecem fora o autocadastro, o perfil esportivo (RF01) e os equipamentos (RF02). O relatório não pode depender desses dois últimos cadastros.

R2.7 adota a hipótese de cinco minutos do apêndice. R2.10 adia o RF06.

## Sources

- PRD_AI_Tennis_Coach.md v1.0
- Entrevista, rodadas 1 a 7 e revisão final Q50–Q53. Ver context.md.
- Wimbledon — non-binding - user: "48 =D,  com inspirações em wilbledom a catedral do tenis". Referência de atmosfera, sem reprodução de marca.

