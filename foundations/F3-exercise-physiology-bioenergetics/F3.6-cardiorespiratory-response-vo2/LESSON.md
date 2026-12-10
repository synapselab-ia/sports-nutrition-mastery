# F3.6 | Resposta cardiorrespiratória, cinética de VO₂ e eficiência

Versão 1.0 | 2026-12-10 | P2: F3.1, F2.5, F2.6

## Pergunta central

Dois atletas com o mesmo VO₂máx necessariamente sustentam a mesma velocidade ou potência? Não: a resposta depende da entrega e utilização de O₂, da velocidade com que o metabolismo oxidativo responde, da economia e da fração sustentável da capacidade.

**Objetivos:** aplicar princípio de Fick e balanço de O₂; explicar ajustes cardiovasculares/respiratórios e limitações; modelar cinética de VO₂ e déficit inicial; distinguir VO₂pico e VO₂máx, métodos de avaliação e incerteza; calcular economia e eficiência sem extrapolar medidas.

## 1. Cadeia de oxigênio e resposta integrada

O₂ passa da atmosfera ao alvéolo, sangue arterial, capilares, interstício e mitocôndria. A ventilação e difusão mantêm gradientes; hemoglobina transporta grande parte do conteúdo; débito e distribuição entregam O₂; extração e capacidade oxidativa permitem uso. F2.5/F2.6 detalham cada componente.

Em exercício dinâmico, comando neural, reflexos e hiperemia funcional aumentam FC, contratilidade e fluxo muscular. Retorno venoso e enchimento modulam volume sistólico; perfusão cutânea e ambiente também competem por capacidade circulatória. Ventilação ajusta-se à produção de CO₂, pH, comando e feedback. Em muitos adultos saudáveis a função cardiovascular é determinante importante da capacidade máxima; isso não significa limitação cardíaca exclusiva: atleta altamente treinado, altitude, massa muscular recrutada, função pulmonar, Hb e estado clínico alteram a cadeia. [F23-S117]

Fick sistêmico em estado estacionário: VO₂=DC×(CaO₂−CvO₂)×10, DC em L/min e conteúdos em mL/dL. Entrega=DC×CaO₂×10. Extração fracional=VO₂/entrega. Amostra venosa mista deve representar retorno sistêmico; uso regional exige fluxo e veia daquele leito.

Exemplo fictício: FC 160/min, VS 110 mL → DC=17,6 L/min. CaO₂=19, CvO₂=5 mL/dL → entrega=3344 mL/min, VO₂=2464 mL/min, extração=73,68%. Para massa de 70 kg, 35,2 mL/kg/min. Outro cenário: DC=20, diferença=12, VO₂=2400 mL/min. Mais débito não garante maior consumo. Não interpretar os exemplos como medida máxima real.

Pulso de O₂=VO₂/FC; no primeiro exemplo=15,4 mL/batimento. Pela equação é VS×diferença arteriovenosa com unidades consistentes, não medida direta de VS. Alterações de extração mudam o pulso de O₂. Da mesma forma, SpO₂ não informa Hb ou débito.

## 2. Ventilação, troca e avaliação dinâmica

VE=VT×f; VA aproxima-se de (VT−VD)×f (F2.6). Com aumento de intensidade, frequência e volume corrente variam; trabalho respiratório pode tornar-se importante. V/Q e difusão podem limitar oxigenação em alguns contextos. A elevação de VCO₂ durante esforço intenso inclui efeitos de tamponamento e estoques de CO₂. Equivalentes ventilatórios VE/VO₂ e VE/VCO₂ descrevem litros de ventilação por litro de gás trocado, não eficiência mecânica. VE=60 L/min, VO₂=2,0, VCO₂=1,8 → 30 e 33,3 L/L, respectivamente. Não confundir VE/VCO₂ em um ponto com inclinação de regressão ao longo de teste. Unidades STPD/BTPS devem seguir convenção do equipamento.

## 3. Cinética do VO₂ em transição

Ao iniciar carga constante, demanda energética muda rapidamente e VO₂ pulmonar responde com atraso. A primeira fase cardiodinâmica reflete em parte mudanças de fluxo e transporte de sangue aos pulmões. A fase fundamental (fase II) aproxima-se do aumento do consumo muscular com atraso de trânsito e contribuições sistêmicas; não é medida muscular instantânea exata. Em intensidades acima do primeiro limiar pode aparecer componente lento, elevação adicional de VO₂ apesar de potência externa constante. O comportamento depende do domínio de intensidade, explicado em F3.7. [F23-S113, F23-S114]

Modelo monoexponencial da fase fundamental, para t≥TD:
VO₂(t)=VO₂base+A×[1−exp(−(t−TD)/τ)].

A é amplitude em L/min, TD atraso temporal, τ constante de tempo. Após τ além do atraso, 63,2% da amplitude; após 3τ, cerca de 95%. Não confundir τ com tempo até máximo ou estado estável total. Ajuste real pode exigir múltiplas transições, exclusão da fase I e tratamento de ruído; não extrair τ de um ponto isolado.

Exemplo idealizado sem atraso (TD=0): baseline=0,5 L/min; A=1,5; τ=30 s. Aos 30 s VO₂≈1,448; aos 60 s≈1,797; aos 90 s≈1,925 L/min; assíntota=2,0. Se τ=15 s, aos 30 s VO₂≈1,797. Um ajuste mais rápido reduz déficit inicial para mesma demanda ideal.

Déficit de O₂ do modelo = integral da diferença entre demanda constante de 2 L/min e VO₂ observado. Para TD=0 e τ em segundos:
D(T)=A×(τ/60)×(1−exp(−T/τ)) L.
A=1,5, τ=30 s, T=120 s → 0,736 L; limite T→∞=0,75 L. τ=15 s → limite 0,375 L. Não é mensuração direta de energia anaeróbia total: estoques de gases, demanda estimada, eficiência e contribuição de vias não oxidativas condicionam o método. A revisão Poole/Jones (S113, resumo) liga cinética rápida a menor perturbação para dada demanda; não estabelece intervenção universal.

No domínio pesado, o componente lento pode levar a estado estável tardio acima da previsão inicial. No severo, VO₂ tende a crescer sem estabilização antes da intolerância ou de atingir máximo, se a duração permite. Fadiga, alterações de recrutamento e custo contrátil contribuem; não atribuir todo componente lento exclusivamente a fibras tipo II. EPOC é consumo de O₂ acima de referência na recuperação, com múltiplos processos (PCr, temperatura, ventilação, metabolismo); não igualar numericamente ao déficit inicial ou supor efeito grande e duradouro em emagrecimento.

## 4. VO₂máx, VO₂pico e qualidade de medida

VO₂pico é o maior valor medido em uma janela definida em determinado teste. VO₂máx é a capacidade máxima de consumo de O₂ no contexto da modalidade e condições, cuja obtenção precisa de evidência. Platô de VO₂ apesar de aumento de carga é um critério clássico, porém ausência de platô pode decorrer de protocolo, média e duração. FC prevista por idade, RER alto e esforço percebido são critérios auxiliares, não prova isolada de máximo.

Teste cardiopulmonar de exercício (CPET) utiliza medidas respiratórias, ECG/FC e carga, entre outras. Rampas e degraus têm cinéticas diferentes; velocidade e potência no final da rampa não são equivalentes à potência sustentável. Calibração de gases/fluxo, atraso de amostragem, vazamentos, familiarização, motivação, modalidade e janela de média importam. O documento ARTP 2021 (S115) é referência técnica, não autorização para autoaplicação de teste máximo. A revisão de Stickland et al. (S117) é clínica; usá-la para princípios fisiológicos, não pontos de corte de doença. Teste máximo exige contexto, triagem e supervisão adequada; dor torácica, síncope ou sintomas graves durante esforço exigem avaliação médica.

Revisão sistemática/metanálise de 2021 (F23-S116): 80 estudos, 1680 adultos aparentemente saudáveis (473 mulheres), 54 estudos na metanálise. Diferença média agrupada de 0,03 L/min entre valores máximos obtidos no CPET e fase de verificação (IC95% −0,01 a 0,06). Concordância média não demonstra equivalência individual; protocolos e precisão variam. A fase de verificação pode fornecer suporte adicional, mas necessidade não é universal. Não transformar P>0,05 em prova de igualdade.

Exemplo: pico inicial 3,40 L/min e verificação 3,48 L/min → diferença +0,08, ou 2,35% do primeiro. Interpretar diante da variabilidade do equipamento e protocolo, sem aplicar arbitrariamente 2% ou 5% como regra universal. Reportar janela de média e se máximo foi sustentado por critérios.

## 5. Valores absolutos, relativos e escalonamento

VO₂ absoluto em L/min; relativo à massa em mL/kg/min. A=3,5 L/min e 70 kg →50; B=4,0 L/min e 90 kg →44,44. A tem maior valor relativo, B maior absoluto. Perder massa com VO₂ absoluto constante eleva valor relativo, sem provar aumento da capacidade absoluta. Relação por kg pode favorecer comparações em modalidades com transporte de massa, mas não corrige perfeitamente composição, altura ou escala não linear. Modelo alométrico VO₂/massa^b exige expoente empiricamente sustentado, não universal.

## 6. Economia e eficiência

Economia descreve custo de O₂/energia para determinada velocidade ou potência submáxima em condições comparáveis. Em corrida a 12 km/h (=0,2 km/min), VO₂ relativo de 40 mL/kg/min →200 mL/kg/km. Outro corredor com 36 →180. Menor custo de O₂ pode indicar melhor economia, mas se mistura de substratos difere, custo energético não é exatamente proporcional a VO₂. Inclinação, vento, terreno, calçado e protocolo importam.

Eficiência mecânica bruta = potência externa/potência metabólica total. Exemplo de cicloergômetro, 200 W, VO₂=2,50, VCO₂=2,25 L/min em condição estável. Weir abreviado (F3.5) =12,341 kcal/min; convertendo 1 kcal=4184 J, 12,341×4184/60≈860,58 W. Eficiência bruta≈23,24%. Se repouso estimado 1,20 kcal/min, potência metabólica incremental=(12,341−1,20)×4184/60≈776,90 W; eficiência líquida≈25,74%. Não combinar definições em comparações. Eficiência delta = Δpotência externa/Δpotência metabólica entre cargas adequadas; por exemplo 150→200 W, metabolismo 650→850 W, delta=25%. Não supor linearidade fora da faixa.

Em corrida plana não é adequado estimar trabalho externo simplesmente por massa×gravidade×distância horizontal; energia mecânica interna/externa e elasticidade tornam definição de eficiência mais difícil. Economia é medida prática distinta. A eficiência de musculação intermitente não é inferida de uma taxa de VO₂ instantânea; recuperação e energia não oxidativa importam.

## 7. Aplicação e síntese

Maior VO₂máx pode ampliar capacidade oxidativa, mas desempenho depende também de intensidade sustentável, economia, cinética, tarefa, disponibilidade de substrato e condições ambientais. Alimentação não corrige isoladamente limitação de transporte de O₂; uma hipótese sobre ferro, carboidrato ou suplemento precisa de evidência específica e contexto (D/A). Não diagnosticar deficiência pelo VO₂ ou pulso de O₂.

**Síntese:** Fick integra entrega e extração; cinética descreve resposta no tempo; pico/máximo exigem critérios; economia e eficiência têm denominadores distintos. Consulte RUBRIC.md e [índice integrado](../../F2_F3_SOURCE_INDEX.md).
