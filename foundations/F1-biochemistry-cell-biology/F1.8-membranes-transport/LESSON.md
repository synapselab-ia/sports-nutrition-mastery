# F1.8 | Compartimentos, membranas e transporte

Versão 1.0 | 2026-12-10 | P2: F1.1, F1.4, F1.6. Revisar eletroquímica localmente se F1.7 ainda não estudado.

## Pergunta central
Por que a glicose presente no sangue não entra automaticamente em todas as células na mesma velocidade? Nutrientes precisam alcançar tecidos, atravessar interfaces seletivas e encontrar vias capazes de utilizá-los.

**Objetivos:** localizar processos em compartimentos; relacionar estrutura da membrana à permeabilidade; distinguir transporte passivo simples/facilitado, ativo primário/secundário e vesicular; explicar osmose, tonicidade e gradientes eletroquímicos; aplicar a captação intestinal e muscular.

## 1. Compartimentalização
Citosol é a fase aquosa intracelular fora das organelas; citoplasma, na convenção aqui adotada, inclui citosol e organelas fora do núcleo. Uma fibra muscular é uma célula multinucleada; seus compartimentos não são recipientes independentes.

| Compartimento | Função relevante | Exemplo |
|---|---|---|
| Membrana plasmática | Interface seletiva e comunicação | GLUT4, receptores |
| Citosol | Reações e distribuição de intermediários | glicólise |
| Núcleo | DNA nuclear e expressão gênica | transcrição |
| Retículo endoplasmático | síntese/processamento de proteínas secretórias e de membrana; lipídios | receptores, membranas |
| Golgi | modificação e encaminhamento de macromoléculas | tráfego de proteínas |
| Mitocôndria | reações oxidativas e geração de gradiente | fosforilação oxidativa |
| Lisossomo | degradação e reciclagem de materiais | autofagia |
| Gotícula lipídica | armazenamento intracelular de lipídios neutros | TAG |

Ribossomos sintetizam proteínas, livres ou associados ao retículo; não são organelas delimitadas por membrana. Na mitocôndria, matriz, membrana interna e espaço intermembranar cumprem funções distintas. Compartimentalizar permite manter concentrações e condições químicas diferentes e coordenar reações. [F1-S12, F1-S36]

## 2. Membrana como interface dinâmica
A bicamada lipídica resulta de propriedades anfipáticas (F1.4). Cabeças polares interagem com água e caudas apolares ficam no interior. Proteínas integrais ou associadas permitem transporte, adesão e sinalização. Lipídios e proteínas podem deslocar-se lateralmente, com restrições de organização e ancoragem. Colesterol modula empacotamento e fluidez conforme condições; não é simplesmente um agente que aumenta fluidez em toda situação.

Moléculas pequenas apolares, como O₂ e CO₂, atravessam relativamente bem o interior hidrofóbico. Íons e solutos polares têm barreiras maiores e usam proteínas específicas quando necessário. Água pode atravessar a bicamada, mas aquaporinas aumentam a permeabilidade em muitos tecidos. Glicose é polar; sua entrada fisiológica relevante depende de transportadores. Uma membrana permeável a uma substância não garante fluxo líquido em qualquer direção. [F1-S37, F1-S38]

## 3. Difusão e gradiente eletroquímico
Difusão é movimento aleatório de partículas, com fluxo líquido dirigido pela diferença de potencial químico. No modelo simples para soluto neutro em soluções ideais, fluxo líquido por área J≈P(C1−C2), em que P é permeabilidade (m/s), concentração em mol/m³ e J em mol/m²/s. P agrega propriedades da barreira; não é universal.

Exemplo fictício: P=2×10⁻⁶ m/s; C1=5 mol/m³ (5 mmol/L); C2=2 mol/m³. J=6×10⁻⁶ mol/m²/s. Com área de 0,01 m², fluxo total =6×10⁻⁸ mol/s =0,06 µmol/s. Ao igualar concentrações, o fluxo líquido se anula, embora partículas continuem atravessando em ambas as direções.

Para íons, a concentração não basta. A energia livre molar de movimento de 1 para 2 é:

ΔG = RT ln(a₂/a₁) + zF(ψ₂−ψ₁).

R=8,314 J/mol/K; F=96485 C/mol; a são atividades; z é carga e ψ potencial elétrico em V. ΔG negativo favorece o sentido escrito. Exemplo fictício a 310 K: Na⁺ externo 140 mM, interno 14 mM, ψ interno −0,070 V em relação ao exterior. Aproximando atividades por concentrações:

ΔG entrada = (8,314×310/1000) ln(14/140) + 96,485×(−0,070) ≈ −12,69 kJ/mol.

As duas contribuições favorecem entrada. Para um cátion cujo gradiente químico favoreça saída, a contribuição elétrica pode contrariá-lo. O potencial de equilíbrio de um íon é aquele que torna ΔG=0; para Na⁺ do exemplo, ψin−ψout≈+61,5 mV. Isso não é o potencial de repouso da célula, que depende de vários íons e permeabilidades. [F1-S13, F1-S38]

## 4. Transporte por proteínas
| Modalidade | Fonte de energia/direção | Exemplo |
|---|---|---|
| Difusão simples | potencial químico/eletroquímico favorável | O₂ na bicamada |
| Canal | fluxo passivo pelo poro conforme gradiente eletroquímico | canal de K⁺ |
| Carreador facilitado | mudança conformacional; fluxo líquido favorável | GLUT |
| Ativo primário | acoplamento direto a fonte de energia, aqui ATP | Na⁺/K⁺-ATPase |
| Ativo secundário | fluxo favorável de outro soluto acoplado ao transporte | SGLT1 |
| Vesicular | brotamento, tráfego e fusão de vesículas | secreção e reciclagem de receptores |

Canais podem ser regulados por voltagem ou ligantes, sem bombear soluto contra gradiente. Carreadores apresentam capacidade limitada e especificidade; em condições simples podem saturar, mas Km de uma enzima não deve ser transferido automaticamente a qualquer transportador.

A Na⁺/K⁺-ATPase geralmente exporta 3 Na⁺ e importa 2 K⁺ por ATP hidrolisado. É eletrogênica e sustenta gradientes, não explica sozinha todo potencial de membrana. Exemplo: 4 µmol de ciclos correspondem a 12 µmol de Na⁺ exportado e 8 µmol de K⁺ importado, consumo de 4 µmol de ATP e transporte líquido de 4 µmol de carga positiva equivalente para fora. [F1-S13]

No enterócito, SGLT1 acopla entrada de glicose/galactose ao gradiente de Na⁺ (estequiometria clássica de 2 Na⁺ por açúcar). A energia livre total é a soma das contribuições, com sinal e estequiometria corretos. Se cada Na⁺ contribuir −12,69 kJ/mol e o açúcar exigir +5 kJ/mol, o ciclo ideal resulta em −20,38 kJ/mol de açúcar. A bomba basolateral ajuda a manter o gradiente. GLUT2 participa da saída basolateral; GLUT5 facilita entrada de frutose. Não são três versões da mesma bomba. [F1-S13, F1-S39]

## 5. Osmose e tonicidade
Osmose é fluxo líquido de água através de barreira seletiva conforme diferença de potencial químico da água. Osmolaridade é concentração de partículas osmoticamente ativas por volume; osmolalidade usa massa de solvente. Na aproximação ideal, 100 mmol/L de glicose não dissociada correspondem a 100 mOsm/L; 100 mmol/L de NaCl totalmente dissociado corresponderiam a 200 mOsm/L (atividade e interação iônica reais modificam o valor).

Tonicidade descreve efeito sobre volume celular no intervalo relevante e depende de solutos efetivamente não permeantes. Dois meios iso-osmóticos podem ter tonicidades diferentes se um soluto atravessar a membrana e o outro não. Meios hipertônicos efetivos tendem a reduzir volume de células animais; hipotônicos, aumentar. A permeabilidade a solutos, regulação de volume e tempo importam. Não deduza tonicidade de bebida, estratégia de hidratação ou segurança de eletrólitos apenas de um cálculo ideal. [F1-S38]

## 6. Aplicação: entrada de glicose no músculo
GLUT4 é um transportador facilitador de glicose, armazenado em compartimentos intracelulares e redistribuído à superfície celular por sinais de insulina ou contração. Na fibra muscular, a superfície inclui sarcolema e túbulos T. A quantidade de GLUT4 exposta influencia capacidade de transporte; perfusão, entrega de substrato, gradiente e fosforilação intracelular também importam. A hexocinase converte glicose em glicose-6-fosfato, ajudando a manter disponibilidade de glicose livre distinta entre os meios.

Uma revisão de 2025 (F1-S40, resumo consultado) descreve regulação por insulina e contração e alerta que parte substancial da cartografia molecular provém de modelos celulares e animais. Uma revisão de 2013 (F1-S41, resumo consultado) diferencia translocação aguda e expressão de GLUT4 após treinamento. Essas fontes sustentam o mecanismo geral, não um protocolo individual nem exclusividade de uma via de sinalização.

Caso: após uma sessão de exercício, o transporte de glicose aumenta sem alteração detectável na quantidade total de GLUT4. Uma hipótese plausível é maior exposição de transportadores já existentes; verificar localização e condições, sem concluir que foi necessariamente fabricada nova proteína. F1.9 trata expressão; F1.10, sinalização. D3/F3 aprofundam utilização de carboidrato.

**Síntese:** a entrega depende de interfaces, gradientes, permeabilidade e regulação. Transporte, metabolismo e armazenamento são processos relacionados, mas distintos. Consulte RUBRIC.md e ../SOURCE_INDEX.md.
