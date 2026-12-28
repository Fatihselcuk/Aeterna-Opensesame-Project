# Aeterna OpenSesame Project: 100 experiments for OpenSesame

A library of 100 ready-to-run experiments in cognitive and experimental psychology for [OpenSesame](https://osdoc.cogsci.nl/) 4. Each experiment is based on a published article, comes with its references and documentation, and can be opened, run and changed in OpenSesame.

*Türkçe: OpenSesame 4 için 100 hazır deney. 90 deneyin hem Türkçe hem İngilizce sürümü vardır. Türkçe belgeler deney klasörlerinde ve `Core 50 Documents/Türkçe` klasöründedir.*

## Contents

1. [At a glance](#at-a-glance)
2. [Quick start](#quick-start)
3. [List of experiments](#list-of-experiments)
4. [How the folders are organised](#how-the-folders-are-organised)
5. [Code-free and script versions](#code-free-and-script-versions)
6. [Running an experiment in a browser](#running-an-experiment-in-a-browser)
7. [Data files](#data-files)
8. [Languages](#languages)
9. [Changing an experiment](#changing-an-experiment)
10. [What was tested, and what was not](#what-was-tested-and-what-was-not)
11. [Before you collect data](#before-you-collect-data)
12. [How to cite](#how-to-cite)
13. [Credits](#credits)
14. [Licence](#licence)

## At a glance

| | |
|---|---|
| Experiments | 100 |
| OpenSesame files (`.osexp`) | 379 |
| Experiments with a version without Python scripts | 99 |
| Experiments in English and Turkish | 90 (7 only in English, 3 only in Turkish) |
| Experiments with a browser version (`.jzip`) | 61 |
| Documentation | English and Turkish, for every experiment |
| Software | OpenSesame 4 |
| Licence | CC BY 4.0 |

## Quick start

1. Install [OpenSesame 4](https://osdoc.cogsci.nl/).
2. Download the library with **Code > Download ZIP** on this page. The download is about 1.1 GB because it contains screenshots and browser versions. If you need only one experiment, open its `.osexp` file here and choose **Download raw file**.
3. Open an `.osexp` file in OpenSesame. If you are not sure which one, start with `Code-free (Builder)`.
4. Read the item `READ_ME` in the experiment. It explains the design and what you can change.
5. Run the experiment in a window first, then in full screen.

## List of experiments

The name of each experiment is a link to its folder. *Main source* is the article the experiment mainly follows; `References.txt` in the folder gives all sources. *Trials* and *Minutes* are for one participant with the default settings, and the minutes are estimates. *Browser* shows the languages of the browser version.

### Attention

| Experiment | Main source | Trials | Minutes | Language | Code-free | Browser |
|---|---|---|---|---|---|---|
| [Additional Singleton Task (AST)](<Other Experiments/Additional Singleton Task (AST)>) | [Theeuwes (2004)](<https://doi.org/10.3758/BF03206462>) | 256 | 12 | EN, TR | no | no |
| [Arrow Cueing Task (ARC)](<Core 50 Experiment/Arrow Cueing Task (ARC)>) | [Chacón-Candia et al. (2023)](<https://doi.org/10.1371/journal.pone.0280955>) | 296 | 12 | EN, TR | yes | EN, TR |
| [Attention Network Test (ANT)](<Core 50 Experiment/Attention Network Test (ANT)>) | [Kaufman et al. (2016)](<https://doi.org/10.3389/fnagi.2016.00099>) | 312 | 25 | EN, TR | yes | EN, TR |
| [Attentional Blink Task (AB)](<Core 50 Experiment/Attentional Blink Task (AB)>) | [Slagter et al. (2007)](<https://doi.org/10.1371/journal.pbio.0050138>) | 187 | 22 | EN, TR | yes | EN, TR |
| [Dot-Probe Task (DPT)](<Core 50 Experiment/Dot-Probe Task (DPT)>) | [Talbot et al. (2018)](<https://doi.org/10.3389/fpsyg.2018.02361>) | 136 | 6 | EN | yes | EN |
| [Emotional Attentional Blink (EAB)](<Other Experiments/Emotional Attentional Blink (EAB)>) | [Keil et al. (2006)](<https://doi.org/10.1186/1741-7007-4-23>) | 139 | 25 | TR | yes | no |
| [Exogenous Cueing Task (EXO)](<Core 50 Experiment/Exogenous Cueing Task (EXO)>) | Lupiáñez et al. (2013) | 400 | 22 | EN, TR | yes | EN, TR |
| [Gaze Cueing Task (GZC)](<Core 50 Experiment/Gaze Cueing Task (GZC)>) | [Chacón-Candia et al. (2023)](<https://doi.org/10.1371/journal.pone.0280955>) | 296 | 12 | EN, TR | yes | EN, TR |
| [Inattentional Blindness, dynamic (IAB)](<Other Experiments/Inattentional Blindness, dynamic (IAB)>) | [Kreitz et al. (2015)](<https://doi.org/10.1371/journal.pone.0134675>) | 28 | 10 | EN, TR | yes | no |
| [Inhibition of Return Task (IOR)](<Core 50 Experiment/Inhibition of Return Task (IOR)>) | Posner & Cohen (1984) | 530 | 24 | EN, TR | yes | EN, TR |
| [Posner Cueing Task (PCT)](<Core 50 Experiment/Posner Cueing Task (PCT)>) | [Posner (1980)](<https://doi.org/10.1080/00335558008248231>) | 130 | 6 | EN, TR | yes | EN, TR |
| [Posner Letter Matching (PLM)](<Other Experiments/Posner Letter Matching (PLM)>) | [Löffler et al. (2024)](<https://doi.org/10.1007/s00426-023-01924-7>) | 140 | 8 | EN, TR | yes | no |
| [Psychomotor Vigilance Task (PVT)](<Other Experiments/Psychomotor Vigilance Task (PVT)>) | [Basner & Dinges (2011)](<https://doi.org/10.1093/sleep/34.5.581>) | 100 | 13 | EN, TR | yes | no |
| [Rapid Visual Information Processing (RVP)](<Other Experiments/Rapid Visual Information Processing (RVP)>) | [Neale et al. (2015)](<https://doi.org/10.1371/journal.pone.0138994>) | 700 | 10 | EN, TR | yes | no |
| [Sustained Attention to Response Task (SART)](<Core 50 Experiment/Sustained Attention to Response Task (SART)>) | [Robertson et al. (1997)](<https://doi.org/10.1016/S0028-3932(97)00015-8>) | 243 | 6 | EN, TR | yes | EN, TR |
| [Visual Search Task (VST)](<Core 50 Experiment/Visual Search Task (VST)>) | [Treisman & Gelade (1980)](<https://doi.org/10.1016/0010-0285(80)90005-5>) | 104 | 4 | EN, TR | yes | EN, TR |
| [Visual Search Task, Feature vs Conjunction (VSS)](<Core 50 Experiment/Visual Search Task, Feature vs Conjunction (VSS)>) | [Wolfe et al. (2010)](<https://doi.org/10.1016/j.visres.2009.11.002>) | 320 | 15 | EN, TR | yes | EN, TR |
| [Visual Search with Emotional Faces Task (ABV)](<Other Experiments/Visual Search with Emotional Faces Task (ABV)>) | [Fox et al. (2000)](<https://doi.org/10.1080/026999300378996>) | 227 | 15 | EN, TR | yes | EN, TR |

### Executive functions

| Experiment | Main source | Trials | Minutes | Language | Code-free | Browser |
|---|---|---|---|---|---|---|
| [Alternating-Runs Task-Switching Task (ART)](<Core 50 Experiment/Alternating-Runs Task-Switching Task (ART)>) | [Olfers & Band (2018)](<https://doi.org/10.1007/s00426-017-0933-z>) | 408 | 13 | EN, TR | yes | EN, TR |
| [Antisaccade Task (ANS-K)](<Core 50 Experiment/Antisaccade Task (ANS-K)>) | [Draheim et al. (2024)](<https://doi.org/10.3758/s13428-023-02140-2>) | 88 | 8 | EN, TR | yes | EN, TR |
| [AX-Continuous Performance Task (AX-CPT)](<Other Experiments/AX-Continuous Performance Task (AX-CPT)>) | [Gonthier et al. (2016)](<https://doi.org/10.3389/fpsyg.2016.01822>) | 210 | 25 | EN, TR | yes | EN, TR |
| [Backward Inhibition (ABA) Task (BIN)](<Other Experiments/Backward Inhibition (ABA) Task (BIN)>) | [Jost et al. (2017)](<https://doi.org/10.3389/fpsyg.2017.00755>) | 816 | 25 | EN, TR | yes | EN, TR |
| [Card Sorting Task (CST)](<Other Experiments/Card Sorting Task (CST)>) | [Grant & Berg (1948)](<https://doi.org/10.1037/h0059831>) | 128 | 10 | EN, TR | yes | no |
| [Cued Task-Switching Task (CTS)](<Core 50 Experiment/Cued Task-Switching Task (CTS)>) | [Schneider & Logan (2011)](<https://doi.org/10.1037/a0021967>) | 560 | 20 | EN, TR | yes | EN, TR |
| [Eriksen Flanker Task (FLA)](<Core 50 Experiment/Eriksen Flanker Task (FLA)>) | [Lutz et al. (2026)](<https://doi.org/10.1002/hbm.70538>) | 600 | 19 | EN, TR | yes | EN, TR |
| [Flanker Task (FLT)](<Core 50 Experiment/Flanker Task (FLT)>) | [Eriksen & Eriksen (1974)](<https://doi.org/10.3758/BF03203267>) | 88 | 4 | EN, TR | yes | EN, TR |
| [Go-NoGo Task (GNG)](<Core 50 Experiment/Go-NoGo Task (GNG)>) | [Hasegawa et al. (2021)](<https://doi.org/10.1111/sjop.12679>) | 490 | 10 | EN, TR | yes | EN, TR |
| [Negative Priming Task (NPT)](<Core 50 Experiment/Negative Priming Task (NPT)>) | [Mills et al. (2019)](<https://doi.org/10.3389/fpsyg.2019.01764>) | 440 | 16 | EN, TR | yes | EN, TR |
| [Number-Letter Task (NLT)](<Core 50 Experiment/Number-Letter Task (NLT)>) | [Friedman et al. (2008)](<https://doi.org/10.1037/0096-3445.137.2.201>) | 264 | 10 | EN, TR | yes | EN, TR |
| [Numerical Stroop Task (NST)](<Core 50 Experiment/Numerical Stroop Task (NST)>) | [Suárez-Pellicioni et al. (2014)](<https://doi.org/10.1371/journal.pone.0099579>) | 184 | 11 | EN, TR | yes | EN, TR |
| [Prime-Probe Task (PPT)](<Core 50 Experiment/Prime-Probe Task (PPT)>) | [Schmidt & Weissman (2014)](<https://doi.org/10.1371/journal.pone.0102337>) | 600 | 21 | EN, TR | yes | EN, TR |
| [Psychological Refractory Period Task (PRP)](<Core 50 Experiment/Psychological Refractory Period Task (PRP)>) | [Pashler (1994)](<https://doi.org/10.1037/0033-2909.116.2.220>) | 124 | 6 | EN, TR | yes | EN, TR |
| [Simon Task](<Core 50 Experiment/Simon Task>) | [Hübner & Töbel (2019)](<https://doi.org/10.1371/journal.pone.0214203>) | 288 | 13 | EN, TR | yes | EN, TR |
| [Spatial Stroop Task (SPS)](<Core 50 Experiment/Spatial Stroop Task (SPS)>) | [Viviani et al. (2024)](<https://doi.org/10.3758/s13428-023-02091-8>) | 168 | 7 | EN, TR | yes | EN, TR |
| [Stop-Signal Task (SST)](<Core 50 Experiment/Stop-Signal Task (SST)>) | [Verbruggen et al. (2019)](<https://doi.org/10.7554/eLife.46323>) | 288 | 10 | EN, TR | yes | EN, TR |
| [Stroop Task (STR)](<Core 50 Experiment/Stroop Task (STR)>) | [Stroop (1935)](<https://doi.org/10.1037/h0054651>) | 240 | 9 | EN, TR | yes | EN, TR |
| [Tower of London (TOL)](<Other Experiments/Tower of London (TOL)>) | [Shallice (1982)](<https://doi.org/10.1098/rstb.1982.0082>) | 30 | 15 | EN, TR | yes | no |

### Memory

| Experiment | Main source | Trials | Minutes | Language | Code-free | Browser |
|---|---|---|---|---|---|---|
| [Automated Operation Span Task (OSPAN)](<Other Experiments/Automated Operation Span Task (OSPAN)>) | [Đokić et al. (2018)](<https://doi.org/10.1371/journal.pone.0205169>) | 36 | 23 | EN, TR | yes | EN, TR |
| [Change Detection Task (CDT)](<Core 50 Experiment/Change Detection Task (CDT)>) | [Luck & Vogel (1997)](<https://doi.org/10.1038/36846>) | 106 | 7 | EN, TR | yes | EN, TR |
| [Colour Wheel Memory Task (VWM, delayed estimation)](<Other Experiments/Colour Wheel Memory Task (VWM, delayed estimation)>) | [Zhang & Luck (2008)](<https://doi.org/10.1038/nature06860>) | 310 | 25 | EN, TR | yes | no |
| [Contextual Cueing (CCU)](<Other Experiments/Contextual Cueing (CCU)>) | [Su et al. (2024)](<https://doi.org/10.3389/fpsyg.2024.1495780>) | 688 | 25 | EN, TR | yes | no |
| [Deese-Roediger-McDermott Task (DRM)](<Core 50 Experiment/Deese-Roediger-McDermott Task (DRM)>) | [Deese (1959)](<https://doi.org/10.1037/h0046671>) | 149 | 7 | EN | yes | EN |
| [Digit Span Forward-Backward (DSP)](<Other Experiments/Digit Span Forward-Backward (DSP)>) | [Woods et al. (2011)](<https://doi.org/10.1080/13803395.2010.493149>) | 32 | 10 | EN, TR | yes | no |
| [N-Back Task (NBACK)](<Core 50 Experiment/N-Back Task (NBACK)>) | [Kirchner (1958)](<https://doi.org/10.1037/h0043688>) | 40 | 3 | EN, TR | yes | EN, TR |
| [Recognition Memory Task (RCR)](<Core 50 Experiment/Recognition Memory Task (RCR)>) | [Spanton & Berry (2020)](<https://doi.org/10.1177/1747021820906117>) | 360 | 25 | EN | yes | EN |
| [Spatial N-Back Task (SNB)](<Core 50 Experiment/Spatial N-Back Task (SNB)>) | [Jaeggi et al. (2008)](<https://doi.org/10.1073/pnas.0801268105>) | 241 | 15 | EN, TR | yes | EN, TR |
| [Sternberg Memory Scanning Task (STB)](<Core 50 Experiment/Sternberg Memory Scanning Task (STB)>) | [Sternberg (1966)](<https://doi.org/10.1126/science.153.3736.652>) | 156 | 25 | EN, TR | yes | EN, TR |

### Learning

| Experiment | Main source | Trials | Minutes | Language | Code-free | Browser |
|---|---|---|---|---|---|---|
| [Auditory Statistical Learning Task (ASL)](<Other Experiments/Auditory Statistical Learning Task (ASL)>) | [Mandikal Vasuki et al. (2017)](<https://doi.org/10.3389/fnhum.2017.00114>) | 76 | 25 | EN, TR | yes | no |
| [Category Learning RB vs II (CAT)](<Other Experiments/Category Learning RB vs II (CAT)>) | [Edmunds et al. (2025)](<https://doi.org/10.1371/journal.pone.0313726>) | 304 | 18 | EN, TR | yes | no |
| [Probabilistic Reversal Learning Task (PRL)](<Core 50 Experiment/Probabilistic Reversal Learning Task (PRL)>) | [Waltmann et al. (2022)](<https://doi.org/10.3758/s13428-021-01739-7>) | 170 | 14 | EN, TR | yes | EN, TR |

### Perception

| Experiment | Main source | Trials | Minutes | Language | Code-free | Browser |
|---|---|---|---|---|---|---|
| [Approximate Number System Dot Comparison Task (ANS)](<Other Experiments/Approximate Number System Dot Comparison Task (ANS)>) | [Halberda et al. (2008)](<https://doi.org/10.1038/nature07246>) | 228 | 15 | EN, TR | yes | EN, TR |
| [Backward Masking Detection Task (BMD)](<Other Experiments/Backward Masking Detection Task (BMD)>) | [Del Cul et al. (2007)](<https://doi.org/10.1371/journal.pbio.0050260>) | 232 | 25 | EN, TR | yes | EN, TR |
| [Change Blindness, flicker (CBF)](<Other Experiments/Change Blindness, flicker (CBF)>) | [Wright et al. (2024)](<https://doi.org/10.3389/fcogn.2024.1436351>) | 149 | 17 | EN, TR | yes | no |
| [Constant Stimuli Line Length JND (MCS)](<Other Experiments/Constant Stimuli Line Length JND (MCS)>) | [Pardo-Vazquez et al. (2014)](<https://doi.org/10.3389/fnbeh.2014.00105>) | 250 | 18 | EN, TR | yes | no |
| [Contrast Detection, staircase (CDS)](<Other Experiments/Contrast Detection, staircase (CDS)>) | [Battaglini et al. (2025)](<https://doi.org/10.1038/s41598-025-94361-y>) | 250 | 15 | EN, TR | yes | no |
| [Ebbinghaus Illusion (EBI)](<Other Experiments/Ebbinghaus Illusion (EBI)>) | [Urale & Schwarzkopf (2023)](<https://doi.org/10.1177/03010066231175014>) | 408 | 15 | EN, TR | yes | no |
| [Ensemble Perception, mean size (ENS)](<Other Experiments/Ensemble Perception, mean size (ENS)>) | [Pascucci et al. (2021)](<https://doi.org/10.1038/s41598-021-87620-1>) | 272 | 17 | EN, TR | yes | no |
| [Kanizsa Illusory Contour Discrimination (KAN)](<Other Experiments/Kanizsa Illusory Contour Discrimination (KAN)>) | [Keane et al. (2021)](<https://doi.org/10.1016/j.neuroimage.2021.118069>) | 176 | 12 | EN, TR | yes | EN, TR |
| [Navon Global-Local Task (NVN)](<Core 50 Experiment/Navon Global-Local Task (NVN)>) | [Navon (1977)](<https://doi.org/10.1016/0010-0285(77)90012-3>) | 384 | 17 | EN, TR | yes | EN, TR |
| [Orientation Discrimination, QUEST (ODQ)](<Other Experiments/Orientation Discrimination, QUEST (ODQ)>) | [Pilz et al. (2020)](<https://doi.org/10.1167/jov.20.13.13>) | 240 | 15 | EN, TR | yes | no |

### Time perception

| Experiment | Main source | Trials | Minutes | Language | Code-free | Browser |
|---|---|---|---|---|---|---|
| [Interval Discrimination (IDS)](<Other Experiments/Interval Discrimination (IDS)>) | [Rammsayer et al. (2015)](<https://doi.org/10.3389/fpsyg.2015.01626>) | 204 | 20 | EN, TR | yes | no |
| [Time Perception Battery (TPB)](<Other Experiments/Time Perception Battery (TPB)>) | [Grondin (2010)](<https://doi.org/10.3758/APP.72.3.561>) | 704 | 65 | EN, TR | yes | no |

### Decision making and motivation

| Experiment | Main source | Trials | Minutes | Language | Code-free | Browser |
|---|---|---|---|---|---|---|
| [Balloon Analogue Risk Task (BART)](<Other Experiments/Balloon Analogue Risk Task (BART)>) | [Lejuez et al. (2002)](<https://doi.org/10.1037/1076-898X.8.2.75>) | 30 | 10 | EN, TR | yes | no |
| [Beads Task (BDS)](<Other Experiments/Beads Task (BDS)>) | [Díaz-Cutraro et al. (2022)](<https://doi.org/10.1038/s41537-022-00221-3>) | 2 | 5 | EN, TR | yes | no |
| [Cambridge Gambling Task (CGT)](<Other Experiments/Cambridge Gambling Task (CGT)>) | [Romeu et al. (2020)](<https://doi.org/10.1016/j.drugalcdep.2019.107711>) | 68 | 18 | EN, TR | yes | no |
| [Certainty Equivalents (CEQ)](<Other Experiments/Certainty Equivalents (CEQ)>) | [Goyal & Miyapuram (2019)](<https://doi.org/10.3389/fpsyg.2019.00962>) | 176 | 14 | EN, TR | yes | no |
| [Effort Discounting, COGED (CGD)](<Other Experiments/Effort Discounting, COGED (CGD)>) | [Westbrook et al. (2013)](<https://doi.org/10.1371/journal.pone.0068210>) | 178 | 15 | EN, TR | yes | no |
| [Effort Expenditure for Rewards Task (EEfRT)](<Other Experiments/Effort Expenditure for Rewards Task (EEfRT)>) | [Treadway et al. (2009)](<https://doi.org/10.1371/journal.pone.0006598>) | 100 | 25 | EN, TR | yes | no |
| [Framing Effect Task (FRM)](<Core 50 Experiment/Framing Effect Task (FRM)>) | [De Martino et al. (2006)](<https://doi.org/10.1126/science.1128356>) | 86 | 10 | EN, TR | yes | EN, TR |
| [Game of Dice Task (GDT)](<Other Experiments/Game of Dice Task (GDT)>) | [Mueller & Brand (2018)](<https://doi.org/10.3389/fpsyg.2018.01202>) | 18 | 5 | EN, TR | yes | no |
| [Horizon Task (HZT)](<Other Experiments/Horizon Task (HZT)>) | [Wilson et al. (2014)](<https://doi.org/10.1037/a0038199>) | 84 | 20 | EN, TR | yes | no |
| [Iowa Gambling Task (IGT)](<Core 50 Experiment/Iowa Gambling Task (IGT)>) | [Bechara et al. (1994)](<https://doi.org/10.1016/0010-0277(94)90018-3>) | 100 | 9 | EN, TR | yes | EN, TR |
| [Modified Balloon Analogue Risk Task, Gain and Loss (G-BART - L-BART)](<Other Experiments/Modified Balloon Analogue Risk Task, Gain and Loss (G-BART - L-BART)>) | [Henn et al. (2023)](<https://doi.org/10.1016/j.biopsycho.2023.108498>) | 120 | 25 | EN, TR | yes | no |
| [Risk and Ambiguity Task (AMB)](<Other Experiments/Risk and Ambiguity Task (AMB)>) | [LoFaro et al. (2025)](<https://doi.org/10.1523/JNEUROSCI.0679-25.2025>) | 136 | 14 | EN, TR | yes | EN, TR |
| [Temporal Discounting Task (TDT)](<Core 50 Experiment/Temporal Discounting Task (TDT)>) | [Green & Myerson (2004)](<https://doi.org/10.1037/0033-2909.130.5.769>) | 20 | 4 | EN, TR | yes | EN, TR |
| [Trust Game (TRG)](<Core 50 Experiment/Trust Game (TRG)>) | [Mikus et al. (2023)](<https://doi.org/10.1038/s41467-023-39823-5>) | 52 | 9 | EN, TR | yes | EN, TR |
| [Ultimatum Game (UGT)](<Core 50 Experiment/Ultimatum Game (UGT)>) | [Güth et al. (1982)](<https://doi.org/10.1016/0167-2681(82)90011-7>) | 16 | 5 | EN, TR | yes | EN, TR |

### Social cognition and affect

| Experiment | Main source | Trials | Minutes | Language | Code-free | Browser |
|---|---|---|---|---|---|---|
| [Affect Misattribution Procedure (AMP)](<Other Experiments/Affect Misattribution Procedure (AMP)>) | [Hughes et al. (2023)](<https://doi.org/10.3758/s13428-022-01879-4>) | 82 | 5 | TR | yes | no |
| [Affective Priming Task (APT)](<Core 50 Experiment/Affective Priming Task (APT)>) | [Fazio et al. (1986)](<https://doi.org/10.1037/0022-3514.50.2.229>) | 86 | 4 | EN | yes | EN |
| [Approach-Avoidance Task (AAT)](<Other Experiments/Approach-Avoidance Task (AAT)>) | [Klackl et al. (2023)](<https://doi.org/10.1002/brb3.3008>) | 140 | 12 | TR | yes | TR |
| [Implicit Association Test (IAT)](<Core 50 Experiment/Implicit Association Test (IAT)>) | [Greenwald et al. (2022)](<https://doi.org/10.3758/s13428-021-01624-3>) | 190 | 7 | EN, TR | yes | EN, TR |
| [Judge-Advisor System Task (JAS)](<Other Experiments/Judge-Advisor System Task (JAS)>) | [Molleman et al. (2020)](<https://doi.org/10.1098/rspb.2020.2413>) | 32 | 12 | EN, TR | yes | no |
| [Shape-Label Matching Task (SPM)](<Core 50 Experiment/Shape-Label Matching Task (SPM)>) | [Sui et al. (2012)](<https://doi.org/10.1037/a0029792>) | 552 | 17 | EN, TR | yes | EN, TR |

### Language

| Experiment | Main source | Trials | Minutes | Language | Code-free | Browser |
|---|---|---|---|---|---|---|
| [Lexical Decision Task (LDT)](<Core 50 Experiment/Lexical Decision Task (LDT)>) | [Keuleers et al. (2012)](<https://doi.org/10.3758/s13428-011-0118-4>) | 256 | 9 | EN | yes | EN |
| [Semantic Categorization Task (SCT)](<Core 50 Experiment/Semantic Categorization Task (SCT)>) | [Lamarra et al. (2026)](<https://doi.org/10.1007/s10339-025-01286-5>) | 128 | 6 | EN | yes | EN |
| [Semantic Priming Task (SPR)](<Core 50 Experiment/Semantic Priming Task (SPR)>) | [Meyer & Schvaneveldt (1971)](<https://doi.org/10.1037/h0031564>) | 128 | 5 | EN | yes | EN |

### Numerical cognition

| Experiment | Main source | Trials | Minutes | Language | Code-free | Browser |
|---|---|---|---|---|---|---|
| [Approximate Arithmetic Task (APA)](<Other Experiments/Approximate Arithmetic Task (APA)>) | [Szkudlarek et al. (2021)](<https://doi.org/10.1016/j.cognition.2020.104521>) | 168 | 25 | EN, TR | yes | EN, TR |
| [Arithmetic Verification Task (AVF)](<Other Experiments/Arithmetic Verification Task (AVF)>) | [Faulkenberry (2017)](<https://doi.org/10.3389/fpsyg.2017.01225>) | 300 | 19 | EN, TR | yes | no |
| [SNARC Task (SNARC)](<Core 50 Experiment/SNARC Task (SNARC)>) | [Georges et al. (2018)](<https://doi.org/10.3389/fpsyg.2018.00775>) | 312 | 14 | EN, TR | yes | EN, TR |
| [Symbolic Number Comparison Task (SNC)](<Core 50 Experiment/Symbolic Number Comparison Task (SNC)>) | [Krajcsi et al. (2018)](<https://doi.org/10.3389/fpsyg.2018.00124>) | 732 | 15 | EN, TR | yes | EN, TR |

### Motor control

| Experiment | Main source | Trials | Minutes | Language | Code-free | Browser |
|---|---|---|---|---|---|---|
| [Alternating Serial Reaction Time (ASRT)](<Other Experiments/Alternating Serial Reaction Time (ASRT)>) | [Nemeth et al. (2010)](<https://doi.org/10.1007/s00221-009-2024-x>) | 1700 | 25 | EN, TR | yes | EN, TR |
| [Choice Reaction Time Task (CRT)](<Core 50 Experiment/Choice Reaction Time Task (CRT)>) | [Sleimen-Malkoun et al. (2013)](<https://doi.org/10.3389/fnagi.2013.00062>) | 80 | 8 | EN, TR | yes | EN, TR |
| [Digit Symbol Substitution, computerized (DSST)](<Other Experiments/Digit Symbol Substitution, computerized (DSST)>) | [Singh et al. (2021)](<https://doi.org/10.1080/13803395.2021.2002269>) | 59 | 4 | EN, TR | yes | no |
| [Finger Tapping Test (FTT)](<Other Experiments/Finger Tapping Test (FTT)>) | [Hung et al. (2016)](<https://doi.org/10.1016/j.kjms.2016.10.001>) | 12 | 5 | EN, TR | yes | no |
| [Fitts' Tapping, mouse (FIT)](<Other Experiments/Fitts' Tapping, mouse (FIT)>) | [Bachmann et al. (2014)](<https://doi.org/10.3390/s150100214>) | 720 | 9 | EN, TR | yes | no |
| [Serial Reaction Time Task (SRTT)](<Core 50 Experiment/Serial Reaction Time Task (SRTT)>) | [Treves et al. (2024)](<https://doi.org/10.1007/s10803-023-05894-y>) | 864 | 13 | EN, TR | yes | EN, TR |
| [Simple Reaction Time Task (SRT)](<Core 50 Experiment/Simple Reaction Time Task (SRT)>) | [Woods et al. (2015)](<https://doi.org/10.3389/fnhum.2015.00131>) | 140 | 4 | EN, TR | yes | EN, TR |

### Creativity, metacognition and processing speed

| Experiment | Main source | Trials | Minutes | Language | Code-free | Browser |
|---|---|---|---|---|---|---|
| [Alternative Uses Task (AUT)](<Other Experiments/Alternative Uses Task (AUT)>) | [Koivisto & Grassini (2023)](<https://doi.org/10.1038/s41598-023-40858-3>) | 5 | 11 | EN, TR | yes | no |
| [Deary-Liewald Simple and Choice Reaction Time (DLRT)](<Other Experiments/Deary-Liewald Simple and Choice Reaction Time (DLRT)>) | [Deary et al. (2011)](<https://doi.org/10.3758/s13428-010-0024-1>) | 76 | 5 | EN, TR | yes | no |
| [Error Awareness Task (EAT)](<Other Experiments/Error Awareness Task (EAT)>) | [Orr & Hester (2012)](<https://doi.org/10.3389/fnhum.2012.00177>) | 960 | 25 | EN, TR | yes | no |

## How the folders are organised

| Folder or file | Content |
|---|---|
| `Core 50 Experiment/` | 50 widely used paradigms, one folder per experiment |
| `Other Experiments/` | 50 more experiments, one folder per experiment |
| `Core 50 Documents/` | Documentation of the Core 50, in `English` and `Türkçe` |
| `Checklists/Checklist.xlsx` | What was checked, how each experiment differs from its source article, and the latest changes |
| `THIRD_PARTY.md` | Material from other authors and its licences |

An experiment folder can contain:

| Folder or file | Content |
|---|---|
| `Code-free (Builder)/` | Version built only with the standard items of OpenSesame |
| `With inline scripts/` | Version with Python scripts |
| `Screenshots Desktop Version/` | Screenshots of the experiment, in `EN` and `TR` |
| `References.txt` | Source articles |
| `Documentation/` | Documentation in English and Turkish (for the Core 50, see `Core 50 Documents/`) |
| `MindProbe Version & Screenshots & Data/` | Browser version, its screenshots and test data |
| `Currency Version/` | Version with money in place of points (some decision tasks) |
| `Picture Version (Template)/` | Version in which you add your own pictures (Approach-Avoidance Task) |

`EN` and `TR` at the end of a file name stand for English and Turkish.

## Code-free and script versions

Most experiments come in two versions of the same task:

- **Code-free (Builder)** uses only items such as loops, sequences, sketchpads and keyboard responses. It is the best choice for teaching, for learning OpenSesame, and for changes without programming.
- **With inline scripts** uses Python for parts such as randomisation or drawing. It is the best choice if you know Python and want more control.

The Additional Singleton Task is available only with scripts.

## Running an experiment in a browser

61 experiments have a browser version made with OSWeb. You can run it on any [JATOS](https://www.jatos.org/) server, for example [MindProbe](https://mindprobe.eu/), a free one:

1. Sign in to your JATOS server.
2. Choose **Import Study** and select the `.jzip` file.
3. Run the study once yourself and look at the results before you share a link.

**The data in the `MindProbe Version & Screenshots & Data` folders are test data, not data of participants.**

## Data files

OpenSesame saves one row per trial in a `.csv` file. Names of variables are English in every experiment, also in the Turkish versions. The experiments share these names where they apply to the task:

| Variable | Meaning |
|---|---|
| `subject_nr` | Participant number |
| `phase` | Practice or main part |
| `block`, `trial`, `trial_in_block` | Position in the experiment |
| `condition` | Experimental condition |
| `response`, `correct_response` | Given and correct response |
| `correct` | 1 = correct, 0 = incorrect |
| `response_time` | Response time in milliseconds |
| `timed_out` | Whether the time to respond ran out |

Many experiments have more variables of their own. The documentation describes them.

## Languages

- 90 experiments are available in English and Turkish.
- 7 are only in English (APT, DRM, DPT, LDT, RCR, SCT, SPR) and 3 only in Turkish (AMP, AAT, EAB), because their words come from norms in that language.
- Names of items and variables are English in both languages, so a script for the data works for both.
- **The Turkish versions are translations. They have not been validated yet and will be tried out in a pilot study.**

## Changing an experiment

- The item `READ_ME` in each experiment lists what you can change, such as the number of trials or durations.
- Texts are in the sketchpad and form items; stimuli and conditions are usually in the loop tables.
- Save your version under a new name and run it from start to end before you use it.
- If you change the design, say so in your article. `Checklists/Checklist.xlsx` shows where our version already differs from the source article.

## What was tested, and what was not

**Tested**

- All 379 `.osexp` files were opened, and all 100 experiments were run from start to end with simulated participants on macOS.
- The author also tried the experiments on Windows.

**Not tested yet**

- No data of real participants have been collected with this library, so the expected effects have not been confirmed with it.
- The timing of stimuli was not measured with a photodiode or similar equipment.
- Browser versions of AAT, APA, OSPAN, BIN, BMD and KAN were not run from start to end.
- The comparison of the Deary-Liewald task (DLRT) with its source article is not finished.

## Before you collect data

1. Check timing on the computer and screen that you will use. This matters most for tasks with very short stimuli, such as the Backward Masking Detection task, which needs a 60 Hz screen.
2. Run the whole experiment yourself and look at the data file.
3. Compare the design with the source article and decide if the differences matter for your question.
4. Obtain ethical approval as your institution requires.

## How to cite

Please cite this library and the articles in the `References.txt` of the experiment that you use:

> Selçuk, F. (2026). *Aeterna OpenSesame Project: 100 experiments for OpenSesame* [Collection of experiments]. GitHub. https://github.com/Fatihselcuk/Aeterna-Opensesame-Project

If you use one experiment, you can cite it by name, for example:

> Selçuk, F. (2026). Stroop Task (STR) [OpenSesame experiment]. In *Aeterna OpenSesame Project: 100 experiments for OpenSesame*. GitHub. https://github.com/Fatihselcuk/Aeterna-Opensesame-Project

Please also cite OpenSesame:

> Mathôt, S., Schreij, D., & Theeuwes, J. (2012). OpenSesame: An open-source, graphical experiment builder for the social sciences. *Behavior Research Methods, 44*(2), 314–324. https://doi.org/10.3758/s13428-011-0168-7

Found a mistake? Please open an [issue](https://github.com/Fatihselcuk/Aeterna-Opensesame-Project/issues) with the name of the experiment and file.

## Credits

Project, choice of experiments, design decisions and checks: Fatih Selçuk.
The experiment files, translations and documentation were made with the help of Claude (Anthropic), an AI assistant.

## Licence

Copyright (c) 2026 Fatih Selçuk. Licensed under [CC BY 4.0](LICENSE): you may share and adapt the experiments if you give credit. Some words and programs come from other sources and keep their own licence, see [THIRD_PARTY.md](THIRD_PARTY.md). Please also cite the articles in `References.txt`.
