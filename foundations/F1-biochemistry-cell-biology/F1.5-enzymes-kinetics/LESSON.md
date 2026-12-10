# F1.5 | Enzimas e cinética enzimática

Versão 1.0 | 2026-12-10 | P2: F1.1 e F1.2

## Pergunta central

Se as reações químicas já obedecem à termodinâmica, por que precisamos de enzimas para digerir alimentos, sintetizar proteínas e produzir ATP? A distinção fundamental é entre a possibilidade termodinâmica de uma transformação e sua velocidade.

**Objetivos:** explicar catálise e especificidade; distinguir energia livre de ativação, ΔG da reação e equilíbrio; interpretar velocidades iniciais, saturação, Km, Vmax e kcat; prever efeitos de inibição, pH, temperatura e concentração; reconhecer limites do modelo em metabolismo humano.

## 1. Catálise molecular

Enzimas são catalisadores biológicos, geralmente proteínas; há também RNAs catalíticos (ribozimas). Substrato é o reagente sobre o qual a enzima atua. O sítio ativo reúne grupos químicos em uma configuração que favorece uma transformação. A enzima pode mudar de conformação ao ligar o substrato. A especificidade não exige encaixe rígido nem exclusividade absoluta para uma molécula.

Uma reação passa por estados de alta energia livre. A energia livre de ativação (ΔG‡) corresponde à diferença entre reagente e estado de transição na direção considerada. A enzima oferece uma rota alternativa com barreira menor: orientação dos reagentes, estabilização de cargas e intermediários, catálise ácido-base ou covalente, por exemplo. É regenerada no ciclo catalítico, embora possa perder atividade ou ser degradada ao longo do tempo.

ΔG da reação compara estados inicial e final; ΔG‡ descreve a barreira cinética. Catalisador acelera as transformações direta e inversa sem mudar ΔG° ou a constante de equilíbrio da reação global nas mesmas condições. Não torna uma reação termodinamicamente desfavorável em favorável apenas por acelerar a reação. Acoplamento químico é outro processo (F1.6). [F1-S08, F1-S09]

Exemplo esquemático fictício, energias livres relativas em kJ/mol: A=0, B=−20, estado de transição sem catalisador=80 e com catalisador=40. As barreiras diretas são 80 e 40; as reversas, 100 e 60. ΔG A→B continua −20 em ambas. Não use esses números para calcular velocidade real sem conhecer o modelo cinético.

Equilíbrio dinâmico significa taxas direta e reversa iguais; não exige concentrações iguais. Estado estacionário metabólico é diferente: concentrações podem permanecer constantes apesar de entrada, consumo e fluxo líquido contínuos.

## 2. Cofatores e ambiente

Cofator é um componente não proteico necessário à atividade de determinada enzima, como íon metálico ou molécula orgânica. Coenzima designa um cofator orgânico; pode atuar como cosubstrato reciclado por outras reações ou ficar ligado à enzima. Apoenzima é a parte proteica sem cofator requerido; holoenzima é o complexo funcional.

Exemplos: Mg²⁺ participa de reações envolvendo ATP; vitaminas B2 e B3 originam flavinas e nicotinamida dinucleotídeos, tratados em F1.7. Isso explica necessidade bioquímica, mas não demonstra benefício de suplementação em pessoa com ingestão adequada.

Mudanças de pH alteram protonação dos grupos catalíticos e dos substratos; temperatura altera movimento molecular, conformação e estabilidade. Perda de atividade não prova automaticamente desnaturação. O pH ótimo é dependente de enzima, substrato e condições experimentais; não há pH universal para toda digestão. [F1-S08, F1-S31]

## 3. Da concentração à velocidade inicial

Considere o modelo simples de um substrato:

E + S ⇌ ES → E + P

E = enzima livre; S = substrato; ES = complexo; P = produto. k1 e k−1 são constantes de associação e dissociação; kcat descreve a etapa catalítica no esquema simples. A concentração total de sítios catalíticos ativos é [E]T = [E]+[ES].

Velocidade inicial v0 é a inclinação inicial da concentração de produto versus tempo, após o transitório inicial de ligação e antes de depleção importante de substrato ou acúmulo relevante de produto. Por exemplo, se a concentração de P aumenta de 0 a 6 µmol/L em 30 s num trecho linear, v0 = 0,2 µmol/L/s = 12 µmol/L/min.

A aproximação de Michaelis-Menten pressupõe, no modelo usado aqui, uma reação simples, produto reverso desprezível durante a medida, substrato em excesso relativo à enzima e quase estado estacionário do complexo ES. Estado estacionário de ES não significa que toda reação atingiu equilíbrio. [F1-S25]

## 4. Equação de Michaelis-Menten

v0 = Vmax × [S] / (Km + [S])

Vmax = kcat × [E]T

No esquema simples acima, Km = (k−1 + kcat)/k1.

- Km: concentração de substrato que dá metade de Vmax no modelo; unidade de concentração. Não é sempre a constante de dissociação Kd = k−1/k1. A aproximação Km ≈ Kd requer kcat muito menor que k−1.
- Vmax: velocidade limite para a quantidade de enzima ativa do ensaio; unidade concentração/tempo.
- kcat: número de ciclos catalíticos por sítio ativo por unidade de tempo sob saturação; unidade s⁻¹.
- kcat/Km: eficiência catalítica aparente no regime de baixa concentração de substrato; unidade M⁻¹s⁻¹ quando Km está em M.

Se [S] é muito menor que Km, a velocidade cresce aproximadamente em proporção a [S]. Se [S] é muito maior que Km, aproxima-se de Vmax. Saturação é assintótica, não um degrau. Mantidas as outras condições, dobrar a quantidade de enzima ativa dobra Vmax, não Km. [F1-S25]

### Exemplo resolvido (dados fictícios)

Vmax=12 µmol/L/min, Km=2 mmol/L, [E]T=0,20 µmol/L.

| [S] (mmol/L) | v0 (µmol/L/min) | Fração de Vmax |
|---:|---:|---:|
| 0,5 | 2,4 | 20% |
| 2 | 6 | 50% |
| 8 | 9,6 | 80% |
| 18 | 10,8 | 90% |

kcat = 12/0,20 = 60 min⁻¹ = 1 s⁻¹. Km = 0,002 M; kcat/Km = 500 M⁻¹s⁻¹. O numerador e denominador de [S]/(Km+[S]) devem ter a mesma unidade. Não confundir Vmax com kcat; não extrapolar diretamente uma concentração no tubo de ensaio para gramas ingeridas.

Ajuste de curvas: valores experimentais têm incerteza. Estime parâmetros por regressão não linear das velocidades iniciais e examine resíduos e condições do ensaio. Uma transformação por recíprocos pode distorcer pesos dos erros. Para conhecer parâmetros, uma única medida não é suficiente.

## 5. Inibição reversível e regulação

Para um mecanismo simples de Michaelis-Menten e concentração livre de inibidor mantida, os padrões ideais são:

| Padrão | Ligação do inibidor | Km aparente | Vmax aparente |
|---|---|---|---|
| Competitivo | E e substrato mutuamente exclusivos | aumenta | igual |
| Incompetitivo (uncompetitive) | apenas ES | diminui | diminui na mesma proporção |
| Não competitivo puro | E e ES com igual afinidade | igual | diminui |
| Misto | E e ES com afinidades diferentes | aumenta ou diminui | diminui |

Competição não exige que os dois ligantes ocupem exatamente a mesma região física. Não competitiva pura é um caso especial de inibição mista. Inibição irreversível ou dependente do tempo exige modelos adicionais. [F1-S26]

Exemplo fictício: controle Km=2 mM e Vmax=12 µM/min; inibidor A eleva Km aparente para 6 mM, sem alterar Vmax. A 2 mM, v=12×2/8=3 µM/min, contra 6 do controle. Inibidor B mantém Km=2 mM e reduz Vmax para 6 µM/min: também resulta em 3 nessa concentração. Uma única concentração não distingue os mecanismos. A 18 mM, A resulta em 9, B em 5,4, controle em 10,8 µM/min.

Enzimas regulatórias podem responder a ligantes em sítios distintos, modificações covalentes, localização, disponibilidade de cofatores e quantidade de proteína. Alosteria é alteração funcional por ligação/regulação em outra região; não é sinônimo de inibição não competitiva pura. Cooperatividade pode produzir curvas sigmoides, inadequadas ao modelo simples. Feedback ocorre quando um produto ou sinal posterior modula uma etapa anterior.

## 6. Aplicação à digestão e ao exercício

Lactase catalisa a hidrólise da lactose; uma redução de atividade pode limitar o processamento sob determinadas condições. Isso não permite deduzir sintomas, ingestão tolerada ou diagnóstico sem fisiologia e evidência clínica (F2/D3). No músculo, o fluxo de uma via depende de várias enzimas, substratos, produtos, transporte, demanda de ATP e regulação. A maior atividade de uma enzima isolada não implica proporcional aumento do fluxo total nem melhor desempenho.

Caso integrador: um extrato muscular tem Vmax maior para certa reação após treinamento. Isso pode indicar mais enzima ativa ou alteração de propriedades catalíticas, mas o ensaio precisa normalização, condições comparáveis e avaliação de incerteza. Não é medida direta de produção de ATP in vivo ou prova causal de benefício nutricional.

**Síntese:** catalisador muda a trajetória e a velocidade, não o equilíbrio; saturação e inibição são modelos condicionais. Diferencie capacidade catalítica de fluxo fisiológico. Consulte RUBRIC.md e ../SOURCE_INDEX.md.
