# F3.1 | Demanda energética e sistemas de ATP

Versão 1.0 | 2026-12-10 | P2: F2.1, F2.4, F1.6, F1.7

## Pergunta central
Como um músculo realiza uma contração explosiva quando a produção mitocondrial ainda está aumentando? Por que o mesmo músculo consegue trabalhar por horas em potência inferior? A resposta está na integração de fontes de ressíntese de ATP, não na troca abrupta de um sistema por outro.

**Objetivos:** relacionar trabalho, potência, ATP e energia livre; distinguir estoque, taxa e capacidade; explicar creatina quinase, adenilato quinase, glicólise e fosforilação oxidativa; calcular balanços de ATP e recuperação de PCr; interpretar medidas e estimativas de contribuição energética sem transformar curvas populacionais em prescrição individual.

## 1. Demanda e acoplamento

ATP é intermediário químico, não o combustível alimentar armazenado em larga quantidade. Miosina ATPase, SERCA e Na⁺/K⁺-ATPase são exemplos de consumidores durante contração e recuperação (F2.4). A hidrólise global ATP + H₂O → ADP + Pi possui ΔG dependente de atividades, pH, temperatura e magnésio. O trabalho decorre do acoplamento molecular a essa reação, não da ruptura de uma ligação isolada.

Para força constante alinhada ao movimento, trabalho externo W=F×d; potência externa P=W/t. Em ciclismo a 250 W por 120 s, trabalho externo=30 kJ. Supondo eficiência mecânica bruta fictícia constante de 25% (trabalho externo/energia metabólica total), energia metabólica estimada=120 kJ, potência metabólica=1000 W. Não é possível inferir número de ATP a partir desses valores sem definir energia livre efetiva, acoplamento, outros custos e fronteira. Isometria pode consumir ATP apesar de trabalho externo zero. Eficiência bruta, líquida e delta são medidas distintas (F3.6).

Estoque de ATP é quantidade em um instante; taxa de utilização é quantidade por tempo; capacidade de ressíntese é total fornecido sob condições definidas. O fluxo metabólico real pode permanecer abaixo da capacidade máxima. Em um pool, dATP/dt=Jressíntese−Jutilização. Se taxas forem grandes e semelhantes, concentração muda pouco apesar de turnover elevado. Não confundir manutenção de concentração com ausência de esforço.

## 2. Fosfocreatina e creatina quinase

A creatina quinase (CK) catalisa, em representação bioquímica convencional:

PCr + ADP + H⁺ ⇌ creatina + ATP.

A PCr transfere um grupo fosforila ao ADP; uma molécula de PCr consumida pela reação direta gera uma molécula de ATP. O sentido depende do estado energético e das atividades. Durante demanda súbita, a hidrólise de ATP aumenta ADP; a CK ajuda a amortecer a alteração de ATP. Durante recuperação, ATP produzido principalmente por metabolismo oxidativo em condições adequadas sustenta a reação inversa. Não existe criação de energia pela creatina: PCr é uma reserva previamente carregada.

A CK possui isoformas e localização distintas, facilitando transferência de equivalentes energéticos entre locais de produção e consumo. O sistema tem alta capacidade de resposta e reserva finita. A queda de PCr e elevação de Pi podem acompanhar queda de desempenho; ATP não precisa chegar a zero. Não adotar porcentagem fixa de depleção para toda série.

Exemplo fictício: 12 mmol de PCr consumidos em 6 s em um pool muscular definido, com fluxo inverso desprezível: 12 mmol ATP ressintetizados, taxa média 2 mmol/s. Se houver simultaneamente 3 mmol de PCr ressintetizados e a queda líquida for 12, o fluxo direto será 15 mmol, não 12; a ressíntese de PCr consome ATP. No balanço global usar contribuição líquida de CK para não contar novamente ATP produzido por outra via.

## 3. Adenilato quinase e manutenção de nucleotídeos

A adenilato quinase (AK) catalisa 2 ADP ⇌ ATP + AMP. O total de nucleotídeos de adenina é conservado pela reação. A elevação de AMP pode sinalizar alterações energéticas; sua conversão em IMP pela AMP desaminase libera amônia/amônio conforme estado químico e altera o pool de adenilatos. A regeneração de AMP/IMP tem custos e limites. AK redistribui energia dos fosfatos, não constitui fonte ilimitada de energia. Hafen et al. (2022, F23-S103) examinaram redução experimental de AMPD1 em músculos isolados de camundongos; o estudo ajuda a distinguir regulação dependente de músculo/intensidade, mas não estabelece efeito quantitativo em humanos.

Exemplo ideal: 8 mmol de ADP entram na reação líquida direta; 4 mmol ATP e 4 mmol AMP resultam. Não somar 8 mmol de ATP. Se AMP for reciclado a ADP usando ATP, incluir esse consumo no balanço.

Carga energética de adenilatos (Atkinson) = ([ATP]+0,5[ADP])/([ATP]+[ADP]+[AMP]). Dados fictícios 8, 1, 1 mmol/L → 0,85; 6, 2, 2 → 0,70. É indicador adimensional de composição do pool, não medida de ΔG da hidrólise nem de produção total. Concentrações livres/compartimentos podem diferir.

## 4. Integração dos sistemas

| Mecanismo | Compartimento e reação | Característica funcional |
|---|---|---|
| Fosfagênios | CK, AK; transferência de fosfato | resposta rápida, reserva limitada |
| Fosforilação em nível de substrato glicolítica | citosol, intermediários transferem fosforila ao ADP | fluxo elevado sob demanda, requer substratos e regeneração de NAD⁺ |
| Fosforilação oxidativa | membrana mitocondrial interna, cadeia/gradiente/ATP sintase | depende de oferta redox e O₂, sustenta grande parte do fluxo prolongado |

A contribuição de cada via começa a mudar desde o início do esforço. Mesmo em exercício breve, há produção oxidativa; mesmo em exercício prolongado, há glicólise e uso de PCr em transientes. Glicólise não usa O₂ diretamente e fornece piruvato também à oxidação. Para evitar dupla contagem, ATP direto da glicólise é atribuído à fosforilação em nível de substrato; ATP oxidativo derivado de seus cofatores é atribuído à fosforilação oxidativa. O GTP/ATP direto do ciclo de Krebs é outra contribuição pequena de fosforilação em nível de substrato, contabilizada separadamente quando se usa inventário molecular rigoroso. A classificação experimental em dois ou três sistemas pode agrupar esses componentes de modo diferente.

### Balanço integrado fictício
Durante 10 s, ATP hidrolisado=100 mmol. CK líquida fornece 28, AK líquida 2, glicólise direta 35, metabolismo mitocondrial 33 (inclui ATP/GTP direto do ciclo e ATP oxidativo; sem contagem dupla). Ressíntese=98 mmol; ΔATP=−2 mmol. Taxa média de uso=10 mmol/s; taxa de ressíntese=9,8 mmol/s. Frações da ressíntese: 28/98, 2/98, 35/98 e 33/98. Se o denominador for utilização, as frações somam 98%, e os 2% restantes vêm da redução do estoque inicial. Denominador e fronteira precisam ser declarados.

## 5. O que os estudos realmente medem

Medições diretas de fluxos de ATP em exercício global são difíceis. Biópsias estimam alterações de pools em amostra localizada; ³¹P-MRS (espectroscopia de fósforo) mede sinais associados a fosfatos e pH em volume definido. VO₂ pulmonar estima troca sistêmica de O₂, não o ATP exato produzido num músculo em cada instante. Déficit acumulado de O₂ estima diferença entre demanda extrapolada e consumo medido sob hipóteses de relação potência-demanda. Lactato sanguíneo não representa toda glicólise nem todo lactato produzido. Métodos mistos podem combinar medidas, com hipóteses de equivalentes energéticos.

A revisão sistemática de Gastin e Suppiah (2026, F23-S88; corresponde a F1-S34) reuniu 102 estudos e 311 pontos agregados, com busca de 1984 a janeiro de 2020, em adultos durante esforços máximos únicos. Seu modelo estimou contribuições oxidativas/aeróbias de 9% em 10 s e 42% em 60 s; igualdade estimada em 78,6 s (IC95% do ajuste ±1,1 s). A incerteza preditiva da contribuição aeróbia no modelo global foi muito maior que a incerteza da média ajustada, aproximadamente ±12,6–13,9 pontos percentuais. Os dados são predominantemente masculinos, métodos indiretos e estratégias de pacing variáveis. O modelo não determina o segundo de uma transição fisiológica, não separa com precisão CK de glicólise, não descreve automaticamente intervalos repetidos, treino submáximo ou indivíduo. Não interpretar ausência de diferença estatística entre grupos como equivalência. É evidência de síntese sobre contribuição estimada, não ensaio de nutrição. [F23-S88]

Exercícios de força, corrida, ciclismo e esportes intermitentes diferem em músculo recrutado, duração, pausas, carga e intensidade relativa. Não existe tabela universal de porcentagens por modalidade.

## 6. Recuperação de fosfocreatina

Um modelo monoexponencial ideal descreve a recuperação do déficit de PCr após exercício:

PCr(t)=PCrfinal + (PCrrepouso−PCrfinal)×(1−exp(−t/τ)).

τ é constante de tempo, não tempo até recuperação completa; após τ recupera-se cerca de 63,2% do déficit, após 3τ cerca de 95%. Exemplo fictício PCr repouso=30, final=10 mmol/L, τ=30 s: aos 30 s, PCr≈22,64; aos 60 s≈27,29; aos 90 s≈29,00 mmol/L. Não confundir 63,2% do déficit com 63,2% do valor de repouso.

A revisão sistemática/metanálise de Singh et al. (2025, F23-S89) analisou 128 estudos de ³¹P-MRS em humanos com contextos saudáveis e clínicos. Heterogeneidade de protocolos, músculos e pH final modifica estimativas; recuperação mais lenta não diagnostica isoladamente disfunção mitocondrial. A revisão F23-S90 encontrou evidência metodologicamente moderada em 28 estudos de adultos saudáveis sobre relação de NIRS com fosfatos de alta energia; não equiparar saturação muscular óptica a PCr medida. A disponibilidade de oxigênio e o estado ácido-base podem limitar interpretação. Não derivar intervalo obrigatório entre séries a partir de uma constante fictícia.

## 7. Aplicação nutricional

Carboidratos e lipídios oferecem substratos; aminoácidos também podem contribuir, com manejo do nitrogênio. A disponibilidade de creatina e o pool de PCr são relevantes a hipóteses de suplementação, mas o efeito clínico/esportivo requer estudos de dose, população, comparação, segurança e desfecho. D7 tratará creatina; F3.2–F3.4 aprofundam cada via. Um exercício de curta duração não dispensa metabolismo oxidativo nem justifica automaticamente consumir determinado alimento.

**Síntese:** demanda e ressíntese são fluxos simultâneos; potência e capacidade não são sinônimos; a recuperação é dinâmica e condicionada. Leia RUBRIC.md e [índice integrado](../../F2_F3_SOURCE_INDEX.md).
