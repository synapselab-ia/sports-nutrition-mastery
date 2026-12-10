# F1.6 | Energia celular, acoplamento e ATP

Versão 1.0 | 2026-12-10 | P2: F1.1 e F1.5

## Pergunta central

Uma refeição fornece energia química, mas a miosina não utiliza diretamente uma molécula de gordura ou amido para executar trabalho mecânico. Como o metabolismo transforma energia disponível em processos celulares dirigidos?

**Objetivos:** distinguir energia, potência, entalpia e energia livre; interpretar ΔG, ΔG°′ e Q; explicar estrutura, hidrólise, regeneração e acoplamento do ATP; diferenciar capacidade e taxa de ressíntese; integrar a demanda muscular sem deduzir estratégias dietéticas prematuramente.

## 1. Energia e trabalho

Energia é uma grandeza conservada em um sistema isolado; pode ser transferida como calor ou trabalho. A célula é sistema aberto: troca matéria e energia e mantém organização graças a fluxos. A conservação não significa que toda energia permaneça disponível para trabalho útil. Catabolismo e anabolismo designam, respectivamente, vias predominantemente degradativas e biossintéticas; ambos exigem regulação e podem ocorrer simultaneamente em diferentes compartimentos.

Unidades: 1 kJ=1000 J; 1 kcal=4,184 kJ. Potência é energia transferida por tempo: 1 W=1 J/s. Exemplo fictício: 300 J de trabalho externo em 5 s representam potência média de 60 W. Isso não informa diretamente gasto metabólico; a eficiência e outros custos não foram fornecidos.

## 2. Energia livre de Gibbs

A energia livre de Gibbs G é definida por G=H−TS. Para transformação a temperatura e pressão constantes, ΔG=ΔH−TΔS. H é entalpia; S é entropia; T é temperatura absoluta em K. Em condições adequadas de temperatura e pressão constantes, −ΔG indica o limite superior de trabalho não expansivo que se pode extrair de transformação reversível. Não confundir ΔG com calor liberado nem energia de ativação.

Para a reação escrita no sentido direto:
- ΔG<0: sentido direto termodinamicamente favorecido.
- ΔG=0: equilíbrio químico para essa reação.
- ΔG>0: sentido reverso favorecido; a transformação direta pode ocorrer quando acoplada ou quando as condições mudam.

Velocidade depende de barreiras e catálise (F1.5). ΔG negativo não garante reação rápida. Uma via mantém fluxo graças a entradas, saídas, acoplamentos e dissipação; estado estacionário não equivale a equilíbrio.

## 3. Estado padrão e condições reais

ΔG°′ é a variação de energia livre padrão bioquímica transformada, habitualmente referida a pH 7, com outras condições especificadas (temperatura, força iônica e magnésio quando relevantes). Não é uma medida direta da célula.

ΔG = ΔG°′ + RT ln Q′

R=8,314 J mol⁻¹ K⁻¹; T em K; ln é logaritmo natural. Q′ é quociente de reação em termos de atividades relativas ao padrão, adimensional; na aproximação ideal usa-se c/c° com c°=1 M. Para A+B ⇌ C, Q′=aC/(aA×aB) quando não há espécies tamponadas a tratar separadamente. No equilíbrio Q′=K′, logo ΔG°′=−RT ln K′. [F1-S27, F1-S28]

Exemplo fictício: A ⇌ B, ΔG°′=+5,0 kJ/mol, T=298 K, [A]=10 mM e [B]=0,5 mM. Q′=0,05; RT=2,478 kJ/mol. ΔG≈5+2,478×ln(0,05)=−2,42 kJ/mol. Mesmo com ΔG°′ positivo, condições favorecem a transformação direta. A equação deve usar atividades compatíveis com a convenção; não introduzir H+ duas vezes quando pH está fixado pelo estado transformado.

## 4. ATP como intermediário de energia

ATP é adenosina trifosfato: adenina (base nitrogenada), ribose (açúcar) e três fosfatos, α, β e γ. ADP possui dois e AMP um. Um nucleosídeo é base mais açúcar; nucleotídeo inclui fosfato. ATP também é precursor de RNA e participa de outras funções.

ATP + H₂O → ADP + Pi (equação bioquímica transformada simplificada)

Pi representa fosfato inorgânico. A variação padrão convencional da hidrólise é aproximadamente −30,5 kJ/mol; o valor efetivo depende das atividades de ATP, ADP, Pi, temperatura, pH e Mg²⁺. A espécie que interage com diversas enzimas é MgATP. A notação simplificada não fixa todas as espécies protonadas nem é uma equação iônica detalhada.

Não há energia liberada simplesmente por romper a ligação P–O: ruptura exige energia. O conjunto hidrólise, formação de ligações e estabilização/solvatação dos produtos explica a queda de energia livre, incluindo redistribuição eletrônica e efeitos eletrostáticos. A hidrólise não catalisada de ATP não precisa ser instantânea só porque é favorecida. [F1-S09, F1-S10, F1-S27]

### Exemplo resolvido (aproximação ideal, 298 K)

ATP=5 mM; ADP=0,5 mM; Pi=5 mM; atividade da água aproximadamente 1. Use ΔG°′=−30,5 kJ/mol para o exemplo, ignorando correções de atividade e de Mg²⁺.

Q′≈(0,0005×0,005)/0,005=0,0005.

ΔG≈−30,5+2,478×ln(0,0005)=−49,33 kJ/mol.

Para 10 mmol hidrolisados sob essas condições mantidas: |ΔG total|≈0,010×49,33=0,493 kJ. Em um sistema real, concentrações podem mudar ao longo da reação; multiplicar por um ΔG constante é uma aproximação. Isso não representa calorias alimentares nem custo de uma série de exercícios.

## 5. Acoplamento e fosforilação

A célula usa reações favorecidas para impulsionar outras por um mecanismo compartilhado. Somar duas reações que acontecem independentemente não garante acoplamento.

Exemplo químico: fosforilação da glicose por fosfato inorgânico é desfavorável em condições padrão bioquímicas. Hexocinase catalisa a transferência do grupo fosforila de ATP para glicose, formando glicose-6-fosfato e ADP. Usando valores didáticos aproximados no mesmo padrão (+13,8 e −30,5 kJ/mol), a soma resulta −16,7 kJ/mol. Isso ilustra a viabilidade do processo acoplado, não a velocidade da enzima. [F1-S27]

Fosforilação é adição/transferência de grupo fosforila; não implica sempre ativação de uma proteína. Quinases podem transferir grupos do ATP; fosfatases removem grupos por hidrólise. Alterações de carga e conformação podem estimular ou inibir função conforme proteína.

ATP também pode ser convertido em AMP + PPi. A hidrólise subsequente do pirofosfato PPi pode favorecer a reação global; a regeneração até ATP envolve dois equivalentes de transferência de fosforila em muitas vias. Isso será retomado em síntese proteica e ativação de ácidos graxos. [F1-S09, F1-S27]

## 6. Regeneração de ATP: três mecanismos relevantes ao músculo

A ATPase converte ATP em produtos e acopla parte da energia livre a trabalho celular (miosina, transporte iônico, entre outros). A disponibilidade de ATP é sustentada por ressíntese contínua:

| Via | Mecanismo | Exemplo |
|---|---|---|
| Fosfagênios | transferência de fosforila de fosfocreatina para ADP pela creatina quinase | PCr + ADP + H+ ⇌ creatina + ATP (esquema convencional) |
| Fosforilação em nível de substrato | transferência direta de grupo fosforila de intermediário a ADP | fosfoglicerato quinase ou piruvato quinase na glicólise |
| Fosforilação oxidativa | energia da transferência de elétrons gera gradiente de prótons, utilizado pela ATP sintase | membrana interna mitocondrial |

A adenilato quinase também interconverte 2 ADP ⇌ ATP + AMP; redistribui o conjunto de nucleotídeos sem criar energia do nada. As vias atuam de modo integrado; o ATP utilizado pela miosina não vem etiquetado por origem. [F1-S29, F1-S33, F1-S34]

## 7. Aplicação: esforço máximo e demanda muscular

Imagine um intervalo fictício de 5 s em que a utilização total seja 50 mmol de ATP e a ressíntese integrada por PCr, glicólise e fosforilação oxidativa seja 20, 15 e 13 mmol, respectivamente, sem outros fluxos. O saldo do pool de ATP é −2 mmol. A taxa média de utilização é 10 mmol/s; a ressíntese média 9,6 mmol/s. Os 20/15/13 são totais inventados, não porcentagens de um esporte nem taxa fisiológica.

Uma revisão sistemática de 2026 (F1-S34) avaliou contribuições de sistemas energéticos em esforços máximos únicos de adultos. A síntese apoia a operação simultânea das vias e a variação de predominância com duração. Incluiu 102 estudos, busca até janeiro de 2020; amostras predominantemente masculinas, modalidades e métodos heterogêneos e medidas frequentemente indiretas. Não generalizar estimativas para séries repetidas, esforço submáximo ou pessoa específica. [F1-S34]

Capacidade é quantidade total que um sistema pode fornecer sob condições definidas; potência metabólica é taxa de fornecimento de energia. Uma via de alta capacidade não precisa apresentar a maior taxa instantânea. A fadiga é multifatorial e não implica esgotamento total de ATP. F3 aprofundará os sistemas, demanda, recuperação e adaptação; D3/D7 analisarão intervenções nutricionais.

**Síntese:** disponibilidade de energia livre, mecanismos de acoplamento, taxa de ressíntese e trabalho são grandezas diferentes. ATP é intermediário reciclado, não um reservatório energético de longo prazo. Consulte RUBRIC.md e ../SOURCE_INDEX.md.
