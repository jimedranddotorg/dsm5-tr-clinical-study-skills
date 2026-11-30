# DSM-5 & DSM-5-TR Global Clinical, Study & Survivor Skills (200 Skills)

A comprehensive, globally applicable collection of **200 *agent skills*** reverse-engineered and synthesized from the architecture of **DSM-5 (2013)** and **DSM-5-TR (2022)**—built for **medical/psychology students**, **licensed clinicians**, and **survivors/the general public** who rely on LLMs.

> [!CAUTION]
> ## Medical, Safety & Global Crisis Notice
>
> 1. **Not a Diagnostic Tool:** These skills support education, clinical workflow organization, and plain-language psychoeducation. They **do not** diagnose, prescribe, or replace evaluation by a licensed psychiatrist, clinical psychologist, or physician.
> 2. **Global Crisis & Emergency Support:** If you or someone nearby is in acute distress, danger, or having thoughts of self-harm/suicide, contact local emergency services (`911` US/CA, `112` EU/Intl, `999` UK, `112`/`119` ID) or a confidential crisis line (`988` US/CA, `116 123` UK, `119` ext. `8` ID), or find free local support worldwide at **[findahelpline.com](https://findahelpline.com/)**.
> 3. **Patient Privacy (PII/PHI):** Clinicians and students **must de-identify** all patient data (remove names, dates of birth, IDs, addresses) before processing case summaries with any LLM.

> [!IMPORTANT]
> ## Copyright & Ethical AI Compliance
>
> - **APA Copyright Respect:** *DSM-5* and *DSM-5-TR* are copyrighted publications and registered trademarks of the **American Psychiatric Association (APA)**.
> - **Original Non-Verbatim Synthesis:** This repository contains **zero** copyrighted PDFs (`*.pdf` is excluded via `.gitignore`) and **zero** verbatim diagnostic criteria tables. All 200 skills are original conceptual syntheses, differential frameworks, and survivor-friendly guides. Always consult the official APA *DSM-5-TR* manual for authoritative criteria and exact ICD-10-CM codes.

---

## Installation

```bash
npx skills add jimedranddotorg/dsm5-tr-clinical-study-skills
```

Or install locally into Antigravity / compatible agents:

```bash
cp -r skills/* ~/.agents/skills/
```

---

## Complete Index (200 Skills Across 18 Domains)

### Core Assistants & Cross-Cutting Frameworks (10 Skills)
_Foundational study, clinical workflow, survivor companion, Section I-III architecture, cultural formulation, and safety/forensic skills._

| Skill | Focus |
|---|---|
| [`dsm5tr-study-assistant`](./skills/dsm5tr-study-assistant/SKILL.md) | DSM-5 & DSM-5-TR Study Assistant |
| [`dsm5tr-clinician-assistant`](./skills/dsm5tr-clinician-assistant/SKILL.md) | DSM-5-TR Clinician Workflow Assistant |
| [`dsm5tr-survivor-companion`](./skills/dsm5tr-survivor-companion/SKILL.md) | DSM-5-TR Survivor & Public Companion |
| [`dsm5tr-section1-basics`](./skills/dsm5tr-section1-basics/SKILL.md) | DSM-5-TR Section I: Basics & Clinical Significance |
| [`dsm5tr-cultural-assessment`](./skills/dsm5tr-cultural-assessment/SKILL.md) | Culture, Psychiatric Diagnosis & CFI (Section III) |
| [`dsm5tr-cultural-concepts-distress`](./skills/dsm5tr-cultural-concepts-distress/SKILL.md) | Cultural Concepts of Distress |
| [`dsm5tr-cross-cutting-measures`](./skills/dsm5tr-cross-cutting-measures/SKILL.md) | Cross-Cutting Symptom Measures (Level 1 & 2) |
| [`dsm5tr-whodas-functioning`](./skills/dsm5tr-whodas-functioning/SKILL.md) | WHODAS 2.0 Functional Disability Assessment |
| [`dsm5tr-safety-suicide-forensic`](./skills/dsm5tr-safety-suicide-forensic/SKILL.md) | Safety, Suicide Risk, Adverse Effects & Forensic Caution |
| [`dsm5tr-dsm5-to-tr-updates`](./skills/dsm5tr-dsm5-to-tr-updates/SKILL.md) | DSM-5 (2013) to DSM-5-TR (2022) Updates Guide |

### Neurodevelopmental Disorders (16 Skills)
_Early-onset developmental conditions: IDD, communication, autism spectrum, ADHD, learning, and motor/tic disorders._

| Skill | Focus |
|---|---|
| [`dsm5tr-neurodevelopmental`](./skills/dsm5tr-neurodevelopmental/SKILL.md) | Neurodevelopmental Disorders (Chapter Overview) |
| [`dsm5tr-intellectual-developmental-disorder`](./skills/dsm5tr-intellectual-developmental-disorder/SKILL.md) | Intellectual Developmental Disorder (IDD) |
| [`dsm5tr-global-developmental-delay`](./skills/dsm5tr-global-developmental-delay/SKILL.md) | Global Developmental Delay |
| [`dsm5tr-language-disorder`](./skills/dsm5tr-language-disorder/SKILL.md) | Language Disorder |
| [`dsm5tr-speech-sound-disorder`](./skills/dsm5tr-speech-sound-disorder/SKILL.md) | Speech Sound Disorder |
| [`dsm5tr-stuttering-fluency-disorder`](./skills/dsm5tr-stuttering-fluency-disorder/SKILL.md) | Childhood-Onset Fluency Disorder (Stuttering) |
| [`dsm5tr-social-pragmatic-communication`](./skills/dsm5tr-social-pragmatic-communication/SKILL.md) | Social (Pragmatic) Communication Disorder |
| [`dsm5tr-autism-spectrum-disorder`](./skills/dsm5tr-autism-spectrum-disorder/SKILL.md) | Autism Spectrum Disorder (ASD) |
| [`dsm5tr-adhd`](./skills/dsm5tr-adhd/SKILL.md) | Attention-Deficit/Hyperactivity Disorder (ADHD) |
| [`dsm5tr-specific-learning-disorder`](./skills/dsm5tr-specific-learning-disorder/SKILL.md) | Specific Learning Disorder |
| [`dsm5tr-developmental-coordination-disorder`](./skills/dsm5tr-developmental-coordination-disorder/SKILL.md) | Developmental Coordination Disorder (DCD) |
| [`dsm5tr-stereotypic-movement-disorder`](./skills/dsm5tr-stereotypic-movement-disorder/SKILL.md) | Stereotypic Movement Disorder |
| [`dsm5tr-tourette-disorder`](./skills/dsm5tr-tourette-disorder/SKILL.md) | Tourette's Disorder |
| [`dsm5tr-persistent-tic-disorder`](./skills/dsm5tr-persistent-tic-disorder/SKILL.md) | Persistent (Chronic) Motor or Vocal Tic Disorder |
| [`dsm5tr-provisional-tic-disorder`](./skills/dsm5tr-provisional-tic-disorder/SKILL.md) | Provisional Tic Disorder |
| [`dsm5tr-neurodevelopmental-differential`](./skills/dsm5tr-neurodevelopmental-differential/SKILL.md) | Neurodevelopmental Differential Diagnosis Matrix |

### Schizophrenia Spectrum & Psychotic Disorders (11 Skills)
_Psychotic spectrum conditions, catatonia, medical/substance rule-outs, and Section III attenuated psychosis._

| Skill | Focus |
|---|---|
| [`dsm5tr-psychosis-spectrum`](./skills/dsm5tr-psychosis-spectrum/SKILL.md) | Schizophrenia Spectrum & Psychotic Disorders (Overview) |
| [`dsm5tr-schizotypal-personality`](./skills/dsm5tr-schizotypal-personality/SKILL.md) | Schizotypal (Personality) Disorder |
| [`dsm5tr-delusional-disorder`](./skills/dsm5tr-delusional-disorder/SKILL.md) | Delusional Disorder |
| [`dsm5tr-brief-psychotic-disorder`](./skills/dsm5tr-brief-psychotic-disorder/SKILL.md) | Brief Psychotic Disorder |
| [`dsm5tr-schizophreniform-disorder`](./skills/dsm5tr-schizophreniform-disorder/SKILL.md) | Schizophreniform Disorder |
| [`dsm5tr-schizophrenia`](./skills/dsm5tr-schizophrenia/SKILL.md) | Schizophrenia |
| [`dsm5tr-schizoaffective-disorder`](./skills/dsm5tr-schizoaffective-disorder/SKILL.md) | Schizoaffective Disorder |
| [`dsm5tr-catatonia-specifier-disorder`](./skills/dsm5tr-catatonia-specifier-disorder/SKILL.md) | Catatonia (Specifier, Medical & Unspecified) |
| [`dsm5tr-substance-induced-psychosis`](./skills/dsm5tr-substance-induced-psychosis/SKILL.md) | Substance/Medication-Induced Psychotic Disorder |
| [`dsm5tr-medical-induced-psychosis`](./skills/dsm5tr-medical-induced-psychosis/SKILL.md) | Psychotic Disorder Due to Another Medical Condition |
| [`dsm5tr-attenuated-psychosis-syndrome`](./skills/dsm5tr-attenuated-psychosis-syndrome/SKILL.md) | Attenuated Psychosis Syndrome (Section III) |

### Bipolar & Related Disorders (8 Skills)
_Bipolar I, Bipolar II, cyclothymia, specifiers, medical/substance rule-outs, and Section III short-duration hypomania._

| Skill | Focus |
|---|---|
| [`dsm5tr-bipolar-spectrum`](./skills/dsm5tr-bipolar-spectrum/SKILL.md) | Bipolar & Related Disorders (Overview) |
| [`dsm5tr-bipolar-i-disorder`](./skills/dsm5tr-bipolar-i-disorder/SKILL.md) | Bipolar I Disorder |
| [`dsm5tr-bipolar-ii-disorder`](./skills/dsm5tr-bipolar-ii-disorder/SKILL.md) | Bipolar II Disorder |
| [`dsm5tr-cyclothymic-disorder`](./skills/dsm5tr-cyclothymic-disorder/SKILL.md) | Cyclothymic Disorder |
| [`dsm5tr-substance-induced-bipolar`](./skills/dsm5tr-substance-induced-bipolar/SKILL.md) | Substance/Medication-Induced Bipolar Disorder |
| [`dsm5tr-medical-induced-bipolar`](./skills/dsm5tr-medical-induced-bipolar/SKILL.md) | Bipolar Disorder Due to Another Medical Condition |
| [`dsm5tr-bipolar-specifiers`](./skills/dsm5tr-bipolar-specifiers/SKILL.md) | Bipolar & Mood Episode Specifiers |
| [`dsm5tr-short-duration-hypomania`](./skills/dsm5tr-short-duration-hypomania/SKILL.md) | Depressive Episodes With Short-Duration Hypomania (Section III) |

### Depressive Disorders (10 Skills)
_MDD, persistent depressive disorder, DMDD, PMDD, Unspecified Mood Disorder (DSM-5-TR), and differential diagnosis._

| Skill | Focus |
|---|---|
| [`dsm5tr-depressive-disorders`](./skills/dsm5tr-depressive-disorders/SKILL.md) | Depressive Disorders (Overview) |
| [`dsm5tr-disruptive-mood-dysregulation`](./skills/dsm5tr-disruptive-mood-dysregulation/SKILL.md) | Disruptive Mood Dysregulation Disorder (DMDD) |
| [`dsm5tr-major-depressive-disorder`](./skills/dsm5tr-major-depressive-disorder/SKILL.md) | Major Depressive Disorder (MDD) |
| [`dsm5tr-persistent-depressive-disorder`](./skills/dsm5tr-persistent-depressive-disorder/SKILL.md) | Persistent Depressive Disorder (PDD / Dysthymia) |
| [`dsm5tr-premenstrual-dysphoric-disorder`](./skills/dsm5tr-premenstrual-dysphoric-disorder/SKILL.md) | Premenstrual Dysphoric Disorder (PMDD) |
| [`dsm5tr-substance-induced-depression`](./skills/dsm5tr-substance-induced-depression/SKILL.md) | Substance/Medication-Induced Depressive Disorder |
| [`dsm5tr-medical-induced-depression`](./skills/dsm5tr-medical-induced-depression/SKILL.md) | Depressive Disorder Due to Another Medical Condition |
| [`dsm5tr-unspecified-mood-disorder`](./skills/dsm5tr-unspecified-mood-disorder/SKILL.md) | Unspecified Mood Disorder (Restored in DSM-5-TR) |
| [`dsm5tr-depressive-specifiers`](./skills/dsm5tr-depressive-specifiers/SKILL.md) | Depressive Episode Specifiers |
| [`dsm5tr-depression-vs-grief-bipolar`](./skills/dsm5tr-depression-vs-grief-bipolar/SKILL.md) | Differential: Depression vs Grief vs Bipolar Depression |

### Anxiety Disorders (11 Skills)
_Separation anxiety, selective mutism, phobias, social anxiety, panic disorder, agoraphobia, GAD, and rule-outs._

| Skill | Focus |
|---|---|
| [`dsm5tr-anxiety-disorders`](./skills/dsm5tr-anxiety-disorders/SKILL.md) | Anxiety Disorders (Overview) |
| [`dsm5tr-separation-anxiety-disorder`](./skills/dsm5tr-separation-anxiety-disorder/SKILL.md) | Separation Anxiety Disorder |
| [`dsm5tr-selective-mutism`](./skills/dsm5tr-selective-mutism/SKILL.md) | Selective Mutism |
| [`dsm5tr-specific-phobia`](./skills/dsm5tr-specific-phobia/SKILL.md) | Specific Phobia |
| [`dsm5tr-social-anxiety-disorder`](./skills/dsm5tr-social-anxiety-disorder/SKILL.md) | Social Anxiety Disorder (Social Phobia) |
| [`dsm5tr-panic-disorder`](./skills/dsm5tr-panic-disorder/SKILL.md) | Panic Disorder |
| [`dsm5tr-panic-attack-specifier`](./skills/dsm5tr-panic-attack-specifier/SKILL.md) | Panic Attack Specifier (Cross-Cutting) |
| [`dsm5tr-agoraphobia`](./skills/dsm5tr-agoraphobia/SKILL.md) | Agoraphobia |
| [`dsm5tr-generalized-anxiety-disorder`](./skills/dsm5tr-generalized-anxiety-disorder/SKILL.md) | Generalized Anxiety Disorder (GAD) |
| [`dsm5tr-substance-induced-anxiety`](./skills/dsm5tr-substance-induced-anxiety/SKILL.md) | Substance/Medication-Induced Anxiety Disorder |
| [`dsm5tr-medical-induced-anxiety`](./skills/dsm5tr-medical-induced-anxiety/SKILL.md) | Anxiety Disorder Due to Another Medical Condition |

### Obsessive-Compulsive & Related Disorders (9 Skills)
_OCD, body dysmorphic, hoarding, trichotillomania, excoriation, and insight specifiers._

| Skill | Focus |
|---|---|
| [`dsm5tr-ocd-and-related`](./skills/dsm5tr-ocd-and-related/SKILL.md) | Obsessive-Compulsive & Related Disorders (Overview) |
| [`dsm5tr-obsessive-compulsive-disorder`](./skills/dsm5tr-obsessive-compulsive-disorder/SKILL.md) | Obsessive-Compulsive Disorder (OCD) |
| [`dsm5tr-body-dysmorphic-disorder`](./skills/dsm5tr-body-dysmorphic-disorder/SKILL.md) | Body Dysmorphic Disorder (BDD) |
| [`dsm5tr-hoarding-disorder`](./skills/dsm5tr-hoarding-disorder/SKILL.md) | Hoarding Disorder |
| [`dsm5tr-trichotillomania`](./skills/dsm5tr-trichotillomania/SKILL.md) | Trichotillomania (Hair-Pulling Disorder) |
| [`dsm5tr-excoriation-disorder`](./skills/dsm5tr-excoriation-disorder/SKILL.md) | Excoriation (Skin-Picking) Disorder |
| [`dsm5tr-substance-induced-ocd`](./skills/dsm5tr-substance-induced-ocd/SKILL.md) | Substance/Medication-Induced OCD & Related |
| [`dsm5tr-medical-induced-ocd`](./skills/dsm5tr-medical-induced-ocd/SKILL.md) | OCD & Related Disorder Due to Another Medical Condition |
| [`dsm5tr-ocd-insight-specifiers`](./skills/dsm5tr-ocd-insight-specifiers/SKILL.md) | OCD Spectrum Insight & Tic-Related Specifiers |

### Trauma- and Stressor-Related Disorders (9 Skills)
_PTSD (adult & preschool), acute stress, adjustment, Prolonged Grief Disorder (DSM-5-TR), and stabilization._

| Skill | Focus |
|---|---|
| [`dsm5tr-trauma-stressor-grief`](./skills/dsm5tr-trauma-stressor-grief/SKILL.md) | Trauma- and Stressor-Related Disorders (Overview) |
| [`dsm5tr-reactive-attachment-disorder`](./skills/dsm5tr-reactive-attachment-disorder/SKILL.md) | Reactive Attachment Disorder (RAD) |
| [`dsm5tr-disinhibited-social-engagement`](./skills/dsm5tr-disinhibited-social-engagement/SKILL.md) | Disinhibited Social Engagement Disorder (DSED) |
| [`dsm5tr-ptsd-adults-adolescents`](./skills/dsm5tr-ptsd-adults-adolescents/SKILL.md) | Posttraumatic Stress Disorder (PTSD — >6 Years) |
| [`dsm5tr-ptsd-preschool-children`](./skills/dsm5tr-ptsd-preschool-children/SKILL.md) | PTSD in Children 6 Years and Younger |
| [`dsm5tr-acute-stress-disorder`](./skills/dsm5tr-acute-stress-disorder/SKILL.md) | Acute Stress Disorder (ASD) |
| [`dsm5tr-adjustment-disorders`](./skills/dsm5tr-adjustment-disorders/SKILL.md) | Adjustment Disorders |
| [`dsm5tr-prolonged-grief-disorder`](./skills/dsm5tr-prolonged-grief-disorder/SKILL.md) | Prolonged Grief Disorder (New in DSM-5-TR) |
| [`dsm5tr-trauma-informed-stabilization`](./skills/dsm5tr-trauma-informed-stabilization/SKILL.md) | Trauma-Informed Stabilization & Grounding |

### Dissociative Disorders (5 Skills)
_DID, dissociative amnesia, depersonalization/derealization, and cultural trance differentiation._

| Skill | Focus |
|---|---|
| [`dsm5tr-dissociative-somatic`](./skills/dsm5tr-dissociative-somatic/SKILL.md) | Dissociative & Somatic Disorders (Bridge Overview) |
| [`dsm5tr-dissociative-identity-disorder`](./skills/dsm5tr-dissociative-identity-disorder/SKILL.md) | Dissociative Identity Disorder (DID) |
| [`dsm5tr-dissociative-amnesia`](./skills/dsm5tr-dissociative-amnesia/SKILL.md) | Dissociative Amnesia (Including Fugue) |
| [`dsm5tr-depersonalization-derealization`](./skills/dsm5tr-depersonalization-derealization/SKILL.md) | Depersonalization/Derealization Disorder |
| [`dsm5tr-dissociative-trance-cultural`](./skills/dsm5tr-dissociative-trance-cultural/SKILL.md) | Cultural Trance & Possession vs Dissociation |

### Somatic Symptom & Related Disorders (6 Skills)
_Somatic symptom, illness anxiety, functional neurological symptom, psychological factors, and factitious disorder._

| Skill | Focus |
|---|---|
| [`dsm5tr-somatic-symptom-disorder`](./skills/dsm5tr-somatic-symptom-disorder/SKILL.md) | Somatic Symptom Disorder |
| [`dsm5tr-illness-anxiety-disorder`](./skills/dsm5tr-illness-anxiety-disorder/SKILL.md) | Illness Anxiety Disorder |
| [`dsm5tr-functional-neurological-symptom`](./skills/dsm5tr-functional-neurological-symptom/SKILL.md) | Functional Neurological Symptom Disorder (Conversion) |
| [`dsm5tr-psychological-factors-medical`](./skills/dsm5tr-psychological-factors-medical/SKILL.md) | Psychological Factors Affecting Other Medical Conditions |
| [`dsm5tr-factitious-disorder`](./skills/dsm5tr-factitious-disorder/SKILL.md) | Factitious Disorder (Self or Another) |
| [`dsm5tr-somatic-medical-collaboration`](./skills/dsm5tr-somatic-medical-collaboration/SKILL.md) | Non-Dismissive Medical–Psychiatric Collaboration |

### Feeding, Eating & Elimination Disorders (10 Skills)
_Pica, rumination, ARFID, anorexia, bulimia, binge-eating, OSFED, enuresis, and encopresis._

| Skill | Focus |
|---|---|
| [`dsm5tr-eating-elimination`](./skills/dsm5tr-eating-elimination/SKILL.md) | Feeding, Eating & Elimination Disorders (Overview) |
| [`dsm5tr-pica`](./skills/dsm5tr-pica/SKILL.md) | Pica |
| [`dsm5tr-rumination-disorder`](./skills/dsm5tr-rumination-disorder/SKILL.md) | Rumination Disorder |
| [`dsm5tr-arfid`](./skills/dsm5tr-arfid/SKILL.md) | Avoidant/Restrictive Food Intake Disorder (ARFID) |
| [`dsm5tr-anorexia-nervosa`](./skills/dsm5tr-anorexia-nervosa/SKILL.md) | Anorexia Nervosa |
| [`dsm5tr-bulimia-nervosa`](./skills/dsm5tr-bulimia-nervosa/SKILL.md) | Bulimia Nervosa |
| [`dsm5tr-binge-eating-disorder`](./skills/dsm5tr-binge-eating-disorder/SKILL.md) | Binge-Eating Disorder (BED) |
| [`dsm5tr-osfed-atypical-eating`](./skills/dsm5tr-osfed-atypical-eating/SKILL.md) | OSFED & Atypical Eating Presentations |
| [`dsm5tr-enuresis`](./skills/dsm5tr-enuresis/SKILL.md) | Enuresis |
| [`dsm5tr-encopresis`](./skills/dsm5tr-encopresis/SKILL.md) | Encopresis |

### Sleep-Wake Disorders (13 Skills)
_Insomnia, hypersomnolence, narcolepsy, sleep apnea, circadian rhythm, parasomnias, and restless legs._

| Skill | Focus |
|---|---|
| [`dsm5tr-sleep-wake-disorders`](./skills/dsm5tr-sleep-wake-disorders/SKILL.md) | Sleep-Wake Disorders (Overview) |
| [`dsm5tr-insomnia-disorder`](./skills/dsm5tr-insomnia-disorder/SKILL.md) | Insomnia Disorder |
| [`dsm5tr-hypersomnolence-disorder`](./skills/dsm5tr-hypersomnolence-disorder/SKILL.md) | Hypersomnolence Disorder |
| [`dsm5tr-narcolepsy`](./skills/dsm5tr-narcolepsy/SKILL.md) | Narcolepsy |
| [`dsm5tr-obstructive-sleep-apnea`](./skills/dsm5tr-obstructive-sleep-apnea/SKILL.md) | Obstructive Sleep Apnea Hypopnea (OSA) |
| [`dsm5tr-central-sleep-apnea`](./skills/dsm5tr-central-sleep-apnea/SKILL.md) | Central Sleep Apnea (CSA) |
| [`dsm5tr-sleep-related-hypoventilation`](./skills/dsm5tr-sleep-related-hypoventilation/SKILL.md) | Sleep-Related Hypoventilation |
| [`dsm5tr-circadian-rhythm-sleep-wake`](./skills/dsm5tr-circadian-rhythm-sleep-wake/SKILL.md) | Circadian Rhythm Sleep-Wake Disorders |
| [`dsm5tr-nrem-sleep-arousal`](./skills/dsm5tr-nrem-sleep-arousal/SKILL.md) | NREM Sleep Arousal Disorders (Sleepwalking & Sleep Terrors) |
| [`dsm5tr-nightmare-disorder`](./skills/dsm5tr-nightmare-disorder/SKILL.md) | Nightmare Disorder |
| [`dsm5tr-rem-sleep-behavior-disorder`](./skills/dsm5tr-rem-sleep-behavior-disorder/SKILL.md) | REM Sleep Behavior Disorder (RBD) |
| [`dsm5tr-restless-legs-syndrome`](./skills/dsm5tr-restless-legs-syndrome/SKILL.md) | Restless Legs Syndrome (RLS) |
| [`dsm5tr-substance-induced-sleep`](./skills/dsm5tr-substance-induced-sleep/SKILL.md) | Substance/Medication-Induced Sleep Disorder |

### Sexual Dysfunctions, Gender Dysphoria & Paraphilic Disorders (18 Skills)
_Sexual dysfunctions, affirmative DSM-5-TR gender dysphoria, and clinical boundaries of paraphilic disorders._

| Skill | Focus |
|---|---|
| [`dsm5tr-gender-sexual-paraphilic`](./skills/dsm5tr-gender-sexual-paraphilic/SKILL.md) | Gender, Sexual & Paraphilic Chapters (Overview) |
| [`dsm5tr-delayed-ejaculation`](./skills/dsm5tr-delayed-ejaculation/SKILL.md) | Delayed Ejaculation |
| [`dsm5tr-erectile-disorder`](./skills/dsm5tr-erectile-disorder/SKILL.md) | Erectile Disorder |
| [`dsm5tr-female-orgasmic-disorder`](./skills/dsm5tr-female-orgasmic-disorder/SKILL.md) | Female Orgasmic Disorder |
| [`dsm5tr-female-sexual-interest-arousal`](./skills/dsm5tr-female-sexual-interest-arousal/SKILL.md) | Female Sexual Interest/Arousal Disorder |
| [`dsm5tr-genito-pelvic-pain-penetration`](./skills/dsm5tr-genito-pelvic-pain-penetration/SKILL.md) | Genito-Pelvic Pain/Penetration Disorder |
| [`dsm5tr-male-hypoactive-sexual-desire`](./skills/dsm5tr-male-hypoactive-sexual-desire/SKILL.md) | Male Hypoactive Sexual Desire Disorder |
| [`dsm5tr-premature-ejaculation`](./skills/dsm5tr-premature-ejaculation/SKILL.md) | Premature (Early) Ejaculation |
| [`dsm5tr-substance-induced-sexual-dysfunction`](./skills/dsm5tr-substance-induced-sexual-dysfunction/SKILL.md) | Substance/Medication-Induced Sexual Dysfunction |
| [`dsm5tr-gender-dysphoria-children`](./skills/dsm5tr-gender-dysphoria-children/SKILL.md) | Gender Dysphoria in Children |
| [`dsm5tr-gender-dysphoria-adolescents-adults`](./skills/dsm5tr-gender-dysphoria-adolescents-adults/SKILL.md) | Gender Dysphoria in Adolescents and Adults |
| [`dsm5tr-voyeuristic-disorder`](./skills/dsm5tr-voyeuristic-disorder/SKILL.md) | Voyeuristic Disorder |
| [`dsm5tr-exhibitionistic-disorder`](./skills/dsm5tr-exhibitionistic-disorder/SKILL.md) | Exhibitionistic Disorder |
| [`dsm5tr-frotteuristic-disorder`](./skills/dsm5tr-frotteuristic-disorder/SKILL.md) | Frotteuristic Disorder |
| [`dsm5tr-sexual-masochism-disorder`](./skills/dsm5tr-sexual-masochism-disorder/SKILL.md) | Sexual Masochism Disorder |
| [`dsm5tr-sexual-sadism-disorder`](./skills/dsm5tr-sexual-sadism-disorder/SKILL.md) | Sexual Sadism Disorder |
| [`dsm5tr-pedophilic-disorder`](./skills/dsm5tr-pedophilic-disorder/SKILL.md) | Pedophilic Disorder |
| [`dsm5tr-fetishistic-transvestic-disorders`](./skills/dsm5tr-fetishistic-transvestic-disorders/SKILL.md) | Fetishistic & Transvestic Disorders |

### Disruptive, Impulse-Control, and Conduct Disorders (7 Skills)
_ODD, intermittent explosive disorder, conduct disorder, pyromania, kleptomania, and bias mitigation._

| Skill | Focus |
|---|---|
| [`dsm5tr-disruptive-impulse-conduct`](./skills/dsm5tr-disruptive-impulse-conduct/SKILL.md) | Disruptive, Impulse-Control & Conduct Disorders (Overview) |
| [`dsm5tr-oppositional-defiant-disorder`](./skills/dsm5tr-oppositional-defiant-disorder/SKILL.md) | Oppositional Defiant Disorder (ODD) |
| [`dsm5tr-intermittent-explosive-disorder`](./skills/dsm5tr-intermittent-explosive-disorder/SKILL.md) | Intermittent Explosive Disorder (IED) |
| [`dsm5tr-conduct-disorder`](./skills/dsm5tr-conduct-disorder/SKILL.md) | Conduct Disorder |
| [`dsm5tr-pyromania`](./skills/dsm5tr-pyromania/SKILL.md) | Pyromania |
| [`dsm5tr-kleptomania`](./skills/dsm5tr-kleptomania/SKILL.md) | Kleptomania |
| [`dsm5tr-antisocial-conduct-trajectory`](./skills/dsm5tr-antisocial-conduct-trajectory/SKILL.md) | Youth Conduct Trajectory & Bias Mitigation |

### Substance-Related & Addictive Disorders (15 Skills)
_10 substance classes, intoxication/withdrawal emergencies, gambling disorder, and Section III internet gaming._

| Skill | Focus |
|---|---|
| [`dsm5tr-substance-addictive`](./skills/dsm5tr-substance-addictive/SKILL.md) | Substance-Related & Addictive Disorders (Overview) |
| [`dsm5tr-alcohol-use-disorder`](./skills/dsm5tr-alcohol-use-disorder/SKILL.md) | Alcohol Use Disorder (AUD) |
| [`dsm5tr-alcohol-intoxication-withdrawal`](./skills/dsm5tr-alcohol-intoxication-withdrawal/SKILL.md) | Alcohol Intoxication & Withdrawal (Delirium Tremens) |
| [`dsm5tr-caffeine-intoxication-withdrawal`](./skills/dsm5tr-caffeine-intoxication-withdrawal/SKILL.md) | Caffeine Intoxication, Withdrawal & Use Disorder |
| [`dsm5tr-cannabis-related-disorders`](./skills/dsm5tr-cannabis-related-disorders/SKILL.md) | Cannabis-Related Disorders |
| [`dsm5tr-phencyclidine-hallucinogen-disorders`](./skills/dsm5tr-phencyclidine-hallucinogen-disorders/SKILL.md) | Phencyclidine & Other Hallucinogen Disorders |
| [`dsm5tr-hallucinogen-persisting-perception`](./skills/dsm5tr-hallucinogen-persisting-perception/SKILL.md) | Hallucinogen Persisting Perception Disorder (HPPD) |
| [`dsm5tr-inhalant-related-disorders`](./skills/dsm5tr-inhalant-related-disorders/SKILL.md) | Inhalant-Related Disorders |
| [`dsm5tr-opioid-use-disorder`](./skills/dsm5tr-opioid-use-disorder/SKILL.md) | Opioid Use Disorder (OUD) |
| [`dsm5tr-opioid-intoxication-withdrawal`](./skills/dsm5tr-opioid-intoxication-withdrawal/SKILL.md) | Opioid Intoxication & Withdrawal |
| [`dsm5tr-sedative-hypnotic-anxiolytic-disorders`](./skills/dsm5tr-sedative-hypnotic-anxiolytic-disorders/SKILL.md) | Sedative, Hypnotic, or Anxiolytic Disorders |
| [`dsm5tr-stimulant-related-disorders`](./skills/dsm5tr-stimulant-related-disorders/SKILL.md) | Stimulant-Related Disorders |
| [`dsm5tr-tobacco-use-disorder`](./skills/dsm5tr-tobacco-use-disorder/SKILL.md) | Tobacco Use Disorder |
| [`dsm5tr-gambling-disorder`](./skills/dsm5tr-gambling-disorder/SKILL.md) | Gambling Disorder |
| [`dsm5tr-internet-gaming-disorder`](./skills/dsm5tr-internet-gaming-disorder/SKILL.md) | Internet Gaming Disorder (Section III) |

### Neurocognitive Disorders (14 Skills)
_Delirium, mild vs major NCD, etiological subtypes, reversible medical workup, and Section III PAE._

| Skill | Focus |
|---|---|
| [`dsm5tr-neurocognitive-disorders`](./skills/dsm5tr-neurocognitive-disorders/SKILL.md) | Neurocognitive Disorders (Overview) |
| [`dsm5tr-delirium`](./skills/dsm5tr-delirium/SKILL.md) | Delirium (Medical Emergency) |
| [`dsm5tr-mild-vs-major-ncd`](./skills/dsm5tr-mild-vs-major-ncd/SKILL.md) | Mild vs Major Neurocognitive Disorder |
| [`dsm5tr-ncd-alzheimers-disease`](./skills/dsm5tr-ncd-alzheimers-disease/SKILL.md) | NCD Due to Alzheimer's Disease |
| [`dsm5tr-ncd-frontotemporal`](./skills/dsm5tr-ncd-frontotemporal/SKILL.md) | Frontotemporal Neurocognitive Disorder |
| [`dsm5tr-ncd-lewy-bodies`](./skills/dsm5tr-ncd-lewy-bodies/SKILL.md) | NCD With Lewy Bodies |
| [`dsm5tr-ncd-vascular`](./skills/dsm5tr-ncd-vascular/SKILL.md) | Vascular Neurocognitive Disorder |
| [`dsm5tr-ncd-traumatic-brain-injury`](./skills/dsm5tr-ncd-traumatic-brain-injury/SKILL.md) | NCD Due to Traumatic Brain Injury (TBI) |
| [`dsm5tr-ncd-substance-medication`](./skills/dsm5tr-ncd-substance-medication/SKILL.md) | Substance/Medication-Induced Neurocognitive Disorder |
| [`dsm5tr-ncd-hiv-infection`](./skills/dsm5tr-ncd-hiv-infection/SKILL.md) | NCD Due to HIV Infection (HAND) |
| [`dsm5tr-ncd-prion-disease`](./skills/dsm5tr-ncd-prion-disease/SKILL.md) | NCD Due to Prion Disease |
| [`dsm5tr-ncd-parkinsons-huntingtons`](./skills/dsm5tr-ncd-parkinsons-huntingtons/SKILL.md) | NCD Due to Parkinson's or Huntington's Disease |
| [`dsm5tr-ncd-reversible-workup`](./skills/dsm5tr-ncd-reversible-workup/SKILL.md) | Reversible Cognitive Decline Workup |
| [`dsm5tr-ncd-prenatal-alcohol-section3`](./skills/dsm5tr-ncd-prenatal-alcohol-section3/SKILL.md) | Neurobehavioral Disorder Associated With Prenatal Alcohol Exposure (Section III) |

### Personality Disorders & AMPD (14 Skills)
_Clusters A, B, C, Section III AMPD (Criterion A & B), differential diagnosis, and stigma reduction._

| Skill | Focus |
|---|---|
| [`dsm5tr-personality-disorders`](./skills/dsm5tr-personality-disorders/SKILL.md) | Personality Disorders & AMPD (Overview) |
| [`dsm5tr-paranoid-personality`](./skills/dsm5tr-paranoid-personality/SKILL.md) | Paranoid Personality Disorder |
| [`dsm5tr-schizoid-personality`](./skills/dsm5tr-schizoid-personality/SKILL.md) | Schizoid Personality Disorder |
| [`dsm5tr-antisocial-personality`](./skills/dsm5tr-antisocial-personality/SKILL.md) | Antisocial Personality Disorder (ASPD) |
| [`dsm5tr-borderline-personality`](./skills/dsm5tr-borderline-personality/SKILL.md) | Borderline Personality Disorder (BPD) |
| [`dsm5tr-histrionic-personality`](./skills/dsm5tr-histrionic-personality/SKILL.md) | Histrionic Personality Disorder |
| [`dsm5tr-narcissistic-personality`](./skills/dsm5tr-narcissistic-personality/SKILL.md) | Narcissistic Personality Disorder (NPD) |
| [`dsm5tr-avoidant-personality`](./skills/dsm5tr-avoidant-personality/SKILL.md) | Avoidant Personality Disorder |
| [`dsm5tr-dependent-personality`](./skills/dsm5tr-dependent-personality/SKILL.md) | Dependent Personality Disorder |
| [`dsm5tr-obsessive-compulsive-personality`](./skills/dsm5tr-obsessive-compulsive-personality/SKILL.md) | Obsessive-Compulsive Personality Disorder (OCPD) |
| [`dsm5tr-ampd-lpfs-criterion-a`](./skills/dsm5tr-ampd-lpfs-criterion-a/SKILL.md) | AMPD Criterion A: Level of Personality Functioning (LPFS) |
| [`dsm5tr-ampd-trait-domains-criterion-b`](./skills/dsm5tr-ampd-trait-domains-criterion-b/SKILL.md) | AMPD Criterion B: 5 Maladaptive Trait Domains |
| [`dsm5tr-personality-vs-trauma-mood`](./skills/dsm5tr-personality-vs-trauma-mood/SKILL.md) | Differential: Personality vs Complex Trauma vs Mood |
| [`dsm5tr-personality-stigma-reduction`](./skills/dsm5tr-personality-stigma-reduction/SKILL.md) | De-Stigmatizing Personality Language |

### Medication Movement Disorders, Clinical Attention & Risk (14 Skills)
_EPS/NMS emergencies, Suicidal Behavior & NSSI Z-codes (DSM-5-TR), SDOH/relational contexts, and ICD-10-CM coding._

| Skill | Focus |
|---|---|
| [`dsm5tr-neuroleptic-induced-parkinsonism`](./skills/dsm5tr-neuroleptic-induced-parkinsonism/SKILL.md) | Medication-Induced Parkinsonism & Postural Tremor |
| [`dsm5tr-neuroleptic-malignant-syndrome`](./skills/dsm5tr-neuroleptic-malignant-syndrome/SKILL.md) | Neuroleptic Malignant Syndrome (NMS — Emergency) |
| [`dsm5tr-acute-dystonia-akathisia`](./skills/dsm5tr-acute-dystonia-akathisia/SKILL.md) | Medication-Induced Acute Dystonia & Akathisia |
| [`dsm5tr-tardive-dyskinesia-syndromes`](./skills/dsm5tr-tardive-dyskinesia-syndromes/SKILL.md) | Tardive Dyskinesia, Tardive Dystonia & Tardive Akathisia |
| [`dsm5tr-antidepressant-discontinuation`](./skills/dsm5tr-antidepressant-discontinuation/SKILL.md) | Antidepressant Discontinuation Syndrome |
| [`dsm5tr-suicidal-behavior-zcode`](./skills/dsm5tr-suicidal-behavior-zcode/SKILL.md) | Suicidal Behavior (DSM-5-TR Clinical Attention Code) |
| [`dsm5tr-nonsuicidal-self-injury`](./skills/dsm5tr-nonsuicidal-self-injury/SKILL.md) | Nonsuicidal Self-Injury (NSSI — DSM-5-TR Code) |
| [`dsm5tr-relational-family-problems`](./skills/dsm5tr-relational-family-problems/SKILL.md) | Relational & Family Problems (Clinical Attention) |
| [`dsm5tr-abuse-neglect-maltreatment`](./skills/dsm5tr-abuse-neglect-maltreatment/SKILL.md) | Abuse, Neglect & Maltreatment (Clinical Attention) |
| [`dsm5tr-social-economic-housing-context`](./skills/dsm5tr-social-economic-housing-context/SKILL.md) | Social, Economic & Housing Context (SDOH) |
| [`dsm5tr-educational-occupational-problems`](./skills/dsm5tr-educational-occupational-problems/SKILL.md) | Educational & Occupational Problems |
| [`dsm5tr-legal-crime-forensic-context`](./skills/dsm5tr-legal-crime-forensic-context/SKILL.md) | Legal, Crime & Forensic Context (Clinical Attention) |
| [`dsm5tr-survivor-consultation-prep`](./skills/dsm5tr-survivor-consultation-prep/SKILL.md) | Global Survivor Consultation Prep Builder |
| [`dsm5tr-icd10cm-coding-navigation`](./skills/dsm5tr-icd10cm-coding-navigation/SKILL.md) | DSM-5-TR ICD-10-CM Coding & Appendix Guide |

---

## License

All original synthesized skill documentation, reference guides, and survivor workbooks in this repository are licensed under the **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** license ([`LICENSE`](./LICENSE))—a non-GNU open license for educational, medical-reference, and non-software works that allows anyone worldwide to freely share, translate, adapt, and build upon this material for **non-commercial / non-profit** purposes with attribution. **Commercial use is prohibited.**

**Future Public Domain (CC0 1.0) Transition:** Upon the expiration of the applicable copyright term under the laws of the **United States**, **European Union (EU)** member states, **Australia & New Zealand (ANZ)**, and **Indonesia**, all original copyrightable contributions in this repository are intended to be dedicated to the public domain under **Creative Commons Zero (CC0 1.0 Universal)**.

Third-party trademarks and copyrighted publications (*DSM-5* and *DSM-5-TR* by the American Psychiatric Association) remain the property of their respective owners and are governed by applicable intellectual property laws as noted in the Copyright & Ethical AI Compliance section above.
