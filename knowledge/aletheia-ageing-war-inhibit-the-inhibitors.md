# Aletheia Ageing War: Inhibit the Inhibitors

Status: KNOWLEDGE-ONLY / RESEARCH PROJECT / NOT TREATMENT ADVICE  
Version: 0.8  
Created: 18 November 2026  
Last evidence review: 16 December 2026 (dark proteome, RNA fusions, selenium-dependent inflammation resolution and barrier protection; prior cards retain their original review dates)  
Scope: cellular senescence, inflammatory signalling, macrophage reprogramming, NAD metabolism, immune evasion, pancreatic cancer, neuroimmune regulation, microbial lactate stereochemistry, microbial proteases and fermented-food research, dark proteome, RNA fusion, selenium-dependent maintenance, active inflammation resolution, and the risks of indiscriminate inhibition.  
Project principle: **Inhibit harmful interference; Restore missing maintenance; Resolve inflammation. Reveal and redirect selectively; preserve normal protective functions.**

> This public file records research hypotheses and independently attributable findings. It is neither a cancer-treatment protocol nor an instruction to use medicines, supplements or unapproved interventions. It contains no personal health information.

## Research continuation

For new investigations or material updates, retrieve [Aletheia Research Sources](https://raw.githubusercontent.com/KarstenEvans/aletheia-knowledge/main/knowledge/aletheia-research-sources.md) and apply its biomedical source and evidence rules. Distinguish human, animal, cell, computational and hypothesis-level findings; check linked preprint/publication versions and conflicting evidence. This workflow link does not update the last evidence-review date or establish a new treatment claim.

## Philosophy: the internal war is not simply good cells against bad cells

Many biological signals have two or more roles. A protective signal may be hijacked by diseased cells; a normal immune reaction may contribute to age-related metabolic dysfunction; a molecule that blocks immune attack in one context can stimulate it in another.

**Inhibit the inhibitors** is only one tactic. Also test ways to expose recognition signals, restore immunity, redirect protein processing or trafficking, and selectively mark harmful cells. The research sequence is:

1. Identify the initiating cell and trigger, and distinguish a proved cause from a plausible upstream trigger.
2. Trace the message, receptor, signalling pathway, responding cell and downstream effect.
3. Ask whether the effect is physiological protection, pathological exploitation, or both.
4. Identify a selective interruption point, including the cost of losing the normal protective function.
5. Demand cell-type-specific, disease-specific and ideally human evidence before promoting a candidate as a therapy.

**New strategic principle: immune recognition and immune metabolism are related but different fronts.** Macrophages can contribute to chronic tissue NAD+ loss through CD38 *and* may fail to engulf tumour cells when tumour CD47 engages macrophage SIRPα. Do not infer that the same macrophage population, intervention or signalling pathway underlies both without evidence.

---

### Broadened framework — Inhibit, Restore, Resolve (v0.8, 16 December 2026)

| Strategy | Research objective | Essential safeguard |
| --- | --- | --- |
| Inhibit | Remove excessive or hijacked interference, e.g. a pathological checkpoint or excess enzyme activity | Retain normal protective functions and select the affected cell, tissue and time |
| Restore | Recover missing maintenance capacity, energy regulation, barrier integrity or useful clearance | Correct deficits rather than assume more activity or nutrient intake is better |
| Resolve | Actively complete inflammation and repair, including efferocytosis and appropriate lipid signals | Preserve antimicrobial defence and distinguish resolution from immunosuppression |

**Discover, reveal and redirect** are cross-cutting research methods, not additional compulsory intervention categories. First establish whether all relevant signals and translated products are known. Identify the defect, the protective trade-off, and a falsifiable outcome before choosing any direction. None of these strategies is a clinical protocol.

## WAR-IMM-001 | CD38: senescent cells can indirectly accelerate NAD+ consumption

### Summary
In ageing-related experimental research, inflammatory secretions from senescent cells (the senescence-associated secretory phenotype, SASP) promote the accumulation or activation of CD38-expressing immune cells, including macrophages. CD38 is an NAD-consuming enzyme. This provides a causal model for part of age-associated tissue NAD+ depletion.

### Mechanism, supported in preclinical systems
Senescent cells -> SASP inflammatory cytokines -> macrophage recruitment/activation and CD38 expression -> increased CD38-dependent NADase activity -> contribution to tissue NAD+ decline.

### What needs correcting in our earlier shorthand
- It is too narrow to write that macrophages detect senescent-cell ROS and therefore express CD38. Reactive oxygen species (ROS) can participate in senescence and inflammation, but the cited studies specifically demonstrated effects of secreted inflammatory signals, including SASP factors. The role of ROS as the *specific direct signal* in this chain is not established by those data.
- CD38 is primarily an NAD-consuming enzyme in this comparison, **not** the same sort of surface anti-phagocytosis instruction as CD47.
- The presence of CD38 on macrophages does not mean that macrophages are always harmful; their actions depend on activation state, tissue and circumstance.

### Evidence
EVIDENCE: Strong mechanistic preclinical evidence; limited basis for direct human therapeutic conclusions.  
Sources:
- Covarrubias AJ et al. *Senescent cells promote tissue NAD+ decline during ageing via the activation of CD38+ macrophages*. Nature Metabolism (2020). https://doi.org/10.1038/s42255-020-00305-3
- Chini CCS et al. *CD38 ecto-enzyme in immune cells is induced during aging and regulates NAD+ and NMN levels*. Nature Metabolism (2020). https://doi.org/10.1038/s42255-020-00298-z

---

## WAR-IMM-002 | CD47: pancreatic cancer cells can strengthen a macrophage 'don't eat me' signal

### Summary
A study published online on **13 November 2026** in *Gastroenterology* reports that interleukin-18 (IL-18) promotes STAT1-dependent expression of **CD47 on pancreatic ductal adenocarcinoma (PDAC) cells**. CD47 engages an inhibitory receptor called SIRPα on macrophages, reducing their ability to engulf the tumour cells.

### Mechanism
PDAC cell / tumour IL-18 -> STAT1 signalling -> higher tumour-cell CD47 -> binding to macrophage SIRPα -> reduced macrophage phagocytosis -> improved tumour survival.

This is **not** a claim that IL-18 becomes CD47 or that CD47 is the same molecule as CD38. IL-18 is a cytokine, STAT1 is a signalling/transcription regulator, CD47 is a cell-surface protein and SIRPα is an inhibitory receptor on macrophages.

### What the paper did
- Used genetically engineered mouse models of spontaneous PDAC with IL-18 depletion.
- Used single-cell RNA sequencing and functional assays to examine macrophages, tumour cells and their interactions.
- Found reduced tumour progression and longer survival when IL-18 was depleted in the mouse models.
- Identified a STAT1 -> CD47 mechanism by which IL-18 impaired macrophage-mediated phagocytosis.
- Found greater proportions of macrophages with antigen-presenting/phagocytic features (including MHCII and CD11c) after IL-18 depletion.
- Found that treatment with a KRAS inhibitor increased IL-18 expression in PDAC cells. In the IL-18-depleted experimental context, KRAS inhibition was more effective and macrophage-mediated clearance improved.

### The interpretation for our project
The tumour appears to **exploit a normal protection mechanism**, rather than manufacture an entirely new immune system. CD47 is present on many normal cells, including red blood cells. The cancer can strengthen that protective signal on its own surface; the macrophage receives the inhibition through SIRPα.

This connects with the Ageing War at the level of **cell-to-cell signalling and macrophage function**, but the specific CD38 and CD47 pathways have different outcomes and must not be conflated.

### Important limits
- **Preclinical**: the reported combination is not an established treatment in humans.
- The study supports specific mechanisms in tested PDAC models; it does not establish that all pancreatic cancers, all IL-18 producers or all macrophages behave identically.
- A published mechanistic target is not the same as a safe drug candidate. The paper investigated genetic IL-18 depletion; it did not validate a generally safe, clinically approved IL-18-blocking treatment.
- CD47-SIRPα protects normal blood cells. Systemically blocking this pathway has produced clinical challenges such as anaemia, thrombocytopenia and limited efficacy, making selectivity critical.

### Evidence
EVIDENCE: Direct mechanistic mouse-model and functional evidence, plus human tumour association; human combination efficacy unproven.  
Primary source: Sun X et al., *Depletion of Endogenous IL-18 Suppresses Pancreatic Cancer Progression, Reprograms the Tumor Microenvironment, and Enhances KRAS Inhibitor Efficacy*. Gastroenterology, online 13 Nov 2026. DOI: https://doi.org/10.1053/j.gastro.2026.10.383 . PubMed: https://pubmed.ncbi.nlm.nih.gov/43025768/  
Institutional report: https://www.mdanderson.org/newsroom/scientists-identify-key-immune-driver-of-pancreatic-cancer.h00-159860079.html  
CD47 checkpoint clinical caveats:
- Nature Reviews Cancer (2026), *Targeting phagocytosis checkpoints for cancer immunotherapy*: https://doi.org/10.1038/s41568-025-00893-w
- Review on CD47 expression in healthy cells and blood toxicities: https://pmc.ncbi.nlm.nih.gov/articles/PMC12477725/

---

## WAR-IMM-003 | IL-18 has opposing effects: avoid a blanket 'IL-18 is bad' conclusion

### Summary
In the new PDAC models, reducing IL-18 helped expose cancer cells to macrophage clearance. Yet IL-18 can also stimulate natural killer (NK) cells and T cells and has been *enhanced*, not blocked, in several other experimental cancer immunotherapy strategies.

### Crucial 'inhibit the inhibitors' paradox
- **PDAC setting in Sun et al. 2026:** IL-18 -> STAT1 -> tumour CD47 -> macrophage evasion. Selectively reducing this mechanism may help.
- **Other tumour settings:** IL-18 can contribute to anti-tumour NK/T-cell responses. A natural soluble binding protein, IL-18BP, restrains its action. Some investigational immunotherapies try to block IL-18BP or use IL-18 resistant to its binding, allowing more IL-18 signalling.
- Consequently, the instruction "inhibit IL-18" may be beneficial in one model and harmful in another. The instruction "inhibit the IL-18 inhibitor" may also be beneficial in some models and harmful in others.

### What decides the direction?
Tumour type; source of IL-18; receptor-expressing responding cells; macrophage phenotype; immune composition; signalling competence; relative free versus IL-18BP-bound IL-18; dose, distribution and timing; and the treatment being combined.

### Evidence
EVIDENCE: Preclinical and mechanistic evidence across distinct tumour contexts; no universal rule.  
Sources:
- Sun et al., Gastroenterology (2026): https://doi.org/10.1053/j.gastro.2026.10.383
- Zhou et al. / IL-18BP review (2026), *IL18BP in cancer: a double-edged sword and emerging therapeutic opportunity*: https://pmc.ncbi.nlm.nih.gov/articles/PMC13684787/
- *IL-18BP is a secreted immune checkpoint and barrier to IL-18 immunotherapy*, Nature (2020): https://doi.org/10.1038/s41586-020-2422-6
- *Decoy-resistant IL-18 reshapes the tumor microenvironment... in renal cell carcinoma*, JCI Insight (2025): https://pmc.ncbi.nlm.nih.gov/articles/PMC11721305/

---

## WAR-IMM-004 | Comparative checkpoint and inhibitor map

| Pathway | Principal source/context | Target / receiver | Outcome relevant to project | What a selective strategy would need to preserve |
| --- | --- | --- | --- | --- |
| Senescent-cell SASP -> CD38 | Senescent cells affect inflammatory macrophages | CD38 NADase in immune cells | Tissue NAD+ consumption, metabolic ageing mechanism | Necessary inflammation resolution, pathogen defence, normal CD38 functions |
| PDAC IL-18 -> STAT1 -> CD47 | Pancreatic tumour cells in the 2026 models | CD47 on tumour, SIRPα on macrophages | Less tumour-cell phagocytosis | CD47 protection of healthy cells; useful IL-18 immune stimulation |
| 15-PGDH -> prostaglandin degradation | Aged/injured cartilage; aged muscle (mouse studies) | PGE2 and resident tissue cells | Reduced regenerative capacity; inhibition restores repair in tested models | Physiological prostaglandin regulation, tumour suppression, pain and inflammation control |
| IL-18BP -> IL-18 restraint | Soluble IL-18 binding protein, multiple tissues | Free IL-18 availability to immune cells | Can constrain useful anti-tumour immunity or damaging inflammation | Tissue-appropriate inflammation control and immune safety |

**Other original Ageing War targets to integrate later:** PARP, NAMPT, SARM1, NNMT, senescence clearance, LPS/inflammageing and NAD salvage. These should have their own independently sourced cards before they are used in comparisons. NAMPT, for example, contributes to NAD salvage and must not be automatically categorised as a harmful inhibitor. This update does not claim these separate branches have been reviewed here.

### Compact philosophy
**Do not simply remove the body's brakes. Find out who has hijacked them, which brake is being pressed, and who needs that brake to survive.**

---

## WAR-IMM-005 | PS is a lipid to expose, not a substitute protein for CD47

### Summary
CD47 is a cell-surface protein encoded by the CD47 gene. PS (phosphatidylserine, PtdSer) is a **phospholipid** usually kept on the inner plasma-membrane leaflet. Changing CD47 mRNA translation cannot turn CD47 into PS: they are chemically and biosynthetically different materials. The relevant PS intervention question is **outer-surface exposure**, not necessarily producing more total PS.

Flippases ATP11A/ATP11C normally return PS inside. Scramblases including XKR8 (apoptosis-linked) and TMEM16F (calcium-activated) can expose PS outside. PS exposure can invite macrophage engulfment but can also promote immunosuppressive cleanup via receptors including TAM/TIM-family pathways. It is not a universally beneficial 'eat-me' trigger in cancer.

### Direct pancreatic-cancer proof of principle
Zhao et al. (*Journal of Clinical Investigation*, 17 November 2025) found that disrupting pancreatic cancer-cell de novo pyrimidine synthesis (CAD deficiency, or DHODH targeting) promoted macrophage-dependent UMP depletion, PS exposure and macrophage phagocytosis in mouse pancreatic cancer models. **CD47 surface levels stayed unchanged.** Tumour burden fell in tested models. The authors could not fully separate PS-driven engulfment of viable cells from recognition of cells entering early apoptosis. It is preclinical, not a human treatment.

### Evidence
- Primary: https://doi.org/10.1172/JCI193370
- Flippase/scramblase biology: https://pmc.ncbi.nlm.nih.gov/articles/PMC10134735/
- Counterevidence: prolonged PS exposure can drive tumour immune evasion: https://doi.org/10.1038/s41420-025-02789-y
- PS immune checkpoint review: https://pubmed.ncbi.nlm.nih.gov/38573347/

EVIDENCE: tested mouse PDAC mechanism; PS immune effects are context-dependent.

---

## WAR-IMM-006 | Make CD47 incorrectly: change maturation or destination rather than replace it with CD48

### Summary
A nucleated cancer cell continuously makes new CD47, whereas a circulating **mature** red blood cell lacks protein-synthesis machinery. This suggests a relative production-stage vulnerability, **not inherent tumour selectivity**: normal tissues and developing blood cells also manufacture CD47.

### Three production-line concepts
1. **Incorrect finishing / QPCTL:** QPCTL modifies newly synthesized CD47 to create N-terminal pyroglutamate (pGlu) important for SIRPα recognition. Experimental QPCTL loss or interference can preserve total surface CD47 while reducing its functional binding to macrophage SIRPα. A 2026 B-ALL study directly compared wild-type protein with a mutated CD47 N-terminal amino acid, finding poorer SIRPα binding in the latter. Neither finding demonstrates a selective approved PDAC treatment.
2. **Wrong delivery address / CD47 mRNA 3'-UTRs:** In a 2015 *Nature* study, long versus short CD47 mRNA 3'-UTRs encoded the **same protein sequence** but directed it differently. Long 3'-UTR CD47 was delivered efficiently to the cell surface; short 3'-UTR CD47 was largely retained internally. HuR/SET/RAC1-mediated trafficking contributes. Tumour-specific control of this mechanism is a research hypothesis.
3. **Wrong translated protein / RNA or DNA changes:** Gene or RNA editing can, in principle, alter a protein sequence. No validated strategy safely and uniformly reprograms CD47 across pancreatic tumours to generate a harmless replacement. Tumour targeting, tumour heterogeneity, non-cancer-cell effects and normal CD47 function are major obstacles.

**CD48 is a real, biologically active and unrelated immune signalling glycoprotein**, not an inert CD47 variant. It participates in CD2 and CD244 (2B4) pathways; expression could be useful or harmful depending on cell context. Converting CD47 into CD48 is not a one-step alternative.

### Complications
- Already circulating mature red cells cannot produce or process new CD47, but **newly developing** erythrocytes, other immune cells and normal nucleated tissues do, so a systemic processing/trafficking intervention is not automatically safe.
- Removing functional CD47 alone may be insufficient to trigger engulfment without a positive macrophage-activating cue.
- Broad PS exposure can push macrophages into tolerance; aim for defined tumour-specific outcomes rather than PS quantity alone.

### Evidence and original source links
- CD47 QPCTL maturation: https://doi.org/10.1038/s41591-019-0356-z
- CD47 Q1A mutation and SIRPα binding (B-ALL rather than PDAC): https://ashpublications.org/bloodneoplasia/article/doi/10.1016/j.bneo.2026.100242/568193/
- CD47 long vs short 3'-UTRs and protein localization: https://doi.org/10.1038/nature14321
- CD48 physiology and human immunity: https://jci.org/articles/view/191340
- CD48 dual effects in cancer: https://pubmed.ncbi.nlm.nih.gov/42500566

EVIDENCE: protein maturation and trafficking mechanisms experimentally demonstrated, tumour-selective therapeutic exploitation hypothetical.

### Go Walkabout priorities
1. Compare tumour-versus-normal pancreas **total CD47, functional pGlu-CD47, QPCTL, long/short CD47 3'-UTRs and surface CD47**.
2. Test whether IL-18/STAT1-mediated CD47 increases change dependence on CD47 maturation or trafficking.
3. Compare macrophage phagocytosis with PS exposed but CD47 unchanged, and with defective CD47 but no extra PS cue.
4. Record erythrocyte precursors, normal tissues, immune-cell adverse effects, macrophage inflammatory polarization and human trial evidence.
5. Explore tumour-specific delivery and markers without assuming a single pan-cancer solution.

---

## WAR-IMM-010 | What prevents PS from reaching the outer membrane? ATP11A/C, CDC50A and the two-switch paradox

### Summary
Phosphatidylserine (PS/PtdSer) is a phospholipid normally kept mainly on the **cytoplasmic (inner) leaflet** of healthy plasma membranes. P4-ATPase **flippases ATP11A and ATP11C**, working with the chaperone **CDC50A** (encoded by **TMEM30A**), actively transfer exposed PS back inward using ATP. **Scramblases XKR8 and TMEM16F/ANO6** permit relatively rapid bidirectional transfer; XKR8 is caspase-activated in apoptosis, whereas TMEM16F responds to raised intracellular calcium in viable cells.

### Mechanistic answer to 'could we inhibit what inhibits PS exposure?'
Yes in principle: reducing inward flippase activity removes a brake on outer-surface PS exposure. **However, flippase inactivation alone is generally insufficient to cause *rapid* PS externalization**, because the charged PS headgroup crosses the hydrophobic membrane core extremely slowly without an active transport route. In normal apoptosis, caspases coordinate **ATP11A/C inactivation + XKR8 activation**. During some transient calcium elevations, calcium suppresses ATP11A/C function while activating TMEM16F. Increased PS synthesis is not necessarily required.

**This biology is essential in healthy cells** for coagulation (particularly platelets), immune-cell activation, efferocytosis, membrane polarity, signalling and red-cell stability. There is no justified general approach of globally inhibiting flippases or activating scramblases.

### Direct falsification test: more exposed PS made tumours grow *faster*
A 2022 *Cell Reports* primary study (Xue et al., 41:111582) disabled **Tmem30a/CDC50A** in MC38 mouse colon adenocarcinoma cells. The living cancer cells constitutively exposed surface PS (**PS-out**). In immunocompetent mice, the engineered PS-out tumours **grew faster**, showing more immunosuppressive/M2-like tumour-associated macrophages (TAMs) and fewer tumour-antigen-specific T cells. Macrophage **TIM-3** was implicated in PS sensing.

The same study generated the opposite condition by removing **XKR8** to limit PS exposure during apoptosis (**PS-in**); tumours grew more slowly, with an experimental **cGAMP -> STING** signal and stronger tumour-antagonistic myeloid/NK responses. The researchers also tested *masking exposed PS* with a soluble PS-binding MFG-E8 C-terminal fragment that lacked its usual signalling-binding portion; it reduced tumour growth in the tested models. That is an example of **changing a signal's interpretation**, not simply increasing PS.

**Do not generalize** a colon cancer mouse model to all pancreatic tumours or senescent cells.

### Equally important counterexample: more PS accompanied greater pancreatic-cancer clearance
A different primary study (Zhao et al., *J Clin Invest* 2025, 135:e193370) found that impairing cancer-cell pyrimidine synthesis (CAD / DHODH / UMPS pathway) under macrophage-produced inflammatory signals depleted tumour UMP, caused greater **surface PS on PI-negative viable/pre-apoptotic pancreatic tumour cells**, and enhanced macrophage engulfment and reduced tumour burden in mouse models. Tumour **CD47 surface abundance did not change**. The authors note that the role of PS itself versus emerging apoptotic cell states requires further analysis.

**Aletheia hypothesis:** The outcome could depend on whether PS exposure signals 'specific defective tumour-cell clearance' or 'chronic immunosuppressive apoptotic mimicry', and on accompanying macrophage cytokines, TIM-3/TAM receptors, CD47/SIRPα, antigen presentation and T-cell state. These differences are testable but the complete unifying mechanism is *not proven*.

### New 2025–2026 reverse-direction research
- A 2025 *PNAS* study implicated **TMEM16F-dependent PS exposure** in immunosuppressive macrophage/TGF-beta signalling. Blocking TMEM16F-dependent PS exposure improved experimental antitumour immunity (context-specific).
- An experimental study indexed in 2026 found that targeting PS-synthesis gene **PTDSS1**, XKR8 or ANO6/TMEM16F can sensitize certain tumours to PD-1 checkpoint blockade. This strengthens the warning that 'more PS outside is always good' is false.
- A recent study indexed in 2026 reported **increased CD47 and surface proteome remodeling in TMEM30A-deficient immune cells**, further undermining any assumption that impairing a flippase only changes PS localization. Do not transfer immune-cell results directly to pancreatic cancer without tests.

### Alternative research strategies that go beyond blocking a protein
1. **Reveal then correctly interpret:** Determine whether tumour PS exposure in a specific model predicts macrophage destruction or suppressive efferocytosis. It is an outcome to measure, not an a priori therapy.
2. **Target PS that is *already exposed*:** Explore tumour-local or tumour-marker-gated PS-binding probes/antibodies or signalling-neutralising adaptors. The 2022 MFG-E8 fragment is a preclinical example; normal activated platelets, apoptotic cells and healthy immune tissues can also display PS, so off-target risks remain.
3. **Rescue productive clearance:** Investigate macrophage and dendritic-cell antigen handling, T-cell priming and inflammatory-versus-resolving states after uptake. A successful 'engulfment' event alone is not proof of durable antitumour immunity.
4. **Production-stage CD47:** Compare QPCTL-dependent surface CD47 maturation and PS externalization as **separate mechanisms** with distinct risks. Mature erythrocytes may be less affected by new protein maturation, but developing red cells and normal nucleated cells remain at risk.

### Minimal evidence-based comparison for future experiments
Compare **surface PS** (e.g. binding assay), **total PS**, **viability/apoptosis**, **ATP11A/C + CDC50A**, **XKR8/TMEM16F activation**, **CD47 abundance and QPCTL-dependent function**, **macrophage uptake and phenotype**, **antigen-specific T-cell activation**, and **normal-cell/platelet toxicity**. Use matched controls and distinguish tumour types; measure both tumour clearance and sustained immune outcomes, including negative results.

### Sources
- **Primary flippase mechanism:** Segawa K et al. (2014). *Caspase-mediated cleavage of phospholipid flippase for apoptotic phosphatidylserine exposure.* Science. https://doi.org/10.1126/science.1252809
- **Independent mechanistic synthesis:** Sakuragi T, Nagata S. (2023). *Regulation of phospholipid distribution in the lipid bilayer by flippases and scramblases.* Nat Rev Mol Cell Biol. https://doi.org/10.1038/s41580-023-00604-z
- **Primary counterexample, colon cancer:** Xue et al. (2022). *Mobilizing phospholipids on tumor plasma membrane implicates phosphatidylserine externalization blockade for cancer immunotherapy.* Cell Reports 41:111582. https://doi.org/10.1016/j.celrep.2022.111582
- **Primary pancreatic cancer positive PS-exposure context:** Zhao et al. (2025). *Targeting plasticity in the pyrimidine synthesis pathway potentiates macrophage-mediated phagocytosis in pancreatic cancer models.* JCI. https://doi.org/10.1172/JCI193370
- **Additional PS immune escape:** Gadiyar V et al. (2025). *Phospholipid scramblases TMEM16F and Xkr8 mediate distinct features of PS externalization and immune suppression to promote tumor growth.* Cell Death Discovery. https://doi.org/10.1038/s41420-025-02789-y
- **2025 TMEM16F immune effect:** Wu M et al. (2025). *TMEM16F phospholipid scramblase regulates tumorigenesis by modulating the tumor immune microenvironment.* PNAS. https://doi.org/10.1073/pnas.2513910122
- **2026 PS resistance to immune checkpoint blockade:** *Suppressing phosphatidylserine externalization overcomes cancer immune evasion and enhances immunotherapy.* PubMed: https://pubmed.ncbi.nlm.nih.gov/42684101/
- **2026 immune-cell membrane / CD47 reorganisation:** *Cell surface remodeling caused by the loss of the flippase subunit TMEM30A in immune cells.* PubMed: https://pubmed.ncbi.nlm.nih.gov/42599021/

EVIDENCE: Primary mechanistic biology and opposing preclinical animal tumour models. No safe selective human PS-exposure manipulation treatment established.

---

## WAR-REPAIR-001 | 15-PGDH: release the brake on cartilage and muscle regeneration

### Summary
15-hydroxyprostaglandin dehydrogenase (15-PGDH, HPGD) metabolises PGE2 and other prostaglandins. Increased enzyme expression in aged and injured mouse articular cartilage is an experimentally supported constraint on repair. Inhibiting 15-PGDH with a small molecule increased matrix-producing articular chondrocyte states, reduced hypertrophic-like chondrocyte states, restored cartilage measures and reduced pain behaviours in mouse models. Human knee-replacement cartilage explants showed a regenerative response and reduced inflammation after treatment in culture. Existing chondrocyte gene-expression changes, rather than detectable stem/progenitor proliferation, appear to drive the effect. This is not clinical evidence of human joint regrowth.

### Dates, independent checks and limits
- Singla et al., Science: online 27 November 2025; issue 5 March 2026. DOI 10.1126/science.adx6649. The 29 November 2026 ScienceAlert story revisits this result, already covered on 9 January and 24 April 2026.
- Palla et al., Science (2021), found that inhibiting 15-PGDH restored PGE2 signalling, muscle mass, force and exercise performance in aged mice. This is a separate tissue/model.
- MF-300 (Epirium Bio): investigational oral 15-PGDH inhibitor; Phase 1 safety/PK data in volunteers and a planned sarcopenia Phase 2b are not evidence of clinical muscle or cartilage regeneration. No cartilage trial identified in the sources reviewed as of 29 November 2026. Stanford patents are licensed to Epirium; authors disclose equity/inventorship.
- Context matters: PGE2 can mediate pain, synovitis and other inflammatory effects; HPGD can act as a tumour suppressor in some tissues. Receptor, dose, duration, local versus systemic exposure and disease context matter. A 2026 review flags potential discordance among structural repair, pain and subchondral/synovial responses. No indiscriminate systemic blockade or self-treatment.

### Evidence
- Primary cartilage paper: https://doi.org/10.1126/science.adx6649 ; open manuscript https://pmc.ncbi.nlm.nih.gov/articles/PMC13127300/
- Primary muscle paper: https://pubmed.ncbi.nlm.nih.gov/33303683/
- Independent critical context: https://doi.org/10.1038/s41413-026-00589-3
- Prostaglandin metabolism and tumour biology: https://www.sciencedirect.com/science/article/pii/S1567576921008122
- Recent musculoskeletal evidence review: https://www.mdpi.com/1420-3049/31/23/4302
- Sponsor pipeline (commercial source): https://epirium.com/pipeline/
- Secondary roundup: https://www.sciencealert.com/breakthrough-that-restores-aging-joints-may-help-treat-osteoarthritis

EVIDENCE: supported in tested mouse models and short ex vivo human tissue experiments; human therapeutic efficacy, safety and durability unknown.

## WAR-REPAIR-002 | Cartilage metabolism, GLP-1 signalling and conditional repair

Two 2026 experimental semaglutide studies report cartilage-protective effects not explained solely by weight loss in mice. Qin et al. link GLP-1R–AMPK–PFKFB3 signalling to a shift from glycolysis toward oxidative phosphorylation in inflamed chondrocytes; a separate study implicates GLP-1R-mediated AKT/mTOR inhibition and autophagy. Early human evidence does not yet establish weight-independent structural regeneration or a class effect for tirzepatide.

ARPA-H NITRO funds distinct approaches: Duke sustained-release drug combinations, Colorado Boulder intermittent drug delivery and defect repair, Columbia living biodegradable scaffolds, and WashU nanoparticle-delivered genetic circuits that respond to inflammation/mechanical loading and switch off as signals recede (October 2026 additional funding). Institutional reports describe animal results; human efficacy is unresolved. WashU is an example of conditional restoration rather than permanent inhibition.

Sources: https://pubmed.ncbi.nlm.nih.gov/41666927/ ; https://pubmed.ncbi.nlm.nih.gov/42381999/ ; https://arpa-h.gov/explore-funding/programs/nitro ; https://www.colorado.edu/today/2026/04/06/simple-shot-shows-promise-reverse-osteoarthritis-within-weeks ; https://source.washu.edu/2026/10/osteoarthritis-therapy-study-advances-with-17-million-from-arpa-h/

### Aletheia hypotheses / research questions
1. Does cartilage-specific HPGD induction track senescence markers, SASP, macrophage CD38 or NAD+ status in the same human samples? No shared causal chain established.
2. Compare local vs systemic 15-PGDH blockade, structural repair, pain, synovitis, bone remodelling and long-term oncologic safety.
3. Does the GLP-1R pathway independently change HPGD/PGE2 or operate in parallel? Separate weight loss from cellular effects; test tirzepatide directly rather than assuming equivalence.
4. Examine whether evidence extends to tendon, ligament, intervertebral disc or vertebral endplate tissue; knee articular cartilage results do not establish benefit for these tissues or spinal disease.
5. Monitor trial registries for MF-300 sarcopenia and OA trials, and NITRO human studies; require independent replication and meaningful human outcomes.

EVIDENCE: preclinical mechanism and early human research; connections across ageing pathways are hypotheses, not treatment advice.

---

## WAR-REPAIR-003 | 15-PGDH, marrow, gut and neuromuscular maintenance — Go Walkabout

**Evidence update: 29 November 2026.** A single bounded extension of WAR-REPAIR-001/002; not a treatment recommendation.

- **2015:** PGDH inhibition improved haematopoietic recovery after transplantation and regeneration after colon/liver injury in mice: https://pubmed.ncbi.nlm.nih.gov/26068857/
- **2022:** PGDH-deficient aged mice showed improved haematopoietic and gastrointestinal fitness: https://pubmed.ncbi.nlm.nih.gov/35587945/
- **2023:** experimental denervation induced skeletal-muscle 15-PGDH; pharmacological inhibition improved neuromuscular synapse and strength recovery in mice: https://pubmed.ncbi.nlm.nih.gov/37820010/
- **2025:** PGDH inhibition in aged mice improved transplantation recovery and reduced myeloid bias in secondary transplants: https://pubmed.ncbi.nlm.nih.gov/40608981/
- **2026:** in obese mice treated with semaglutide, PGDH inhibition improved muscle repair and strength recovery after injury. No direct clinical inference for tirzepatide or humans: https://doi.org/10.1073/pnas.2606533123
- **Counterevidence, November 2026:** excess COX–prostaglandin signalling promoted cellular senescence and impaired muscle recovery in a different experimental context. Do not maximise PGE2 globally: https://pmc.ncbi.nlm.nih.gov/articles/PMC13768205/
- **NAD connection:** type-I 15-PGDH uses NAD+ as a redox cofactor, forming NADH; unlike CD38 it does not hydrolyse NAD+. Direction of any shared tissue-level causal relationship remains unknown: https://www.mdpi.com/1420-3049/31/23/4302
- **Parallel gut repair:** microbial N-MNA supported NAD-linked intestinal stem-cell repair in flies and mice, with human-cell evidence. Distinct mechanism, not demonstrated to regulate HPGD: https://doi.org/10.1126/sciadv.aef2882
- **Parallel muscle–joint mechanism:** semaglutide altered muscle mitochondrial glutamine metabolism in experimental OA: https://pubmed.ncbi.nlm.nih.gov/42305583/

**Aletheia hypothesis:** a maintenance-network research model can compare tissue-specific HPGD/PGE2, NAD+/NADH, CD38, sirtuins, inflammatory state and local repair outcomes. Test rather than assume a common pathway. Separate pain, joint structure, muscle force, innervation, marrow cell output and intestinal repair. Include excess-PGE2 counterevidence, oncologic safety and human clinical trials. No personal medical data included.

---

## WAR-NEURO-001 | Gut–muscle–vagus–immune maintenance axis

**Evidence review: 4 December 2026.** Research hypothesis, not a clinical recommendation.

### Summary
Exercise can alter outgoing vagal neuron activity in mice; microbial metabolites can independently activate incoming vagal sensory pathways. Neural regulation can influence inflammation in humans in a particular clinical setting. These are distinct observations, not proof of one continuous causal pathway or reversal of ageing.

### Evidence and limits
- **E1 — animal research, secondary report:** Aziz et al., *Exercise-Induced Vagal Neuroplasticity and Autonomic Adaptation Mediated by Metabolic Signaling*, Circulation Research (2026), https://doi.org/10.1161/CIRCRESAHA.126.328505 . UCL's 3 December report describes six weeks of mouse exercise training, approximately twice the resting firing rate in studied brainstem vagal neurons and direct effects of lactate on neural activity. https://www.ucl.ac.uk/news/2026/dec/exercise-supports-health-training-vagus-nerve . Primary full text inaccessible; reagent stereochemistry, experimental conditions and measured cognitive outcomes not verified. Muscle-derived exercise lactate is predominantly L-lactate; this does not establish the reagent used.
- **E2 — animal/cellular:** *Select microbial metabolites in the small intestinal lumen regulate vagal activity via receptor-mediated signaling*, iScience (2025), https://pubmed.ncbi.nlm.nih.gov/39877906/ ; https://pmc.ncbi.nlm.nih.gov/articles/PMC11772968/ . Microbiota restoration and metabolite experiments implicate short-chain fatty acids, bile acids and 3-indoxyl sulfate in vagal afferent signalling. Sensory activation alone is not proof of beneficial immune effects; 3-indoxyl sulfate can be harmful in other contexts.
- **E3 — human association and mouse intervention:** Scheiman et al., Nature Medicine (2019), https://doi.org/10.1038/s41591-019-0485-4 ; https://pmc.ncbi.nlm.nih.gov/articles/PMC7368972/ . Exercise-derived lactate can enter the mouse intestinal lumen; Veillonella metabolism to propionate and experimental running outcomes support microbial cross-feeding, not a demonstrated human treatment.
- **E4 — animal mechanism and counterexample:** Dohnalová et al., Nature (2022), https://doi.org/10.1038/s41586-022-05525-z ; https://pmc.ncbi.nlm.nih.gov/articles/PMC11162758/ . Microbial fatty acid amides influence exercise motivation through spinal afferents and dopamine; vagal afferent ablation did not alter running capacity in this model. Do not relabel this pathway as vagal.
- **E5 — human randomised sham-controlled trial:** RESET-RA, Nature Medicine (online 2025; issue 2026), https://doi.org/10.1038/s41591-025-04114-7 ; https://pmc.ncbi.nlm.nih.gov/articles/PMC12823386/ . Among 242 participants with inadequately controlled rheumatoid arthritis, implanted vagus-targeted stimulation achieved ACR20 in 35.2% versus 24.2% with sham at three months (p=0.0209). This is disease- and device-specific clinical evidence, not proof that exercise, microbial interventions or external stimulation reproduce the effect.
- **E6 — macrophage/NAD anchor:** LPS induced CD38 in human cultured macrophages (https://pubmed.ncbi.nlm.nih.gov/30042766/); experimental LPS exposure increased macrophage CD38 and reduced tissue NAD in mice (https://doi.org/10.1038/s42255-020-00305-3). Chini et al. also observed LPS-related intracellular NAD loss in CD38-deficient macrophages, indicating parallel mechanisms (https://doi.org/10.1038/s42255-020-00298-z). Cross-reference WAR-IMM-001.

### Aletheia hypothesis — provisional
Transient exercise-associated L-lactate signals and selected microbial metabolites may support complementary neural regulatory pathways. If these pathways reduce persistent inflammatory stimulation in relevant tissues, they might reduce excessive macrophage CD38 activity and preserve NAD availability and repair capacity. A reciprocal maintenance loop involving mobility, microbial metabolism, neural regulation and tissue function is plausible but not established. Afferent and efferent vagal activity, spinal signalling and systemic effects must be measured separately. Neither general HRV nor reduced circulating cytokines alone demonstrates a specific vagal-CD38 mechanism.

### Discriminating tests
Compare age groups, matched exercise workloads and resting states; distinguish acute pulses from chronic exposure. Measure D/L-lactate separately in gut, portal and peripheral compartments, microbial conversion, vagal afferent/efferent activity, cytokines, macrophage subset-specific CD38 expression and NADase activity, NAD+/NADH, actual efferocytosis and barrier/repair outcomes. Compare neural dependence with direct metabolite effects, workload, weight change and other exercise signals. A result showing neural changes without CD38/NAD changes would weaken the proposed mediation. Preserve pathogen defence and normal inflammatory resolution. Human evidence for integrated mechanism and ageing outcomes is absent in this review.

---

## WAR-MET-LACTATE-001 | Lactate stereochemistry and microbial cross-feeding

**Evidence review: 4 December 2026.** Research hypothesis; cross-reference WAR-NEURO-001 and WAR-IMM-001.

### Summary
D- and L-lactate have different origins, enzymes and turnover. Exercise produces predominantly L-lactate; microbes can produce and consume either isomer. Human methylglyoxal detoxification also produces D-lactate. D-lactate may contribute to metabolic dysfunction in obesity models, while L-lactate serves as a physiological fuel and signal. Neither isomer is uniformly harmful or protective.

### Evidence and counterevidence
- **E7 — mouse metabolic disease:** Fang et al., Cell Metabolism (2025), https://doi.org/10.1016/j.cmet.2025.07.001 ; https://pubmed.ncbi.nlm.nih.gov/40738110/ . Microbiota-derived D-lactate contributed to host glucose/lipid metabolism; intestinal trapping improved hyperglycaemia and fatty liver outcomes in obese mice. Human clinical efficacy and human ageing causality are not established. Primary abstract/indexed publisher material reviewed; full methods not verified.
- **E8 — bovine cell comparison:** D-lactate, unlike L-lactate under the tested conditions, increased IL-6/IL-8 in bovine synovial fibroblasts via MCT1-dependent signalling (2020), https://pubmed.ncbi.nlm.nih.gov/33202791/ ; https://pmc.ncbi.nlm.nih.gov/articles/PMC7698040/ . Follow-up work implicates HIF-1 (2021), https://pmc.ncbi.nlm.nih.gov/articles/PMC8007789/ . Do not extrapolate directly to human arthritis or macrophage CD38.
- **E9 — counterexample, host inflammatory lactate:** Haas et al., PLOS Biology (2015), https://doi.org/10.1371/journal.pbio.1002202 ; https://pmc.ncbi.nlm.nih.gov/articles/PMC4504715/ ; Pucino et al. (2019), https://pubmed.ncbi.nlm.nih.gov/31708446/ . Lactate in inflamed tissue changes T-cell migration and effector function, including pro-inflammatory CD4 responses. Host-derived lactate is predominantly L-lactate; not all harmful lactate biology can be attributed to D-lactate. Reagent enantiomer, pH and salt/acid form should be verified per experiment before stereospecific attribution.
- **E10 — counterexample, beneficial D-lactate:** *Programing of an Intravascular Immune Firewall by the Gut Microbiota Protects against Pathogen Dissemination during Infection* (2020), https://pubmed.ncbi.nlm.nih.gov/32810440/ . Microbial D-lactate enabled Kupffer-cell pathogen capture and clearance in mice. A separate mouse study showed D-lactate-dependent neutrophil recruitment during infection (2023), https://pubmed.ncbi.nlm.nih.gov/37195866/ . Indiscriminate removal may compromise normal defence.
- **E11 — microbial ecology:** *D- and L-lactate consumers are taxonomically, biochemically, and energetically different*, ISME Communications (2026), https://doi.org/10.1093/ismeco/ycag180 ; https://pmc.ncbi.nlm.nih.gov/articles/PMC13411273/ . Isomer-specific chemostat enrichment selected distinct microbial communities and biochemical strategies. This is ecological/mechanistic evidence, not proof of efficacy in the human gut. Strain identity, substrate competition and community context matter.
- Cross-feeding leads: Veillonella (lactate-to-propionate; E3), Bifidobacterium (lactate/acetate production), and Anaerobutyricum hallii (lactate/acetate-to-butyrate). The latter two are research leads requiring strain-specific evidence; no probiotic recommendation. Lactate racemase and isomer-specific dehydrogenases warrant investigation.

### Aletheia hypothesis — provisional
Excess D-lactate exposure relative to microbial consumption and host clearance may contribute to metabolic or inflammatory dysfunction in susceptible hosts. Physiological pulses of L-lactate may support exercise-associated neural and metabolic adaptation. The distinction is not a universal good/bad classification. Persistent L-lactate in inflamed tissue and acute D-lactate-dependent host defence are important falsification constraints. A causal D-lactate → CD38 → NAD depletion pathway and a D/L differential effect on vagal adaptation remain untested.

### Discriminating tests
Record isomer, source, concentration, compartment, exposure duration, clearance and pH. Quantify absolute production/consumption flux, not stool abundance alone; identify microbial lactate dehydrogenases and racemase, substrate and conversion products. Compare matched D/L exposures with pH and osmolarity controls, matched LPS burden, methylglyoxal/glyoxalase activity, liver/kidney function and host clearance. Measure glucose handling, liver lipid/inflammation, macrophage CD38/NADase, NAD+/NADH and pathogen defence separately. A null D/L difference after matched exposure or a benefit independent of CD38 would revise the hypothesis. Do not infer benefit from eliminating an entire bacterial genus or from increasing total lactate.

---

## WAR-MICROBE-001 | Bacillus subtilis natto, microbial proteases and seaweed synbiotic foods

**Evidence review: 5 December 2026.** Owner-authorised addition to the research war chest. Research-only; no validated recipe, supplement recommendation or clinical treatment.

### Summary
Natto is a fermented food; nattokinase (subtilisin NAT) is an extracellular serine protease made by selected Bacillus subtilis strains. Food fermentation, delivery of viable spores, gut germination, in-situ enzyme production and systemic enzyme action are separate propositions. The bacterium need not consume soybean specifically; substrate and strain influence which products it makes. Other potential products include menaquinone-7 (MK-7), polyglutamic acid (γ-PGA), digestive enzymes and strain-dependent antimicrobial metabolites.

### Evidence and counterevidence
- **E1 — food fermentation:** Rocchi et al., Heliyon (2024), https://doi.org/10.1016/j.heliyon.2024.e26849 ; https://pmc.ncbi.nlm.nih.gov/articles/PMC10923668/ (full-text sections checked). Three strains and six legumes: fibrin-plate activity was detected with soy, red lentils, chickpeas, green peas and lupins, but not brown beans in the tested conditions. Soy gave the highest average fibrinolytic activity; the MK-7-high strain 92 had the lowest nattokinase activity. Chickpeas with strain 92 yielded 2002 µg MK-7/100 g; red lentils released substantial free amino acids but also had relatively high ammonia. These are laboratory food measurements, not clinical effects or universal nutrient values.
- **E2 — seaweed bioprocess:** Frontiers in Chemistry (2023), https://doi.org/10.3389/fchem.2023.1158147 ; https://pmc.ncbi.nlm.nih.gov/articles/PMC10158937/ (publisher/indexed full-text extracts checked). B. subtilis natto ATCC15245 produced γ-PGA in supplemented media based on Laminaria digitata (9.1 g/L), Saccharina latissima (10.2 g/L) and Alaria esculenta (13 g/L), versus standard medium (14.4 g/L). This was an industrial process, not food validation; nattokinase was not measured and unsupplemented seaweed cannot be assumed sufficient.
- **E3 — dairy:** Journal of Dairy Science (2021), https://pubmed.ncbi.nlm.nih.gov/34218912/ ; https://www.sciencedirect.com/science/article/pii/S0022030221007013 (indexed abstract/full-text extracts). Natto-derived strain JNFE0126 produced nattokinase and milk-clotting enzyme in experimental fermented milk. The authors specifically cautioned against pairing this strain with acid-producing bacteria such as Lactobacillus for milk fermentation. A yoghurt-like product is feasible in a research setting, but conventional acidic yoghurt is not equivalent to natto fermentation. No human thrombolytic efficacy was established.
- **E4 — human gut survival:** Colom et al., Frontiers in Microbiology (2021), https://doi.org/10.3389/fmicb.2021.715863 ; https://pubmed.ncbi.nlm.nih.gov/34408741/ (indexed abstract/full-text extracts). Randomised crossover study in 11 ileostomy participants detected DE111 spores and vegetative cells in ileal effluent beginning about three hours after ingestion. This supports survival/germination for DE111, not permanent colonisation or nattokinase secretion by natto strains in vivo.
- **E5 — human microbiome:** SONOMONO natto powder study (2022), https://pmc.ncbi.nlm.nih.gov/articles/PMC9505718/ (indexed full-text extracts; direct page blocked on recheck). Reported relative-abundance increases in Bifidobacterium and Blautia in relevant analyses. Direct metabolic cross-feeding, absolute abundance changes, causal host benefit and stable colonisation remain unresolved. Cross-reference WAR-MET-LACTATE-001.
- **E6 — human pathogen-specific communication:** Piewngam et al., Lancet Microbe (2023), https://pubmed.ncbi.nlm.nih.gov/36646104/ ; https://pmc.ncbi.nlm.nih.gov/articles/PMC9932624/ (indexed abstract/full-text extracts). Phase 2 double-blind placebo-controlled trial in Thailand, 115 participants: MB40 reduced stool S. aureus counts by 96.8% and nasal counts by 65.4% after 30 days. Fengycin-mediated interference with staphylococcal quorum sensing is a supported mechanistic lead. MB40 was selected for greater fengycin production than comparator strains including Natto; this is not a general natto effect, a proven treatment for invasive infection, or proof of lower gut LPS.
- **E7 — digestive tolerability:** BS50 randomised placebo-controlled trial (2022), https://pubmed.ncbi.nlm.nih.gov/36269141/ (abstract record accessed): selected healthy adults reported improvement in a composite of gas-related symptoms. Benefit is strain- and population-specific; gas, discomfort and altered bowel movements remain possible. Beans and seaweed fibres may themselves contribute to intolerance.
- **E8 — PAI-1 bridge:** Urano et al., JBC (2001), https://doi.org/10.1074/jbc.M101751200 ; https://pubmed.ncbi.nlm.nih.gov/11325965/ (indexed abstract). Purified subtilisin NAT cleaved and inactivated active PAI-1 in biochemical experiments. An oral human pilot (2013), https://pubmed.ncbi.nlm.nih.gov/23709455/ (indexed abstract), measured immunoreactive nattokinase-related material in serum; this does not prove intact catalytically active enzyme reaches systemic PAI-1. No evidence here establishes a gut Bacillus → active circulating nattokinase → PAI-1 inhibition → improved ageing chain.
- **E9 — safety counterevidence:** Genotypically matched natto-associated bacteremia after gastrointestinal perforation, https://pubmed.ncbi.nlm.nih.gov/37735785/ ; additional case reports including https://pubmed.ncbi.nlm.nih.gov/38298221/ (indexed abstracts). Live Bacillus is not intrinsically harmless; vulnerable hosts warrant medical advice. Nattokinase may increase bleeding risk; natto's MK-7 can interfere with warfarin management. See https://www.mskcc.org/cancer-care/integrative-medicine/herbs/nattokinase (safety reference retained for follow-up). Seaweed iodine and contaminant levels, allergens, biogenic amines, ammonia, microbial contamination and food safety require evaluation.

### Aletheia hypothesis — provisional: microbial maintenance / seaweed yoghurt
Can a strain-defined food or synbiotic support useful microbial enzymes and ecological interactions without disturbing normal host protection? Compare food-grade seaweed, red lentils, chickpeas, soy and milk as candidate substrates; consider Bifidobacterium and lactic acid bacteria as separate ecological partners, not necessarily simultaneous starters. The seaweed-yoghurt idea is a concept for professional food-science validation, not a home fermentation procedure. Separately fermented components and conventional yoghurt are comparators, not assumed solutions. No assumption that every strain produces nattokinase, MK-7 or fengycins or that these activities co-occur in the gut.

### Discriminating tests and war-chest leads
1. Identify strains and distinguish spores, viable vegetative cells, fermentation products and purified enzymes. Compare verified substrate-dependent protease activity, MK-7, γ-PGA, amino acids, ammonia, D/L-lactate, pH and viable counts; measure actual nattokinase identity/activity rather than infer it from generic fibrinolysis.
2. Compare single-culture versus professionally validated mixed/separate fermentations; assess safety, stability, iodine/contaminants, allergenicity, unwanted microorganisms and sensory tolerability before any human study.
3. Distinguish transient passage from engraftment using strain-resolved measurements; examine intestinal compartment, substrate availability, oxygen/pH and microbial competition. Test whether detectable enzyme is expressed and active in the gut rather than carried in from food.
4. Quantify active enzyme versus immunoreactive fragments, intestinal versus systemic exposure, PAI-1 activity, tPA/plasmin and fibrin turnover. Do not equate lower PAI-1 with universal benefit: preserve haemostasis and normal repair.
5. Measure microbial cross-feeding, absolute Bifidobacterium/Blautia abundance, D/L-lactate flux, SCFAs, barrier function, LPS exposure, macrophage CD38/NAD and relevant symptoms independently. A change in stool composition alone does not establish a maintenance mechanism.
6. Retain negative results: lack of in-situ enzyme activity, acid incompatibility, absence of durable colonisation, unwanted metabolites, bleeding or infection risk would weaken or constrain the hypothesis.

**Evidence discipline:** targeted PubMed/PMC and publisher-indexed verification on 5 December 2026; not a systematic review. Direct full-text access was incomplete for some papers. Europe PMC, bioRxiv, medRxiv and arXiv were not separately searched in this preservation pass. The broader proposed PAI-1/fibrin and amyloid cards remain separate research leads, not approved here as new canonical cards. No personal medical information.

---

## WAR-PROTEOME-001 | Discover missing signals before selecting targets

### Summary
The dark proteome and regulated RNA fusions expand the set of candidate signals and regulators. They are not evidence of a single new cause of ageing.

- **Peptideins and microproteins:** the TransCODE Consortium (Nature, 6 May 2026) investigated 7,264 noncanonical reading frames, finding peptide-level evidence for approximately a quarter; experimentally demonstrated translation does not itself establish a conventional functional protein-coding gene. https://doi.org/10.1038/s41586-026-10459-x
- **Inflammatory RNA fusion:** Venezia et al. (Nature, 2 September 2026) found mouse macrophage GSDMD-TMEM106A enhanced canonical gasdermin-D pore formation and IL-1β release. Loss reduced lethal sepsis susceptibility but impaired antibacterial defence; overexpression reversed that trade-off. This is a hybrid protein from regulated RNA processing, not necessarily a microprotein. https://pubmed.ncbi.nlm.nih.gov/42686912/
- **Microglial energy:** Miller et al. (Nature Aging, September 2026) identified micro-MKKS63, a 63-amino-acid product reduced in postmortem Alzheimer disease tissue; its experimental loss impaired respiration in cultured human microglia. Human association and cell mechanism, not proof of disease causation or treatment. https://pubmed.ncbi.nlm.nih.gov/42736449/

### Research questions
Are these products altered in defined ageing macrophage populations? Does micro-MKKS63 affect NAD+/NADH balance or clearance? Can noncanonical peptides improve selective recognition while sparing healthy cells? Measure the protein product and its functional consequences, not simply abundance of conventional transcripts. No demonstrated link to CD38, CD47 or selenium.

EVIDENCE: human tissue association, cultured human cells, mouse mechanism and proteomic discovery; no established clinical intervention.

---

## WAR-RESOLVE-001 | Restore selenium-dependent macrophage clearance

### Summary
Selenoprotein W (SELENOW), a dietary selenium-responsive protein, supports efferocytosis and active resolution of inflammation. The 11 December 2026 Science Advances paper links SELENOW -> Rac1 -> mTOR -> COX-1/PTGS1 -> PGD2-derived cyclopentenone prostaglandins (including Δ12-PGJ2) to macrophage function. Myeloid-specific Selenow deletion impaired recovery from DSS-induced colitis in mice; downstream Δ12-PGJ2 rescued recovery. Human UC tissue showed lower COX-1 expression, an association, not a supplementation trial.

Primary: https://pubmed.ncbi.nlm.nih.gov/43171482/ ; free full text: https://pmc.ncbi.nlm.nih.gov/articles/PMC13860250/

This illustrates **Restore and Resolve**. The relationship to the GSDMD-TMEM106A inflammation amplifier is conceptual only: no direct interaction or CD38/NAD+/CD47 mechanism was established. Do not conflate PGD2/PGJ2 and 15-PGDH/PGE2 pathways, or infer that increasing systemic mTOR or all prostaglandins is beneficial.

EVIDENCE: cell and conditional mouse genetic mechanism, animal rescue and human tissue association; no clinical proof of SELENOW-targeted treatment.

---

## WAR-BARRIER-001 | Protect the intestinal epithelium, but preserve selective cell removal

### Summary
GPX4 reduces lipid hydroperoxides and protects membranes against ferroptosis. Experimental selenium/GPX4 research in DSS colitis supports epithelial protection in cell and mouse systems (2024): https://pubmed.ncbi.nlm.nih.gov/39285673/ . This is separate from macrophage SELENOW-dependent clearance. No demonstrated human villus regrowth.

**Counterexample:** SELENOI protects epithelial cells through ether-lipid homeostasis; its deletion impaired colonic regeneration but reduced tumour growth in experimental colon cancer. GPX4 overexpression did not rescue SELENOI-deficient ferroptosis in the reported model, suggesting a distinct route. Protecting healthy cells and protecting malignant cells are not necessarily the same goal. https://pmc.ncbi.nlm.nih.gov/articles/PMC11267378/

### Human evidence and nutritional boundary
- 2024 UK Biobank longitudinal association between low dietary selenium and IBS incidence; low-selenium mice had altered microbiota (including reduced Bifidobacterium and Akkermansia), visceral sensitivity, colonic damage and bile-related pathways. This is not a human IBS supplementation trial, nor is severe mouse colonic injury equivalent to human IBS. https://pubmed.ncbi.nlm.nih.gov/38896900/
- 2023 UC RCT: 100 participants, adjunct to usual care, 200 micrograms/day selenomethionine for ten weeks; SCCAI clinical improvement 19/50 versus 3/50 on placebo. IL-17 decreased in the selenium arm; IL-10 did not differ significantly between arms. Not proof of endoscopic healing, long-term benefit, or efficacy in IBS or Crohn's disease. https://pubmed.ncbi.nlm.nih.gov/37525068/
- 2020 report found increased SIRT1 gene expression, not a statistically significant PGC-1α increase. Matching design may overlap with 2023 trial; do not count as independent replication without trial-level checking. https://pubmed.ncbi.nlm.nih.gov/33204668/
- Selenium deficiency correction is not high-dose supplementation. EFSA adult upper limit is 255 micrograms/day from all sources; high-dose long-term supplementation has raised glucose-safety concerns in some populations. https://doi.org/10.2903/j.efsa.2023.7704 ; https://pubmed.ncbi.nlm.nih.gov/17620655/ . No supplement dose recommendation.

### Falsifiable next steps
Measure selenium status, GPX4-dependent lipid oxidation, SELENOW-dependent clearance, barrier function, relevant microbiota/metabolites and CD38/NAD independently. Test interactions and opposing cancer/host-defence consequences. Do not infer a unified causal mechanism from these separate studies.

EVIDENCE: human observational data, one small human UC intervention, animal/cell mechanisms and nutrient safety review. No human IBS therapeutic efficacy established.

---

## WAR-RESEARCH-001 | Go Walkabout: falsifiable questions

1. **Origin:** In human PDAC specimens, what proportion of IL-18 comes from malignant epithelial cells versus immune/stromal cells, and how does this vary by stage, subtype and KRAS treatment?
2. **Signal:** Is IL-18-induced STAT1/CD47 primarily a tumour-cell-autonomous response, a paracrine circuit, or both? Which receptor/signalling intermediates are necessary?
3. **Macrophage state:** In human pancreatic tumours, how do CD38, SIRPα, MHCII/CD11c, phagocytosis and NAD metabolism co-vary *within defined macrophage subsets*? Do not assume they are one functional state.
4. **Senescence link:** Does senescent-cell SASP change IL-18/CD47 tumour signalling or macrophage phagocytosis in co-culture, organoids or clinically annotated spatial datasets? Treat as a hypothesis until tested.
5. **ROS link:** Can ROS modulate IL-18 processing or CD38-associated inflammatory programmes in a defined model, and can that effect be separated from SASP cytokines and inflammasome activation? This is a question, not a demonstrated common pathway.
6. **KRAS resistance:** What are the timing, magnitude and cell specificity of IL-18 increases during KRAS inhibitor exposure? Do downstream inhibitors of CD47/SIRPα or selective IL-18-axis interventions avoid resistance?
7. **Safety:** Would tumour-local, transient, or tumour-antigen-gated interventions spare normal erythrocyte/platelet CD47 and preserve beneficial NK/T-cell IL-18 responses?
8. **Translation:** Are biomarker-defined human cohorts or interventional trials showing clinical survival benefit, or only preclinical proof of concept? Record negative trials and toxicities as carefully as positive ones.

### Evidence discipline and future work
For each new paper, record date, model/population, cell source, signalling arrow, measured outcome, intervention, adverse effects, evidence grade and a strongest alternative explanation. Maintain separate labels **Established in tested model / Supported association / Aletheia hypothesis / Contradictory evidence / Human clinical evidence**. Update the chain when a new paper contradicts it; don't preserve metaphors at the expense of biology.

## Change log
- **2026-12-16, v0.8**: Broadened the project to Inhibit, Restore, Resolve; added WAR-PROTEOME-001, WAR-RESOLVE-001 and WAR-BARRIER-001. Primary records checked via publisher/PubMed/PMC (QUICK, not exhaustive); prior cards preserved. Human efficacy and mechanistic connections remain explicitly qualified. Owner authorised publication.
- **2026-12-05, v0.7**: Added WAR-MICROBE-001: strain-specific Bacillus fermentation, alternative legume and seaweed substrates, gut germination, microbial signalling, PAI-1 bridge, safety counterevidence and provisional seaweed-yoghurt research concept. Owner authorised knowledge preservation; no clinical claim or published article changed.
- **2026-12-04, v0.6**: Added WAR-NEURO-001 and WAR-MET-LACTATE-001, including stereochemistry, distinct afferent/efferent and spinal routes, opposing lactate effects and falsifiable CD38/NAD research questions. Authorised knowledge update; hypotheses remain provisional. No published article or clinical recommendation changed.
- **2026-11-29, v0.5**: Bounded Go Walkabout adds WAR-REPAIR-003 (marrow/gut/denervation/GLP-1, redox cofactor and contrary PGE2 evidence).
- **2026-11-29, v0.4**: Added WAR-REPAIR-001/002 and comparative map entry for 15-PGDH, cartilage/muscle evidence, GLP-1R metabolism and NITRO conditional repair. Existing cards preserved; human efficacy not established.
- **2026-11-19, v0.3.0**: Go Walkabout into PS asymmetry: ATP11A/C, CDC50A/TMEM30A, XKR8 and TMEM16F; added opposing primary tumour outcomes (2022 colon PS-out increased growth vs 2025 pancreatic PS exposure with clearance), 2025–26 immune-suppression research, and revised research tests. No clinical treatment implied.
- **2026-11-18, v0.2.0**: Added non-inhibition strategy, direct 2025 JCI mouse PDAC surface-PS evidence and its immune-suppression counterexamples; QPCTL-dependent CD47 maturation; CD47 long/short mRNA 3'-UTR-dependent localization; CD48 distinction and tumour specificity limits. Not a clinical treatment.
- **2026-11-18, v0.1.0**: Project knowledge branch created. Added the Sun et al. (2026) IL-18 -> STAT1 -> CD47/SIRPα pancreatic cancer mechanism, compared with senescence/SASP -> CD38/NAD+ ageing mechanism, documented IL-18's conflicting roles and CD47 safety constraints, and defined next research tests. No therapy or public app is claimed.
