# D1.11 | Monitoramento longitudinal e integração
2026-12-10 | D1-A04 | Educação científica e desenho de avaliação, não vigilância de peso, algoritmo de dieta ou acompanhamento clínico. P2: D1.1–D1.10/F3.12.
Objetivos: formular pergunta, distinguir sinal/ruído/viés, calcular tendências e mudança detectável, combinar medidas independentes de energia, composição e função, testar hipóteses concorrentes e reconhecer condições em que monitorar deve cessar.

## 1. Pergunta antes do instrumento
Monitorar significa observar variáveis repetidamente para responder questão definida; não coletar tudo possível. Estabelecer desfecho relevante, período e condição comparável, qualidade e custo do método, consentimento e risco. Peso é variável de massa, não indicador único de estado energético ou saúde. Desfechos de função: performance de tarefa padronizada, percepção de recuperação, sintomas e carga externa/interna; nenhum isoladamente demonstra adequação de EI. Dados clínicos exigem profissional. 
| Pergunta | Observações úteis (em contexto profissional/pesquisa) | Não concluir |
|---|---|---|
| O gasto mudou? | calorimetria comparável, DLW na mesma janela, carga e atividade | wearable mede TEE exato |
| Reservas/composição mudaram? | desfecho apropriado e precisão local, contexto hídrico, massa quando justificada | FFM=músculo |
| O desempenho mudou? | teste específico, condições, treinamento, erro e recuperação | potência relativa determina prova |
| A exposição pode ser prejudicial? | sintomas, contexto de alimentação e carga, avaliação clínica | diagnóstico por índice, aparência ou peso |
| Dados são coerentes? | janela comum, unidade, fonte, erro, hipótese concorrente | correlação implica causa |

S44 evidencia que desempenho, massa e marcadores de recuperação podem divergir. S33/S37 colocam saúde e privacidade antes de medidas corporais. Em quem tem risco de transtorno alimentar, pressão por peso ou desconforto, evitar coleta de peso/calorias e encaminhar conforme necessidade. Não existe frequência obrigatória. Em pesquisa, registrar protocolo e dados sintéticos/desidentificados; no repositório não publicar dados de saúde ou identificáveis.

## 2. Série temporal: tendência e ruído
Modelo observacional y_t=μ_t+u_t+b_t+ε_t: tendência latente μ, flutuação biológica u (água, glicogênio, conteúdo GI, inflamação), viés do método b e erro aleatório ε. Calibração reduz alguns erros, não toda variação biológica. Média móvel de k observações M_t=(Σ y_{t-j})/k, j=0..k−1, suaviza variação de alta frequência mas gera atraso e autocorrelação por sobreposição. Mediana resiste a extremos, não corrige tendência ou viés. Omissão de dias não é zero; valores ausentes podem não ser ao acaso. Não preencher dado faltante por conveniência. Reportar janela, número de medidas e condições diferentes. 
Série simulada, para análise de pesquisa e não rotina pessoal:
| Janela | Observações de massa (kg) | Média kg | SD amostral kg |
|---|---|---:|---:|
| A | 75,0; 75,4; 74,9; 75,2; 75,1; 75,3; 75,0 | 75,129 | 0,180 |
| B | 75,3; 75,4; 75,8; 75,0; 75,5; 75,2; 75,4 | 75,371 | 0,250 |
Δmédia=0,243 kg (0,323% relativo a A). Comparar só primeira medida de A à terceira de B daria +0,8 kg; isso é seleção de pontos e mistura ruído com mudança. Se observações fossem independentes, SE da diferença de médias=√(s_A²/7+s_B²/7)=0,116 kg. Essa hipótese raramente é defensável em série diária; SE não representa erro de mudança de tecido nem IC causal. Autocorrelação positiva reduz informação efetiva, e hidratação persistentemente diferente produz mudança de nível que não desaparece com média. Modelo de regressão y=α+βt+ε pode estimar inclinação, mas requer exame de resíduos, mudanças de regime e unidade (kg/d ou kg/semana). Não transformar inclinação de massa em kcal/d sem modelo de partição.
 
## 3. Mudança detectável e mudança relevante
Para duas medidas independentes com erro normal e SEM constante, LSC95=1,96√2 SEM. SEM 0,35 kg de LST → LSC 0,97 kg. Se LST +0,6 kg, não supera limiar de mudança detectável no exemplo, mas isso não prova ausência de mudança. Se +1,2 kg, supera o ruído aleatório estimado, mas pode incluir água ou viés de preparação. Relevância é magnitude ligada a pergunta de saúde/performance, não LSC ou p. A referência 4C também tem erro; S28 em atletas encontrou limites individuais amplos de mudanças FM entre modelos mesmo com médias relativamente próximas. Não usar LSC de outro laboratório, instrumento ou BMD. 
Em estudo com grupos, Δtratamento−Δcontrole é contraste de mudança; dois p-valores separados não testam interação. Exemplo fictício de potência: A 300→315 W, B 300→310 W; contraste +5 W. Se IC95% do contraste [−8,+18] W, dados compatíveis com efeitos pequenos negativos e positivos; não demonstram diferença nem equivalência. Equivalência requer margem relevante predefinida e IC apropriado. Para monitoramento individual, erro de teste, aprendizado, motivação e condições do teste importam.

## 4. Reconstrução de gasto e balanço sem dupla contagem
Caso fictício de laboratório: período A: RMR equivalente a 1600 kcal/d, TEF estimada 230, EAT líquido 550 e NEAT 320 → TEE 2700. Período B: VO₂ 0,24 L/min e VCO₂ 0,19 L/min em teste estável; Weir abreviado dá 1,15598 kcal/min e 1664,61 kcal/d de RMR equivalente (D1.4). Se TEE por DLW=2850 e TEF estimada 250, PAEE residual≈935,39 kcal/d. Não somar EAT/NEAT novamente; não inferir que PAEE residual mede atividade. Suponha EEE líquido de sessão agregado 800 (vs 600 em A, em outra definição/estimativa de EEE); compare convenções e janelas antes de usar. Se EI estimada=2700 em ambos e FFM=60 kg, EA ilustrativa A=35,00 e B=31,67 kcal/kg FFM/d; EB A=0 e B=−150 kcal/d. Essa diferença não diagnostica LEA/REDs nem prescreve ingestão. Para consistência de fronteira, se A EAT líquido é 550 e EEE estimado 600, a discrepância deve ser investigada e não resolvida pela média: métodos, janelas, base de repouso e erro podem diferir. 
Se SD(EI)=150 e SD(TEE)=120 independentes, SD(EB)=√(150²+120²)=192,09; intervalo de erro aproximado ±376,50 kcal/d (normalidade, sem viés). EB estimado −150 não estabelece sinal verdadeiro. Calorimetria e DLW são medidas indiretas distintas, estimativas de relógio não são equivalentes. S02 e S01 mostram por que mudanças de gasto e reservas devem ser modeladas; equação EER é prior populacional, não valor verdadeiro individual.
 
## 5. Hipóteses concorrentes, não algoritmo automático
Cenário de pesquisa: massa aproximadamente estável, LST sobe 0,6 kg (SEM 0,35), teste de força melhora, atleta relata pior recuperação e há aumento de carga recente. EI relatada e wearable sugerem saldo positivo. Explicações compatíveis:
- remodelamento de tecido e adaptação neural; evidência de espessura muscular/volume e teste padronizado poderia ajudar, LST não prova hipertrofia;
- água/glicogênio, inflamação e erro de composição; repetir somente se houver benefício, sob condições comparáveis e sem manipular hidratação;
- TEE subestimado, EI superestimada ou janelas incompatíveis; verificar gross/net, porções e método, sem acusar relato;
- deficiência energética problemática, recuperação insuficiente ou causa clínica não energética; peso e desempenho isolados não excluem, encaminhar se sinais persistentes.
Se sinais de risco forem presentes, a próxima ação não é testar uma restrição, aumentar treino ou exigir dados corporais; priorizar avaliação. Dados faltantes não autorizam concluir ausência de problema. A hipótese mais simples é a mais testável, não necessariamente a verdadeira. Usar contraste temporal, medidas com erros diferentes e pergunta clínica apropriada. 
S23/S24: estimativa de adaptação depende de método e balanço. S25: aumento de atividade sem queda de REE em curto prazo; não inferir supressão por residual. S28: erro longitudinal de composição, não prova de ausência de mudança. S44: ganhos dentro de condição não demonstram superioridade, alterações de saúde podem não acompanhar performance. Essas evidências apoiam raciocínio multivariável, não comprovam eficácia de uma frequência de monitoramento ou protocolo particular.
 
## 6. Comunicação de incerteza e fluxo de decisão
1. Definir objetivo observável e benefício; excluir situações em que coleta pode prejudicar.
2. Verificar dados: unidade, equipamento/versão, janelas, estado energético, treino, hidratação, erro/LSC e ausências.
3. Separar observação (medida ou relato), estimativa (modelo) e inferência (hipótese); especificar grau de certeza e alternativas.
4. Comparar com contexto e evidência pertinente, não com ideal estético; desfecho clínico e segurança prevalecem.
5. Se incerteza relevante e coleta justificada, buscar medida independente ou desenho mais adequado. Se risco, interromper raciocínio de mudança corporal e encaminhar. Não automatizar ajustes calóricos a partir de uma tendência, não usar medidas compulsivas.
Exemplo de relatório de pesquisa fictício: “A mudança média de massa foi +0,24 kg entre duas janelas curtas; a composição não apresentou mudança de LST detectável sob o erro local. O método de gasto tem incerteza suficiente para alterar sinal do balanço. A força melhorou, mas o desfecho de recuperação piorou. Não é possível identificar alteração de músculo ou adequação energética com esses dados; o contexto clínico deve ser avaliado.” 
Privacidade: não registrar dietas, medidas ou sintomas de pessoas reais no GitHub. Sem dados de aluno em avaliação ativa. O tutor deve gerar dados fictícios e critérios antes da tentativa. 
## 7. Síntese e recuperação ativa cumulativa
Reconstruir fronteiras D1.1–D1.3, equações/métodos D1.4–D1.5, resíduos D1.6, compartimentos e erro D1.7–D1.8, EA/segurança D1.9 e comparadores D1.10. Tarefa inédita: interpretar série com valores faltantes e covariáveis, calcular mudança e incerteza, formular pelo menos duas hipóteses testáveis, explicar o que não pode ser inferido e decidir se avaliação adicional é justificável. Cumulativa opcional do blueprint; nenhuma prova ou domínio inferidos por concluir produção. Fontes S01/S02/S23–S25/S28/S33/S37/S44, claims C30–C32 no [índice](../SOURCE_INDEX.md). D2 retomará turnover e adequação proteica sem confundir energia com aminoácidos.
