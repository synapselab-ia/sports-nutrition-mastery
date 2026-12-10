# F2 | Auditoria de encerramento da produção

2026-12-10 | PASS interno com ressalvas | Não equivale a revisão científica externa ou validação de aprendizagem.

## Escopo e método

Revisão de base 6a40f340a140d984b93434eb0266f8e97837f9e8. Recuperadas as sete aulas anteriores, rubricas e relatórios QA; conferidos objetivos/seções, alinhamento curricular, pontuação de rubricas, presença de QA e referências identificadas. Novas três unidades elaboradas com pesquisa externa e verificação quantitativa. Conferência pós-commit exigida antes de atualizar main. A auditoria das sete unidades anteriores é estrutural e de coerência; não é nova revisão linha a linha ou validação integral de todas as fontes.

| Unidade | Cobertura principal | Status de produção |
|---|---|---|
| F2.1 | homeostase, controle, compartimentos e balanços | APPROVED interno |
| F2.2 | eixos endócrinos, fluxos e respostas hormonais | APPROVED interno |
| F2.3 | digestão, absorção, fígado e saciedade | APPROVED interno |
| F2.4 | músculo, contração, força e tipos de fibra | APPROVED interno |
| F2.5 | circulação, microcirculação e entrega | APPROVED interno |
| F2.6 | ventilação, gases, Hb e Fick | APPROVED interno |
| F2.7 | rim, água, eletrólitos e ácido-base | APPROVED interno |
| F2.8 | adiposo, lipólise, adipocinas e integração hepática | APPROVED interno |
| F2.9 | potencial de ação, sinapse, autonômico, apetite e sono | APPROVED interno |
| F2.10 | calor, troca, compensabilidade e integração sistêmica | APPROVED interno |

## Coerência e avaliação

- Dez unidades com LESSON/RUBRIC/QA_REPORT. Todas as rubricas locais totalizam 100 pontos e contêm erros críticos. Blueprint cumulativo preservado: 100 pontos em cinco blocos, meta interna 85, mínimo 70% por bloco, sem erro crítico. Questões inéditas sob demanda, não banco fixo.
- P2 são anteriores às respectivas unidades em ordem topológica. F2.9 não exige F2.8 como P2: sinais de adipocinas definidos localmente. F2.10 integra F2.2–F2.9. Sem gate F0/NotebookLM.
- Escalas coerentes: F1 molecular; F2 órgãos/integração; F3 vias energéticas e exercício; D/A recomendações e aplicações condicionadas à evidência.
- Balanços distinguem concentração/quantidade, pressão/fluxo, entrega/consumo, lipólise/oxidação, suor/evaporação e marcador/desfecho. Dados didáticos fictícios não são metas ou diagnósticos.
- Cálculos novos reexecutados: {"adipose":60,"release":35,"reserve":-20,"mass":5.6000000000000005,"liver":3,"potentials":[-94.97166163444189,-76.45607937456347],"latencyMs":20,"sleep":-3780,"heat":[60,160],"deltaT":0.2938775510204082,"evap":[400,200],"ereq":[360,460],"dc":[14,13.175],"dcChange":-5.892857142857144,"water":-0.6,"sodium":724.5,"evapJoint":300}.
- Aulas anteriores mantêm aprovação interna histórica; nenhum domínio ou prova do aluno presumido.

## Ressalvas e dívida científica

- Referências históricas e didáticas não substituem pesquisa atual de eficácia/segurança. S73/S76 incluem evidência animal; S75 amostra pequena e exposição aguda; S81/S82 duração e população específicas; S84 só resumo/legendas acessados.
- Índice integrado possui 87 registros ao término deste lote, incluindo referências reutilizadas e três pendências de acesso F3 (S21/S22/S24). Não são 87 publicações integralmente lidas ou independentes.
- Nenhuma revisão humana independente, validação empírica de rubricas, avaliação com estudante ou revisão sistemática própria foi realizada.
- A literatura de termorregulação específica teve bloqueios; a fonte S87 acessível complementa os fundamentos físicos; a unidade utiliza fontes acessíveis para fundamentos, com limites registrados. D6/A devem atualizar diretrizes específicas e evidências de intervenções; não usar exemplos fictícios como recomendações.
- Não foi feita auditoria bibliográfica integral das sete aulas antigas. Manter possibilidade de correções pontuais futuras.

## Decisão

Encerrar produção F2 com PASS interno e ressalvas. F3.1–F3.4 constituem o próximo lote; não bloquear por aprendizagem. Preservar registros de estudo e atualizar checkpoint após verificar commit e main.
