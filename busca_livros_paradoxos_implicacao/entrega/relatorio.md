# Livros e Capítulos de Livros de Referência sobre os Paradoxos da Implicação Material

## Escopo e busca realizada

- **Pergunta de pesquisa:** Quais são os principais livros e capítulos de livros de referência sobre os paradoxos da implicação material e teorias filosóficas dos condicionais?
- **Recorte documental e temporal:** `book` e `book-chapter` (solicitado explicitamente pelo usuário), 1900–2026, consultas em português e inglês (estilo APA), com prioridade à produção brasileira via lente `br_affiliation` no OpenAlex.
- **Fontes consultadas (30/11/2026):**
  - **OpenAlex (sem `OPENALEX_API_KEY`, cota gratuita compartilhada):** 4 consultas (PT geral: 0; EN paradoxos: 9; EN implicação material + lógicas alternativas: 19; EN `br_affiliation`: 3).
  - **Crossref (busca complementar + enriquecimento de todos os 62 registros por DOI):** 2 consultas textuais (EN: 30; PT: 30, com ruído lexical pela palavra isolada *material*, triado na seleção). O enriquecimento por DOI confirmou editoras e paginação dos capítulos.
  - **SciELO e DOAJ:** não acionadas nesta etapa por se tratar de busca específica para livros e capítulos (`DOAJ` indexa apenas artigos de periódicos; o portal `SciELO` encontrava-se bloqueado na execução anterior).
- **Resultado da triagem:** **62 registros únicos** preservados em `referencias.csv` e `referencias.bib`; **16 incluídos** na síntese (todos avaliados em nível de resumo, `reading_level = abstract`) e **46 excluídos** (fora de escopo ou sem resumo verificável).

## Revisão breve

Os livros e capítulos recuperados cobrem os principais eixos bibliográficos usados em cursos de Filosofia da Lógica para estudar os paradoxos da implicação material:

### 1. Manuais introdutórios e panoramas gerais dos condicionais
- **Faris (2019, orig. 1962, Routledge):** livro introdutório clássico (*Truth-Functional Logic*) dedicado à lógica vero-funcional, conectivos diádicos e métodos de teste de validade.
- **Falkenstein, Stapleford e de Kao (2021, Routledge, pp. 67–107):** capítulo *Formalization*, que compara condicionais causais, contratuais e materiais na formalização da linguagem natural e discute diretamente os paradoxos da implicação material.
- **von Fintel (2019, De Gruyter, pp. 503–531):** capítulo de manual (*15. Conditionals*) que sintetiza as abordagens clássicas (implicação material, implicação estrita, condicional variavelmente estrito) e a análise restritora de Lewis/Kratzer/Heim.
- **Mansur (2005, PhilPapers):** panorama das três grandes escolas que enfrentam os paradoxos da implicação material — lógica multivalorada, lógica modal e lógica relevante.

### 2. Origem histórica em Russell e reação de C. I. Lewis (implicação estrita)
- **Shieh (2019, Oxford University Press, pp. 336–370):** capítulo *Logic and Implication*, reconstruindo a concepção não-modal de lógica de Bertrand Russell e por que sua visão da implicação como não analisável conduz aos paradoxos da implicação material.
- **Shieh (2021, Routledge, pp. 104–131):** capítulo *Strict Implication and the Pragmatic A Priori*, analisando a crítica de C. I. Lewis à implicação material de Russell a partir da utilidade do raciocínio dedutivo e do a priori pragmático.
- **Mares (2024, Cambridge University Press, pp. 23–50):** capítulo *C. I. Lewis and His School*, mostrando como os sistemas S1–S5 de Lewis evitam os paradoxos da implicação material, mas continuam sujeitos à **explosão** (tudo segue de uma contradição) e à **implosão** (toda tautologia segue de qualquer proposição).
- **Pietruszczak (2007, Brill, pp. 143–156):** critica a representação de condicionais naturais pela implicação material em cursos introdutórios, defendendo a superioridade da implicação estrita de Lewis.

### 3. Lógica relevante, pragmática e alternativas semânticas
- **Cleave (1991, Oxford University Press, pp. 286–308):** capítulo *Relevance*, partindo diretamente dos teoremas $A \supset (B \supset A)$ e $
eg A \supset (A \supset B)$ para introduzir a lógica relevante.
- **Dejnožka (2018, Routledge, pp. 127–167):** capítulo *Russell's Relevance Logic*, contestando a narrativa de Anderson e Belnap e argumentando que Russell já opera com uma noção funcional de relevância.
- **Pasek (1995, Brill, pp. 237–248)** e **Noh (1998, John Benjamins, pp. 271–304):** analisam defesas pragmáticas da implicação material (Ajdukiewicz e Grice) frente a contraexemplos e à teoria da relevância / Stalnaker.
- **Kratzer (2021, Oxford University Press, pp. 40–57):** examina condicionais indicativos quantificados e os limites tanto da implicação material (*hook*) quanto do condicional de Stalnaker.
- **Lee (2020, Routledge, pp. 86–131):** distingue uma *implicação epistêmica* (lógica da justificação) tanto da implicação material quanto da estrita.

### 4. Psicologismo, ciência cognitiva e produção brasileira
- **Schroyens (2010, Oxford University Press, pp. 69–84):** capítulo *Logic and/in psychology*, mostrando como críticas psicológicas aos paradoxos da implicação material confundem **validade lógica** com **validade psicológica** (psicologismo).
- **Santos (2025, Unicamp, pp. 185–200):** capítulo brasileiro sobre completude construtiva estilo Kalmár para cálculos proposicionais positivos clássicos (incluindo a lei de Peirce).

## Referências comentadas (seleção principal para estudo e citação)

1. **Mares (2024)** (`R1253fb0889f86f3e`, Cambridge University Press, pp. 23–50): Essencial para explicar a passagem da implicação material para a implicação estrita de Lewis, além de explosão e implosão.
2. **Shieh (2019)** (`Rfa6b4b9b71eca484`, Oxford University Press, pp. 336–370) e **Shieh (2021)** (`R2db1a44b254ac2ec`, Routledge, pp. 104–131): Referências de alto rigor sobre o debate histórico Russell vs. Lewis.
3. **von Fintel (2019)** (`R2d7e8f9d2908a959`, De Gruyter, pp. 503–531): Melhor capítulo-síntese para visão geral das teorias semânticas de condicionais.
4. **Cleave (1991)** (`R108a02f581ad10fc`, Oxford University Press, pp. 286–308): Introdução direta aos paradoxos clássicos e à motivação da lógica relevante.
5. **Falkenstein, Stapleford & de Kao (2021)** (`Ra084cfc6908cafec`, Routledge, pp. 67–107): Muito próximo do enfoque da aula (condicionais causais vs. materiais e formalização).
6. **Schroyens (2010)** (`R7aa6fe2f15d4d598`, Oxford University Press, pp. 69–84): Útil para separar validade lógica formal de intuição psicológica.
7. **Faris (2019)** (`Rce8be5b5a3e3dbf7`, Routledge): Livro inteiro dedicado à lógica vero-funcional.

## Limites e próximos passos de leitura

- **Nível de leitura:** Todos os 16 registros incluídos foram analisados via resumo (`abstract`) e metadados enriquecidos no Crossref.
- **Metadados pendentes:** Em vários capítulos, o campo `venue` (título da coletânea/livro-mãe) veio ausente na API do OpenAlex; a editora, paginação e DOI foram confirmados via Crossref, sendo recomendável abrir o DOI da editora (via Portal de Periódicos da CAPES / CAFe) para obter o título exato do volume coletivo e os organizadores antes da citação final em ABNT/APA.

<!-- bibliography:start -->
# Bibliografia completa

Estilo APA. Conferir nomes, versões e campos ausentes antes da entrega final.

- Bhattacharjee, A., & Sorai, M.. (2001). Heat capacity calorimetry of a molecule-based magnetic material. *Journal of Alloys and Compounds*, *326*(1-2), 251-254. https://doi.org/10.1016/s0925-8388(01)01320-2
- Rathburn, A., Perez, M., & Lange, C.. (2001). Benthic-pelagic coupling in the Southern California Bight: Relationships between sinking organic material, diatoms and benthic foraminifera. *Marine Micropaleontology*, *43*(3-4), 261-271. https://doi.org/10.1016/s0377-8398(01)00028-7
- Easton, A., & Greenland, L.. (1963). The determination of titanium in meteoritic material. *Analytica Chimica Acta*, *29*, 52-55. https://doi.org/10.1016/s0003-2670(00)88570-0
- Easton, A., & Lovering, J.. (1964). Determination of small quantities of potassium and sodium in stony meteoritic material, rocks and minerals. *Analytica Chimica Acta*, *30*, 543-548. https://doi.org/10.1016/s0003-2670(00)88764-4
- Steinbergs, A., Iismaa, O., Fkeney, J., & Barrow, N.. (1962). Determination of total sulphur in soil and plant material. *Analytica Chimica Acta*, *27*, 158-164. https://doi.org/10.1016/s0003-2670(00)88469-x
- Segerstedt, A.. (1995). Cover-Time Planning, a method for calculation of material requirements. *International Journal of Production Economics*, *41*(1-3), 355-368. https://doi.org/10.1016/0925-5273(95)00004-6
- Andreas Herzig, & Ph. Besnard. (2020). Knowledge Representation: Modalities, Conditionals, and Nonmonotonic Reasoning. In *Springer eBooks* (pp. 45-68). Springer International Publishing. https://doi.org/10.1007/978-3-030-06164-7_2
- Andrzej Pietruszczak. (2007). ON APPLICATIONS OF TRUTH-VALUE CONNECTIVES FOR TESTING ARGUMENTS WITH NATURAL CONNECTIVES. In *BRILL eBooks* (pp. 143-156). BRILL. https://doi.org/10.1163/9789004332966_010
- Angelika Kratzer. (2021). Chasing Hook: Quantified Indicative Conditionals. In *Oxford University Press eBooks* (pp. 40-57). Oxford University Press. https://doi.org/10.1093/oso/9780198712732.003.0004
- Angelika Kratzer. (1981). Blurred Conditionals. In *Springer eBooks* (pp. 201-209). Springer Netherlands. https://doi.org/10.1007/978-94-009-8453-0_10
- Bijing Li, & Guojun Wang. (2010). The Interval-Valued Truth Degree Theory of the Modal Formulas. In *Advances in intelligent and soft computing* (pp. 207-214). Springer Berlin Heidelberg. https://doi.org/10.1007/978-3-642-15660-1_18
- (1974). Chapter XIII Classical Logic and Modal Logic. In *Studies in logic and the foundations of mathematics* (pp. 311-332). Elsevier. https://doi.org/10.1016/s0049-237x(09)70087-4
- (2017). Counterfactual Conditionals. In *University of Pittsburgh Press eBooks* (pp. 29-48). University of Pittsburgh Press. https://doi.org/10.2307/j.ctt6wrbsj.6
- Monnier, D.. (1959). Source material for radiochemistry - Nuclear science series - Report number 27 - Subcommittee on radiochemistry - Committee on nuclear science - publication number 654, National Academy of Science, National Research Council, Washington D.C., mars 1959. *Analytica Chimica Acta*, *21*, 492. https://doi.org/10.1016/0003-2670(59)80223-3
- Spinosa, D. J., Angle, J. F., Hagspiel, K. D., Hartwell, G. D., Jenkins, A. D., & Matsumoto, A. H.. (2000). Interventional uroradiologic procedures performed using gadodiamide as an alternative to iodinated contrast material. *Cardiovascular and Interventional Radiology*, *23*(1), 72-75. https://doi.org/10.1007/s002709910014
- Dov M. Gabbay, & Nicola Olivetti. (2000). Modal Logics of Strict Implication. In *Applied logic series* (pp. 117-169). Springer Netherlands. https://doi.org/10.1007/978-94-017-1713-7_4
- Dannenberg, E.. (1954). Rapidanalyse; zeit- und material-sparende halbautomatische verdünnungsmethoden. *Analytica Chimica Acta*, *10*, 237-242. https://doi.org/10.1016/s0003-2670(00)89651-8
- Wirth, E. F., Scott, G. I., Fulton, M. H., F. Van Dolah, P. P. Maier, N. Hadle, R., & Key, P. B.. (1996). In Situ Monitoring of Dredged Material Spoil Sites Using the Oyster Crassostrea virginica. *Archives of Environmental Contamination and Toxicology*, *30*(3), 340-348. https://doi.org/10.1007/s002449900046
- Steinnes, E.. (1975). A two-group separation scheme for the determination of eleven trace elements in biological material by neutron activation analysis. *Analytica Chimica Acta*, *78*(2), 307-315. https://doi.org/10.1016/s0003-2670(00)00151-3
- Edwin D. Mares. (2024). C. I. Lewis and His School. In *Cambridge University Press eBooks* (edition 1, pp. 23-50). Cambridge University Press. https://doi.org/10.1017/9781009375283.004 | http://dx.doi.org/10.1017/9781009375283.004
- Russel, E. R.. (1977). The determination of traces of organic material in aqueous solutions. *Analytica Chimica Acta*, *88*(1), 171-176. https://doi.org/10.1016/s0003-2670(01)96062-3
- Eun-Ju Noh. (1998). A Relevance-theoretic Account of Metarepresentative Uses in Conditionals. In *Pragmatics & beyond. New series* (pp. 271-304). John Benjamins Publishing Company. https://doi.org/10.1075/pbns.58.12noh
- Georg Henrik von Wright. (2017). A New System of Modal Logic. In *Routledge eBooks* (edition 1, pp. 89-126). Routledge. https://doi.org/10.4324/9781315823027-6
- van Leuven, H., & Gouverneur, P.. (1964). Manometric precision determination of carbon and hydrogen in milligram amounts of organic material. *Analytica Chimica Acta*, *30*, 328-334. https://doi.org/10.1016/s0003-2670(00)88729-2
- J. A. Faris. (2019). Truth-Functional Logic. (edition 1). Routledge. https://doi.org/10.4324/9780367853983
- Lange, J. H., & Thomulka, K. W.. (2000). Area and Personal Airborne Exposure During Abatement of Asbestos-Containing Roofing Material. *Bulletin of Environmental Contamination and Toxicology*, *64*(5), 673-678. https://doi.org/10.1007/s001280000056
- Rameau, J., Reith, J., & Deys, W.. (1948). Some investigations about the microdetermination of lead in plant material. *Analytica Chimica Acta*, *2*, 823-830. https://doi.org/10.1016/s0003-2670(01)93867-x
- Jan Dejnožka. (2018). Russell’s Relevance Logic. In *Routledge eBooks* (edition 1, pp. 127-167). Routledge. https://doi.org/10.4324/9780429459771-9
- Jaroslaw Pasek. (1995). Ajdukiewicz on Indicative Conditional. In *BRILL eBooks* (pp. 237-248). BRILL. https://doi.org/10.1163/9789004457393_019
- John P. Cleave. (1991). Relevance. In *Oxford University Press eBooks* (pp. 286-308). Oxford University PressOxford. https://doi.org/10.1093/oso/9780198532118.003.0009
- Dixon, K.. (1969). J.B. Dawson and F.W. Heaton, Spectrochemical Analysis of Clinical Material. *Analytica Chimica Acta*, *44*(2), 477. https://doi.org/10.1016/s0003-2670(01)95842-8
- M. Ellickson, R. J. Meeker, M. A. G, K.. (2001). Oral Bioavailability of Lead and Arsenic from a NISTStandard Reference Soil Material. *Archives of Environmental Contamination and Toxicology*, *40*(1), 128-135. https://doi.org/10.1007/s002440010155
- Kai von Fintel. (2019). 15. Conditionals. In *De Gruyter eBooks* (pp. 503-531). De Gruyter. https://doi.org/10.1515/9783110589443-015
- Keekok Lee. (2020). The Notion of Epistemic Implication. In *Routledge eBooks* (edition 1, pp. 86-131). Routledge. https://doi.org/10.4324/9781003044673-3
- Lorne Falkenstein, Scott Stapleford, & Molly de Kao. (2021). Formalization. In *Routledge eBooks* (edition 1, pp. 67-107). Routledge. https://doi.org/10.4324/9781003026532-5
- Luiz Henrique Lopes dos Santos. (2025). Kalmár-style constructive completeness proofs for classical positive propositional calculi. In *Universidade Estadual de Campinas, Sistema de Bibliotecas eBooks* (edition 1, pp. 185-200). Universidade Estadual de Campinas. Sistema de Bibliotecas. https://doi.org/10.20396/isbn9786588097229/cap11
- Shelton, M. E., Chapman, P. J., Foss, S. S., & Fisher, W. S.. (1999). Degradation of Weathered Oil by Mixed Marine Bacteria and the Toxicity of Accumulated Water-Soluble Material to Two Marine Crustacea. *Archives of Environmental Contamination and Toxicology*, *36*(1), 13-20. https://doi.org/10.1007/s002449900437
- Sawyer, M. D.. (2000). Invited commentary: Fuzzy logic— an introduction. *Surgery*, *127*(3), 254-256. https://doi.org/10.1067/msy.2000.104297
- Fujita, M., Komeda, M., Hasegawa, K., Kihara, Y., Nohara, R., & Sasayama, S.. (2001). Pericardial fluid as a new material for clinical heart research. *International Journal of Cardiology*, *77*(2-3), 113-118. https://doi.org/10.1016/s0167-5273(00)00462-9
- Maxwell J. Cresswell, & Jacques Riche. (2026). C.I. Lewis 1918. In *Studies in universal logic* (pp. 1-30). Springer Nature Switzerland. https://doi.org/10.1007/978-3-032-23475-9_1
- Mostofa Nazmul Mansur. (2005). The paradoxes of material implication. https://philpapers.org/rec/MANPOM-8
- Osborne, N., Melena, J., Chidlow, G., & Wood, J.. (2002). A hypothesis to explain ganglion cell death caused by vascular insults at the optic nerve head: possible implication for the treatment of glaucoma.. *American Journal of Ophthalmology*, *133*(2), 301. https://doi.org/10.1016/s0002-9394(01)01387-3
- Oswaldo Chateaubriand. (2014). What is Propositional Logic a Theory of, if Anything?. In *Trends in logic* (pp. 145-180). Springer Netherlands. https://doi.org/10.1007/978-94-007-7548-0_8
- Hoogland, P.. (1948). Methods for the determination of some trace-elements in biological material. *Analytica Chimica Acta*, *2*, 831-838. https://doi.org/10.1016/s0003-2670(01)93868-1
- Winger, P. V., Lasier, P. J., White, D. H., & Seginak, J. T.. (2000). Effects of Contaminants in Dredge Material from the Lower Savannah River. *Archives of Environmental Contamination and Toxicology*, *38*(1), 128-136. https://doi.org/10.1007/s002449910016
- Vojtáš, P.. (2001). Fuzzy logic programming. *Fuzzy Sets and Systems*, *124*(3), 361-370. https://doi.org/10.1016/s0165-0114(01)00106-3
- Lampitt, R., Bett, B., Kiriakoulakis, K., Popova, E., Ragueneau, O., Vangriesheim, A., & Wolff, G.. (2001). Material supply to the abyssal seafloor in the Northeast Atlantic. *Progress in Oceanography*, *50*(1-4), 27-63. https://doi.org/10.1016/s0079-6611(01)00047-7
- Rafał Urbaniak, & Michał Tomasz Godziszewski. (2018). Material Implication and Conversational Implicature in Lvov-Warsaw School. In *Studies in universal logic* (pp. 117-132). Springer International Publishing. https://doi.org/10.1007/978-3-319-65430-0_7
- Keays, R. R., Ganapathy, R., Laul, J., Krähenbühl, U., & Morgan, J. W.. (1974). The simultaneous determination of 20 trace elements in terrestrial, lunar and meteoritic material by radiochemical neutron activation analysis. *Analytica Chimica Acta*, *72*(1), 1-29. https://doi.org/10.1016/s0003-2670(01)82944-5
- Mitrani, R., Rubenstein, J. E., Kois, J. C., & Phillips, K. M.. (2001). Alternative uses of a visible light-polymerized material. *The Journal of Prosthetic Dentistry*, *85*(5), 501-504. https://doi.org/10.1067/mpr.2001.115505
- Sanford Shieh. (2019). Logic and Implication. In *Oxford University Press eBooks* (pp. 336-370). Oxford University Press. https://doi.org/10.1093/oso/9780199228645.003.0010
- Sanford Shieh. (2021). Strict Implication and the Pragmatic A Priori. In *Routledge eBooks* (edition 1, pp. 104-131). Routledge. https://doi.org/10.4324/9781315204369-3
- Sanford Shieh. (2017). Pragmatism, Apriority, and Modality: C.I. Lewis Against Russell’s Material Implication. In *Springer eBooks* (pp. 103-145). Springer International Publishing. https://doi.org/10.1007/978-3-319-52863-2_6
- Seiki Akama, Jair Minoro Abe, & Kazumi Nakamatsu. (2015). Constructive Discursive Logic: Paraconsistency in Constructivism. In *Intelligent systems reference library* (pp. 23-38). Springer International Publishing. https://doi.org/10.1007/978-3-319-19722-7_2
- Storrs McCall, & Arnold Vander Nat. (1969). The System S9. In *Springer eBooks* (pp. 194-214). Springer Netherlands. https://doi.org/10.1007/978-94-010-9614-0_16
- van Puymbroeck, S., & van Der Borght, O.. (1971). Enhancement of strontium absorption in the nitrous oxide-acetylene flame by potassium and sodium and the determination of strontium in biological material. *Analytica Chimica Acta*, *57*(2), 441-446. https://doi.org/10.1016/s0003-2670(01)95136-0
- Safronov, V., Arkhipov, N., Bakhtin, V., Kurkin, S., Scaffidi-Argentina, F., Toporkov, D., Vasenin, S., Würz, H., & Zhitlukhin, A.. (2001). Material erosion and erosion products under plasma heat loads typical for ITER hard disruptions. *Journal of Nuclear Materials*, *290-293*, 1052-1058. https://doi.org/10.1016/s0022-3115(00)00662-0
- Walter J. Schroyens. (2010). Logic and/in psychology: The paradoxes of material implication and psychologism in the cognitive science of human reasoning. In *Oxford University Press eBooks* (pp. 69-84). Oxford University Press. https://doi.org/10.1093/acprof:oso/9780199233298.003.0004
- van der Linden, W.. (1993). Sampling of Heterogeneous and Dynamic Material Systems. Theories of heterogeneity, sampling and homogenizing. *Analytica Chimica Acta*, *281*(1), 225-226. https://doi.org/10.1016/0003-2670(93)85365-q
- Iwata, Y., & Suzuki, N.. (1992). Preparation of pseudo-biological reference material containing all rare earth elements and its application to the assessment of the accuracy of rare earth determination by neutron activation analysis after separation by coprecipitation. *Analytica Chimica Acta*, *259*(1), 159-163. https://doi.org/10.1016/0003-2670(92)85089-o
- Iwata, Y., Imura, H., & Suzuki, N.. (1990). Selective preconcentration of rare earth elements by substoichiometric precipitation of calcium oxalate and its application to the neutron activation analysis of biological material. *Analytica Chimica Acta*, *239*, 115-120. https://doi.org/10.1016/s0003-2670(00)83841-6
- Xu, Y., Ning, G., Zhang, C., Yu, Q., & Xu, Y.. (2000). Application of the miniature specimen technique to material irradiation tests and surveillance for reactor components. *International Journal of Pressure Vessels and Piping*, *77*(12), 715-721. https://doi.org/10.1016/s0308-0161(00)00066-1
<!-- bibliography:end -->
