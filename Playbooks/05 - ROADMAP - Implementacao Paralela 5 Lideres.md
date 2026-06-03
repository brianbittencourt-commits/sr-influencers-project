# ROADMAP — Implementação Paralela dos 5 Líderes Woba no LinkedIn Top Voice Engine

**Owner:** Brian Bittencourt
**Versão:** 1.1 — 2026-05-15 (atualizado para incorporar Lead Magnets, Profile Optimization e mapeamento nominal Tier 1/2/3)
**Status:** Aprovação pendente, apresentar para o Brian antes do kickoff

---

## 1. Visão geral da malha

Estado atual e meta da malha de autoridade Woba no LinkedIn:

| Executivo | Cargo | Status atual | Status alvo 90 dias |
|---|---|---|---|
| Brian Bittencourt | VP Growth & Marketing | ✅ Em operação (piloto) | Operação madura |
| Roberta Vasconcellos | CEO | ✅ Playbook entregue, skill ativa | Em operação consistente |
| Pedro Vasconcellos | Founder/CPTO | 🔵 Playbook entregue | Em operação consistente |
| Lorena Puppo | VP People | 🔵 Playbook entregue | Em operação consistente |
| Rodrigo Silveira | CRO | 🔵 Playbook entregue | Em operação consistente |

**Resultado esperado da malha em 90 dias:**
- 5 perfis ativos publicando 3 posts/semana cada = **60 posts/mês** com voz Woba distribuída
- 75 comentários/dia agregados na malha (15 por executivo) = **2.250 comentários/mês**
- Cobertura completa do C-suite ENT brasileiro em territórios complementares
- Pipeline ENT acelerado via LinkedIn como canal sem mídia paga

---

## 2. Princípio de execução paralela

Brian escolheu "3 em paralelo" em vez de sequencial. Isso muda o playbook de implementação.

**Sequencial seria:** lançar Pedro → estabilizar → lançar Lorena → estabilizar → lançar Rodrigo.
**Paralelo é:** lançar os 3 ao mesmo tempo, com etapas comuns sincronizadas.

Trade-off assumido:
- **Ganho:** validação de playbook em 3 personas diferentes simultaneamente. 90 dias x 3 personas = 270 person-days de aprendizado vs. 90 sequenciais.
- **Custo:** carga operacional de Brian + Claude triplica nas primeiras 4 semanas. Precisamos blindar isso com batch operations.

**Mitigação da carga operacional:**
- Onboarding e setup compartilhado em uma única semana (semana 0).
- Reuniões de aprovação editorial em batch (1 sessão com cada executivo por semana, não diária).
- Drafts construídos em paralelo por Claude com Post Scoring automático.
- Brian aprova fit estratégico semanal único cobrindo os 5 executivos no mesmo bloco.

---

## 3. Roadmap por fases

### FASE 0 — Setup (Semana de 18–22 de maio de 2026)

**Objetivo:** Os 3 novos executivos cientes do programa, com baseline medido, perfis otimizados, Tier 1/2/3 mapeado nominalmente e skills prontas.

| Atividade | Owner | Quem entrega |
|---|---|---|
| Apresentação do programa para Pedro, Lorena, Rodrigo (call de 30min cada) | Brian | Brian + Claude |
| Cada executivo recebe o playbook + Master Template e revisa | Cada executivo | Confirmação por escrito |
| Reunião de calibração de voz (1h com cada executivo). Validar Enemy Positioning, territórios, voz | Claude + Brian | Brian conduz |
| Baseline atual medido via `virality-analyzer` para os 3 perfis | Claude | Relatório no `/Virality-Reports/` |
| Compromisso de cadência alinhado (3 posts/semana, dia de revisão) | Cada executivo | Confirmação por escrito |
| Banco inicial de 10 posts por executivo refinado e priorizado | Claude + executivo | 30 drafts no total |
| **Profile Optimization aplicado nos 3 perfis** (Headline, About, Featured, Banner) | Claude + executivo | 3 perfis atualizados |
| **Mapeamento nominal Tier 1/2/3** (substituir categorias por nomes concretos: top 10 por tier por executivo) | Claude + Brian + executivo | 3 listas nominais de 25–35 perfis cada |
| Decisão sobre ghostwriter dedicado vs. batch Claude | Brian | Decisão registrada |

**Critério de saída da Fase 0:** os 3 executivos confirmaram playbook + Enemy Positioning, perfis otimizados, listas nominais Tier 1/2/3 prontas, calendário de revisão semanal definido, banco inicial aprovado.

---

### FASE 1 — Skills + Lead Magnets (Semana de 25 a 29 de maio de 2026)

**Objetivo:** Skills de comentários criadas e testadas + primeiros 4 Lead Magnets de cada executivo produzidos e prontos pra publicar.

| Atividade | Owner | Output |
|---|---|---|
| Criar skill `linkedin-commenting-pedro` (clonando estrutura da `linkedin-commenting-roberta`) | Claude | Skill instalada |
| Criar skill `linkedin-commenting-lorena` | Claude | Skill instalada |
| Criar skill `linkedin-commenting-rodrigo` | Claude | Skill instalada |
| Teste de cada skill: rodar 5 comentários piloto com aprovação do executivo | Claude + executivo | Logs no `/Comments-Logs/` |
| Ajuste fino de voz em cada skill com base no piloto | Claude | Versão v1.1 de cada skill |
| Documentar cada skill no `/03-LinkedIn/Skills/README.md` | Claude | Atualização da lista |
| **Produzir os 4 primeiros Lead Magnets de cada executivo** (carrossel + PDF anexo) | Claude + ghostwriter/executivo | 12 lead magnets prontos |
| **Definir CTA e fluxo de entrega via DM** para Lead Magnets | Claude + Brian | Workflow documentado |

**Critério de saída da Fase 1:** 3 skills funcionando, voz validada por cada executivo, primeiros comentários publicados sem reedição, 12 Lead Magnets aprovados na fila.

---

### FASE 2 — Go-Live (Semana de 1 a 5 de junho de 2026)

**Objetivo:** Os 3 executivos publicando posts oficialmente + primeiro Lead Magnet de cada um no ar, malha de 5 ativa.

| Atividade | Owner |
|---|---|
| Cada executivo publica seu primeiro post oficial (escalonado entre seg/ter/qua) | Cada executivo |
| **Primeiro Lead Magnet de cada executivo publicado na quarta** (CTA "QUERO" ativo) | Cada executivo |
| **DMs disparados via skill** `linkedin-send-dms` para quem comentou "QUERO" | Claude |
| Engagement loop interno ativado: os outros 4 executivos comentam no post de cada um | Todos |
| Skill de comentários rodando diariamente (15/dia por executivo) | Claude |
| Daily check via Slack DM com status da malha | Claude |
| Reunião de retrospectiva semanal (sexta), review de performance e ajustes | Brian + Claude |

**Critério de saída da Fase 2:** 3 posts publicados por novo executivo na semana, 3 Lead Magnets publicados + DMs disparadas, comentários rodando, primeiros saves e threads medidos.

---

### FASE 3 — Ramp-up (Semanas de 8 de junho a 19 de julho de 2026 — 6 semanas)

**Objetivo:** Operação estabilizada, padrões emergentes, primeiros indicadores de tração.

| Atividade | Frequência | Owner |
|---|---|---|
| Cadência de 3 posts/semana mantida por cada executivo | Semanal | Cada executivo + Claude |
| Sessão de comentários estratégicos | Diária | Claude com aprovação executivo |
| Virality Report consolidado da malha | Semanal | Claude → Brian via Slack |
| Reunião de retrospectiva | Semanal (sexta) | Brian + Claude |
| Ajuste de territórios se algum executivo estiver canibalizando outro | Conforme | Brian |

**Pontos de decisão críticos nessa fase:**

- **Semana 4 (29 de junho):** primeiro review profundo. Se algum executivo está abaixo do benchmark (saves, threads, cadência), reajustar ou pausar.
- **Semana 6 (13 de julho):** review da segunda volta. Avaliar se algum playbook precisa de refactor estrutural.

---

### FASE 4 — Validação primeira janela (Semana de 31 de agosto a 6 de setembro de 2026 — 90 dias pós-go-live)

> **Nota sobre o timing:** 90 dias contados a partir do go-live (1 de junho) cai em 30/agosto. Validação na primeira semana imediatamente após esse marco. Se Brian preferir antecipar para "primeira janela operacional" (10 semanas pós-setup, semana de 27/julho), ajustar aqui.

**Objetivo:** Medir tração da malha completa e decidir próximos passos.

| Atividade | Output |
|---|---|
| Virality Report 90 dias por executivo | 5 relatórios individuais |
| Virality Report 90 dias da malha agregada | 1 relatório consolidado |
| Avaliação de KPIs vs. metas estabelecidas em cada playbook | Decisão por executivo |
| Retrospectiva estratégica com os 5 executivos juntos (60min) | Decisão sobre v2 |
| Atualização do Master Template com aprendizados | Versão 2.0 |

**Decisões a tomar ao final dos 90 dias:**

1. Quais playbooks precisam de v2?
2. Algum executivo deve sair do programa por baixa tração ou banda?
3. Adicionar 6º ou 7º executivo? Quem faria sentido?
4. A skill de comentários precisa de upgrades coletivos?
5. Newsletter Native (hoje só do Brian) deve ter spin-off de algum executivo?

---

## 4. Dependências críticas

| Dependência | Risco | Mitigação |
|---|---|---|
| Banda mental dos 3 executivos | Alto | Cadência de 3/semana (não 5) + revisão batch domingo |
| Permissão de clientes para cases do Rodrigo | Médio | 48h de buffer entre draft e publicação, lista pré-aprovada de cases |
| Brian como gargalo de aprovação semanal | Alto | Aprovação batch dos 5 executivos em 1 sessão semanal (60min) |
| Compliance/jurídico em posts de Lorena (RH) e Rodrigo (cliente) | Médio | Checklist de risco no Post Scoring + revisão extra quando aplicável |
| Voz personalizada não calibrada na primeira semana | Médio | Fase 1 de teste com 5 comentários por skill antes de escalar |

### 4.ter. Continuidade quando Brian está fora

Risco real: Brian é gargalo único de aprovação. Em viagem ou indisponível, malha trava.

**Mitigação:**
- Brian aprova banco de 5 dias úteis de antecedência (não 1 dia). Buffer de 5 dias mínimo.
- Em viagem longa (>5 dias úteis), delegar aprovação para Roberta nos posts Woba-institucionais e para o próprio executivo nos posts puramente pessoais.
- Skill `linkedin-commenting-[nome]` segue rodando — comentários têm matriz pré-aprovada, não exigem fiat semanal.
- Lead Magnets em produção continuam — só publicação aguarda aprovação.

### 4.bis. Bandwidth executivo total (visão de custo)

| Executivo | Horas/semana investidas |
|---|---|
| Brian (coordenação + criação próprio) | 4–6h |
| Roberta (revisão + posts próprios) | 2–3h |
| Pedro (revisão + posts próprios) | 2–3h |
| Lorena (revisão + posts próprios) | 2–3h |
| Rodrigo (revisão + posts próprios) | 2–3h |
| **TOTAL malha** | **12–18h executive time/semana** |

**Decisão pendente:** com ghostwriter dedicado, redução estimada para 6–9h/semana (Brian aprova em batch, executivos só revisam draft final). Sem ghostwriter, mantém ~15h/semana de tempo executivo. Brian decide na Fase 0.

---

## 5. Anti-padrões (o que NÃO fazer)

1. **Não usar a mesma voz nos 3 novos.** Cada um é diferente. Forçar tom uniforme mata autenticidade e canibaliza autoridade.
2. **Não publicar antes de baseline medido.** Sem baseline em virality-analyzer, não dá pra provar tração depois.
3. **Não pular Fase 1 (skills).** Skills criadas no ritmo da operação geram comentários genéricos e queimam autoridade.
4. **Não deixar engagement loop interno virar puxa-saco.** Os 4 outros comentam no post do quinto **com substância** (matriz 50/30/20). Comentário sem dado conta como ruído.
5. **Não acumular aprovação.** Se Brian fica sem revisar 7 dias, a malha trava. Aprovação semanal é não-negociável.
6. **Não rodar engagement loop sem desbloqueio jurídico.** Confirmar internamente que executivos podem comentar publicamente em posts uns dos outros sem que isso vire interpretação de orquestração inautêntica.

---

## 6. Calendário consolidado (visão executiva)

```
Semana | Fase                                  | Marco crítico
-------|---------------------------------------|------------------------------------------
18/05  | Fase 0 — Setup                        | Calls de apresentação com os 3 executivos
25/05  | Fase 1 — Skills + Lead Magnets        | 3 skills + 12 lead magnets prontos
01/06  | Fase 2 — Go-Live                      | Primeiros posts + lead magnets publicados
08/06  | Fase 3 — Ramp-up (semana 1)           | Cadência estabilizada
15/06  | Fase 3 — Ramp-up (semana 2)           | Engagement loop interno calibrado
22/06  | Fase 3 — Ramp-up (semana 3)           | Primeiros saves de framework subindo
29/06  | Fase 3 — Ramp-up (semana 4)           | 🚨 PRIMEIRO REVIEW PROFUNDO
06/07  | Fase 3 — Ramp-up (semana 5)           | Ajustes de territórios se necessário
13/07  | Fase 3 — Ramp-up (semana 6)           | Padrões emergentes consolidados
20/07  | Buffer/continuidade ramp              | Operação rodando, DMs entrando
27/07  | Buffer/continuidade ramp              | Mid-window check (opcional, mini-review)
03/08  | Continuidade ramp                     | Operação madura, lead magnets em escala
10/08  | Continuidade ramp                     | Métricas de NRR/inbound consolidadas
17/08  | Continuidade ramp                     | Preparação para review 90d
24/08  | Pré-validação                         | Coleta de dados finais, prep relatório
31/08  | Fase 4 — Validação 90 dias            | 🚨 VIRALITY REPORT 90 DIAS DA MALHA
07/09  | Pós-validação                         | Decisão sobre v2 do Master + próximos 90d
```

---

## 7. Métricas agregadas da malha (90 dias)

**Janela de medição:** 90 dias pós-go-live (1/jun a 30/ago/2026 = ~13 semanas operacionais).

| KPI | Meta agregada (5 executivos) | Math |
|---|---|---|
| Posts publicados | ~195 | 3 posts/sem × 5 exec × 13 sem |
| Lead Magnets publicados | 60 | 4/mês × 5 × 3 meses |
| Comentários publicados | ~6.750 | 15/dia × 5 × 90 dias |
| Saves agregados | 5.000+ | média 25/post × ~200 posts |
| DMs entrando via Lead Magnet ("QUERO") | 600+ | média 10/LM × 60 |
| Threads geradas (>20 réplicas) | 40+ | base: 1 thread forte a cada ~5 posts |
| DMs comerciais qualificadas entrando | 100+ | cumulativo, todos canais LinkedIn |
| Meetings ENT agendados via LinkedIn | 25+ | conversão estimada de DM → meeting |
| Followers novos agregados | +50% no total da malha | crescimento médio durante a janela |

---

## 8. Próximos passos imediatos (next 7 days)

- [ ] Brian aprova este roadmap v1.1
- [ ] Brian agenda calls de apresentação do programa para Pedro, Lorena, Rodrigo
- [ ] Brian envia para cada executivo o playbook respectivo + Master Template
- [ ] Brian decide sobre ghostwriter dedicado vs. batch Claude (afeta produção de Lead Magnets)
- [ ] Claude prepara `virality-analyzer` para rodar baseline dos 3 perfis na próxima semana
- [ ] Brian e Claude alinham o protocolo de aprovação batch semanal
- [ ] Discussão interna: legal/jurídico/compliance dos engagement loops, cases e Lead Magnets (especialmente para Rodrigo que toca cases reais)

---

## 9. Documentos relacionados

- `00 - MASTER PLAYBOOK TEMPLATE - Woba Executive Top Voice.md`
- `02 - PLAYBOOK - Pedro Vasconcellos (Founder CPTO).md`
- `03 - PLAYBOOK - Lorena Puppo (VP People).md`
- `04 - PLAYBOOK - Rodrigo Silveira (CRO).md`
- `LinkedIn Algorithm 2026 - Update Pack.md`
- `LinkedIn AI Growth Playbook - Brian Bittencourt.docx` (+ Addendum 2026)
- `LinkedIn Growth Playbook - Roberta Vasconcellos.docx` (+ Addendum 2026)
