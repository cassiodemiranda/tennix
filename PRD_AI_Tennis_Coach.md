# PRD — AI Tennis Coach

**Versão:** 1.0  
**Status:** Proposta inicial para validação  
**Produto:** Treinador pessoal de tênis com inteligência artificial  
**Público-alvo:** Tenistas amadores  
**Plataforma inicial:** Aplicação web responsiva

## 1. Visão do produto

Democratizar o acesso à orientação técnica personalizada no tênis, utilizando inteligência artificial para analisar vídeos, compreender o perfil do jogador e acompanhar sua evolução esportiva.

## 2. Problema

Tenistas amadores enfrentam dificuldades para identificar erros técnicos, avaliar sua evolução, escolher equipamentos adequados e obter orientações personalizadas fora das aulas presenciais.

## 3. Proposta de valor

**Grave alguns minutos do seu jogo e descubra como se tornar um tenista melhor.**

O foco é o desenvolvimento individual e contínuo do jogador, em vez de estatísticas de partidas completas.

## 4. Público-alvo

- Tenistas iniciantes, intermediários e avançados.
- Participantes de campeonatos amadores.
- Jogadores que desejam evoluir tecnicamente ou treinam sem acompanhamento frequente.

## 5. Jornada do usuário

1. Criar uma conta.
2. Configurar o perfil esportivo.
3. Cadastrar equipamentos.
4. Selecionar o golpe.
5. Enviar um vídeo curto.
6. Receber análise personalizada.
7. Consultar recomendações e exercícios.
8. Enviar novos vídeos e acompanhar a evolução.

## 6. Escopo do MVP

### RF01 — Perfil do jogador

Idade, nível técnico, experiência, mão dominante, backhand de uma ou duas mãos, estilo de jogo, frequência de treino, dificuldades e objetivos.

### RF02 — Equipamentos

Marca e modelo da raquete, peso, tamanho da cabeça, padrão de encordoamento, marca e modelo da corda e tensão. Utilizar como contexto, sem atribuir automaticamente erros ao equipamento.

### RF03 — Upload de vídeo

Enviar vídeos gravados pelo celular, selecionar golpe, informar contexto e consultar status do processamento. Inicialmente, priorizar vídeos de até dois minutos com posicionamento padronizado da câmera.

### RF04 — Análise técnica com IA

Inicialmente, analisar forehand: preparação, rotação corporal, posicionamento dos pés, equilíbrio, transferência de peso, movimento do braço, finalização e consistência, quando observáveis. Indicar quando a qualidade do vídeo impede avaliação confiável.

### RF05 — Relatório personalizado

- Resumo do desempenho e pontos fortes.
- Oportunidades de melhoria e trechos do vídeo que sustentam as observações.
- Até três recomendações prioritárias e exercícios práticos.
- Sugestões de equipamentos, quando pertinentes.
- Limitações da análise.

### RF06 — Histórico e evolução

Armazenar datas, golpes, recomendações, indicadores observáveis e comparações entre vídeos em condições semelhantes.

## 7. Priorização

| Funcionalidade | Prioridade |
|---|---|
| Cadastro e autenticação | P0 |
| Perfil esportivo | P0 |
| Equipamentos | P0 |
| Upload | P0 |
| Análise de forehand | P0 |
| Relatório personalizado | P0 |
| Histórico | P0 |
| Comparação automática de evolução | P1 |
| Backhand e saque | P1 |
| Chat com treinador virtual | P1 |
| Recomendação avançada de equipamentos | P1 |
| Gamificação | P2 |
| Análise em tempo real | P2 |
| Análise tática de adversários | P2 |

P0: obrigatório para o MVP. P1: evolução após validação. P2: expansão futura.

## 8. Arquitetura tecnológica sugerida

| Camada | Tecnologia |
|---|---|
| Frontend | Next.js + TypeScript |
| Backend | Python + FastAPI |
| Banco de dados | PostgreSQL |
| Processamento de vídeo | FFmpeg + OpenCV |
| Rastreamento corporal | MediaPipe Pose |
| Detecção de objetos, se necessária | YOLO |
| IA multimodal | GPT ou Gemini |
| Armazenamento | Storage compatível com S3 |
| Processamento assíncrono | Fila de tarefas |

### Pipeline

1. Receber e validar vídeo.
2. Identificar segmentos relevantes.
3. Extrair quadros e pontos corporais.
4. Identificar movimentos associados ao golpe.
5. Combinar observações com perfil.
6. Gerar recomendações com IA.
7. Associar recomendações a trechos do vídeo.
8. Armazenar e disponibilizar relatório.

Permitir substituir modelos de IA sem reconstruir a aplicação.

## 9. Requisitos não funcionais

Interface responsiva, processamento assíncrono, proteção de dados pessoais, criptografia em trânsito e armazenamento, exclusão de vídeos mediante solicitação, consentimento para tratamento de imagens, controle de custos, transparência sobre limitações e ausência de diagnósticos médicos ou biomecânicos conclusivos sem avaliação profissional.

## 10. Indicadores de sucesso

Metas experimentais, ainda não comprovadas.

| Indicador | Meta inicial |
|---|---:|
| Tenistas no piloto | 20 |
| Avaliação positiva | ≥ 80% |
| Concordância técnica com professores | ≥ 80% |
| Segunda análise em 30 dias | ≥ 40% |
| Processamento por vídeo | Até 5 minutos |

A concordância deverá ser avaliada por professores com critérios previamente definidos.

## 11. Roadmap

- **Fase 0 — Prova de conceito:** vídeos reais de forehand, modelos multimodais, rastreamento corporal, relatórios experimentais e validação com professores.
- **Fase 1 — MVP:** aplicação web, perfil, equipamentos, processamento automático, relatórios e histórico.
- **Fase 2 — Personalização:** evolução, backhand, saque, treinador conversacional e planos de treino.
- **Fase 3 — Expansão:** gamificação, partidas, inteligência tática, professores, academias e aplicativos móveis.

## 12. Modelo de negócio a validar

Análises gratuitas limitadas, assinatura, pacotes avulsos e licenciamento para professores e academias. Precificação após validação de valor e custos.

## 13. Riscos e hipóteses

| Risco | Mitigação |
|---|---|
| Recomendações incorretas | Validação com professores e indicação de incerteza |
| Ângulo inadequado | Guia de gravação |
| Custo elevado | Vídeos curtos e extração seletiva |
| Baixa recorrência | Histórico e evolução |
| Concorrência com SwingVision | Desenvolvimento individual |
| Recomendações inadequadas de equipamentos | Separar observações de hipóteses |

## 14. Diferencial estratégico

**Perfil + Equipamentos + Técnica + Histórico + Objetivos**

Construir conhecimento estruturado sobre cada tenista e oferecer recomendações contextualizadas sustentadas por observações confiáveis.

## 15. Critério de validação

Demonstrar que tenistas identificam oportunidades reais de melhoria, aplicam recomendações tecnicamente fundamentadas e percebem valor suficiente para retornar. Priorizar a comprovação de que a IA ajuda o tenista a jogar melhor.

## Apêndice — Hipóteses discutidas posteriormente

- Vídeos de até cinco minutos, a validar em relação ao limite inicial de dois minutos.
- Motor próprio de análise com MediaPipe, Python e OpenCV; IA generativa para interpretação contextualizada.
- Custo hipotético de R$ 0,50 por análise, ainda não medido.
- Assinatura de US$ 1,99/mês com cinco análises como cenário de referência.
- Créditos avulsos: R$ 5 por duas análises, como hipótese.
- Publicidade recompensada e afiliados como receitas complementares.
- Cenário de escala: 10 mil pagantes, até 50 mil análises mensais, objetivo de margem de 40%, incluindo infraestrutura, API, taxas e impostos aplicáveis.
- Nome comercial ainda não definido.
