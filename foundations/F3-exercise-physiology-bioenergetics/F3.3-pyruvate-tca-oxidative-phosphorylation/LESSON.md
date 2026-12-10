# F3.3 | Piruvato, ciclo de Krebs e fosforilação oxidativa

Versão 1.0 | 2026-12-10 | P2: F3.2, F2.6, F1.7

## Pergunta central
Por que a oxidação completa da glicose rende mais ATP que a glicólise até lactato, e por que não podemos afirmar que toda célula produz exatamente 32 ATP por glicose? É necessário contabilizar carbono, elétrons, transporte e acoplamento.

**Objetivos:** explicar PDH e seus cofatores; reconstruir o ciclo dos ácidos tricarboxílicos (TCA/Krebs), anaplerose e cataplerose; explicar transporte eletrônico e força próton-motriz; distinguir lançadeiras; calcular rendimento convencional, P/O e demanda estequiométrica de O₂, reconhecer limites do modelo.

## 1. Entrada do piruvato e PDH

O piruvato formado no citosol atravessa membrana mitocondrial interna por transportador MPC. O complexo piruvato desidrogenase (PDH/PDC), na matriz, catalisa descarboxilação oxidativa:

piruvato + CoA-SH + NAD⁺ → acetil-CoA + CO₂ + NADH + H⁺ (convenção bioquímica).

Por piruvato: 3 C → 2 C acetil + 1 C CO₂; 1 NADH; nenhum ATP direto. Por glicose: 2 acetil-CoA, 2 CO₂ e 2 NADH. A ligação tioéster do acetil-CoA tem potencial de transferência acila; sua formação não é fosforilação de ADP.

Componentes: E1 usa tiamina difosfato (B1) para descarboxilação; E2 usa lipoamida ligada para receber/transferir grupo acetila à CoA (B5); E3 regenera lipoamida oxidada via FAD (B2) e NAD⁺ (B3). FAD reduzido intermediário de E3 é reciclado na reação e não constitui produto redox adicional ao NADH. PDK fosforila e reduz atividade de E1 em condições usuais; PDP remove fosfato. Ca²⁺ em músculo pode favorecer ativação por PDP; razões NADH/NAD⁺ e acetil-CoA/CoA influenciam regulação. Fluxo depende também de substrato e demanda. Não há inferência de benefício de vitaminas acima da adequação. [F23-S19, F23-S104; F1.5/F1.7]

PDH não consome O₂ diretamente, mas a reciclagem de NAD⁺ via respiração é relevante para fluxo sustentado. A reação é essencialmente irreversível em condições fisiológicas; acetil-CoA não retorna a piruvato por simples reversão da PDH.

## 2. Ciclo de Krebs, carbono e produtos

O ciclo recebe grupo acetila de 2 C e oxaloacetato de 4 C, forma citrato de 6 C, libera dois CO₂ e regenera oxaloacetato. Os carbonos liberados na primeira volta não são necessariamente os mesmos que entraram como acetila; rastreamento isotópico requer mapear átomos e voltas. O balanço líquido por volta é diferente da identidade de átomos.

| Etapa | Enzima | Intermediários | Produto energético/redox |
|---|---|---|---|
| 1 | citrato sintase | oxaloacetato + acetil-CoA → citrato (6 C) | CoA-SH |
| 2 | aconitase | citrato ⇌ isocitrato (6 C) | nenhum |
| 3 | isocitrato desidrogenase NAD-dependente (IDH3) | isocitrato → α-cetoglutarato (5 C) + CO₂ | NADH |
| 4 | α-cetoglutarato desidrogenase | α-cetoglutarato → succinil-CoA (4 C) + CO₂ | NADH |
| 5 | succinil-CoA sintetase | succinil-CoA ⇌ succinato | GTP ou ATP por isoforma |
| 6 | succinato desidrogenase (complexo II) | succinato → fumarato | elétrons via FAD ligado a Q |
| 7 | fumarase | fumarato + H₂O ⇌ malato | nenhum |
| 8 | malato desidrogenase | malato ⇌ oxaloacetato | NADH |

Por acetil-CoA: 3 NADH, um par de elétrons entregue a ubiquinona (frequentemente escrito como 1 FADH₂ equivalente), 1 GTP/ATP e 2 CO₂. Por duas acetilas: 6 NADH, 2 equivalentes QH₂, 2 GTP/ATP e 4 CO₂. Não contar FAD livre transportado à cadeia. GTP pode ser convertido em equivalente ATP por nucleosídeo difosfato quinase, sem multiplicação de energia. [F23-S19, F23-S20, F23-S104]

O ciclo ocorre predominantemente na matriz, com succinato desidrogenase na membrana interna. Não consome O₂ diretamente nas oito reações, embora dependa funcionalmente da reoxidação de cofatores. Aconitase, desidrogenases, disponibilidade de oxaloacetato e demanda integram o fluxo. Ca²⁺ pode modular desidrogenases; não há uma taxa universal de giro.

## 3. Anaplerose e cataplerose

O ciclo também fornece intermediários para biossíntese. Cataplerose é saída líquida de intermediários; anaplerose é reposição. Exemplo de anaplerose: piruvato carboxilase, com biotina e ATP, catalisa piruvato + HCO₃⁻ + ATP → oxaloacetato + ADP + Pi. Aminoácidos podem fornecer intermediários (F3.4). Transaminações isoladas podem apenas redistribuir pools; só há anaplerose líquida se carbono novo é incorporado ao conjunto.

Pool fictício de intermediários 8 mmol, entrada anaplerótica 0,8 mmol/min, saída cataplerótica 1,1 mmol/min: saldo −0,3; após 5 min 6,5 mmol se taxas mantidas. Vinte giros/min não consomem 20 mmol de oxaloacetato líquido: ele é regenerado no ciclo ideal. Disponibilidade de intermediários não é o único determinante de fluxo. O acetil-CoA de ácidos graxos pares não repõe líquido de oxaloacetato pelas reações usuais humanas; ausência de ciclo do glioxilato funcional impede converter acetila em glicose líquida por essa rota.

## 4. Cadeia respiratória e acoplamento

Membrana interna separa matriz de espaço intermembranar. Complexo I transfere elétrons de NADH a Q e contribui ao gradiente. Complexo II transfere do succinato a Q sem bombeamento direto de H⁺. QH₂ entrega elétrons ao complexo III, citocromo c os leva ao IV, que reduz O₂ a água. Para cada par de elétrons proveniente de NADH, a estequiometria didática usual de translocação vetorial é cerca de 4 H⁺ no I, 4 no III (ciclo Q) e 2 no IV; entrada a nível de Q evita I, total 6. Prótons consumidos quimicamente para formar água não devem ser somados de novo como todos bombeados. O₂ + 4e⁻ + 4H⁺ → 2 H₂O, ou ½ O₂ por par de elétrons.

A força próton-motriz integra diferença elétrica e química (F1.7/F1.8). ATP sintase F₀F₁ usa retorno de prótons para mudanças conformacionais e síntese de ATP. Transporte de fosfato, troca ADP/ATP e outros processos também consomem componentes da força próton-motriz. Não tratar todos os prótons translocados como disponíveis exclusivamente à ATP sintase. Acoplamento imperfeito e outras demandas reduzem rendimento efetivo; desacoplamento permite dissipação do gradiente sem produção proporcional de ATP, e consumo de O₂ pode se dissociar de produção de ATP.

P/O é quantidade de ATP por átomo de oxigênio reduzido (½ O₂), sob condições declaradas. Neste curso usaremos **2,5 ATP por NADH de entrada I e 1,5 por par de elétrons que entra em Q** como convenção de ensino. Equivalem aritmeticamente a 10/4 e 6/4, com 4 equivalentes de custo por ATP no modelo simplificado. Não são estequiometria estrutural exata, nem máximo físico demonstrado. Este custo agrega aproximadamente sintase/transportes, sem contar novamente os mesmos custos. A revisão Call et al. (2026, resumo F23-S95) ressalta que a força próton-motriz alimenta múltiplos consumidores e que a contabilidade convencional não coincide necessariamente com estequiometria estrutural e eficiência real. Não reivindicar rendimento universal ou limite inferior conhecido. [F23-S20, F23-S95, F23-S96, F23-S105]

## 5. Lançadeiras citosólicas

NADH citosólico não cruza livremente a membrana interna. Equivalentes redutores são transferidos por ciclos de metabólitos.

**Malato-aspartato (MAS):** no citosol, oxaloacetato + NADH → malato + NAD⁺; malato entra por trocador de malato/α-cetoglutarato; na matriz oxidação de malato regenera oxaloacetato e NADH. Transaminações a aspartato/glutamato e transportadores completam ciclo, pois oxaloacetato não cruza livremente. Não implica entrada da molécula NADH original. Transporte possui custo dependente de gradientes; convencionalmente representa-se cada NADH citosólico como 2,5 ATP.

**Glicerol-3-fosfato:** NADH citosólico reduz DHAP a glicerol-3-fosfato; desidrogenase mitocondrial ligada a FAD transfere equivalentes a Q, regenera DHAP. Entrada evita I; convencionalmente 1,5 ATP por NADH citosólico. As duas lançadeiras não são necessariamente exclusivas por órgão. NAD⁺ possui transportadores específicos (diferente de NADH). Estudo celular de Brunner et al. (2026, F23-S97) mostra dependência de utilização de MAS do contexto metabólico e aspartato; não é estudo de rendimento de músculo em exercício.

## 6. Inventário por glicose completamente oxidada

| Processo | ATP/GTP direto | NADH matriz | NADH citosol | Pares de elétrons a Q via succinato | CO₂ |
|---|---:|---:|---:|---:|---:|
| Glicólise | 2 | 0 | 2 | 0 | 0 |
| PDH ×2 | 0 | 2 | 0 | 0 | 2 |
| Krebs ×2 | 2 | 6 | 0 | 2 | 4 |
| Total | 4 | 8 | 2 | 2 | 6 |

Cenário MAS (convenção também apresentada em F23-S106): 4+8×2,5+2×2,5+2×1,5=32 equivalentes ATP.
Cenário glicerol-3-fosfato: 4+8×2,5+2×1,5+2×1,5=30.
Resíduo de glicogênio liberado por fosforólise: +1 ATP direto, 33 ou 31, sem custo histórico de armazenamento. Resíduo liberado como glicose livre não recebe essa vantagem. Não adicionar ATP de lactato se já contabilizou glicólise/piruvato e mesmos elétrons.

Modelo de sensibilidade: P/O NADH=2,3, entrada Q=1,4, MAS idealizada → 4+10×2,3+2×1,4=29,8; lançadeira glicerol →4+8×2,3+4×1,4=28. São cenários escolhidos para demonstrar dependência das hipóteses, não intervalo clínico. O rendimento efetivo varia com acoplamento, transporte, estado fisiológico, uso de carbono e outros fluxos; a revisão S95 não fornece um valor celular único.

## 7. Oxigênio, carbono e quociente respiratório

Oxidação completa ideal da glicose: C₆H₁₂O₆ + 6 O₂ → 6 CO₂ + 6 H₂O. No inventário, dez pares de elétrons de NADH (matriz+citosol) e dois pares via succinato = 12 pares ×½ O₂ = 6 O₂. Não somar CO₂ do ciclo a seis CO₂ adicionais; já são seis no total. RQ (quociente respiratório químico) = CO₂ produzido/O₂ consumido em mol/mol =1,00. A razão medida na boca (RER) pode divergir de RQ por mudanças de estoques de CO₂, ventilação e tamponamento (F3.5).

Rendimento convencional por O₂: 32/6≈5,33 ou 30/6=5 ATP por molécula O₂, incluindo ATP direto. Não confundir com P/O, que se refere ao ATP oxidativo por ½ O₂. Exemplo: 3 mmol glicose completamente oxidada no cenário 32 → 96 mmol ATP equivalentes, 18 mmol O₂ e 18 mmol CO₂. Não converter diretamente em kcal dietéticas: energia de combustão, energia metabolizável e ΔG de ATP são grandezas diferentes.

## 8. Integração no exercício

Demanda de ATP eleva ADP/Pi, altera gradiente e regulação; entrega de oxigênio depende de ventilação, conteúdo e débito (F2.6). Uma taxa de VO₂ maior pode refletir maior fluxo oxidativo, mas não revela substrato, eficiência ou ATP exato sem condições adicionais. Uma célula pode ter alto potencial de membrana com fluxo de ATP baixo; o gradiente é estado, não taxa. Não usar desacoplamento farmacológico como estratégia nutricional.

**Síntese:** separar carbonos, cofatores, ATP direto, elétrons e O₂. A convenção de 30–32 é um modelo transparente, não uma medição. Consulte RUBRIC.md e [índice integrado](../../F2_F3_SOURCE_INDEX.md).
