# Awesome Vietnamese Speech Recognition [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated, research-focused list of datasets, benchmarks, papers, models, and tools for automatic speech recognition (ASR) of Vietnamese.

This is an independent community project and is not affiliated with any company or organization. Every entry links to a publicly available paper, dataset, model, or tool. Licenses are noted where the source states one. Always check the original terms before using a resource, especially for re-uploaded (mirror) datasets.

*Links last verified: December 2026.*

## Contents

- [Datasets](#datasets)
  - [General-Purpose Corpora](#general-purpose-corpora)
  - [VLSP Shared-Task Data](#vlsp-shared-task-data)
  - [Large Web-Scale Corpora](#large-web-scale-corpora)
  - [Dialects and Accents](#dialects-and-accents)
  - [Domain-Specific](#domain-specific)
  - [Code-Switching](#code-switching)
  - [Spoken Language Understanding](#spoken-language-understanding)
  - [Test Sets and Benchmarks](#test-sets-and-benchmarks)
- [Shared Tasks](#shared-tasks)
- [Papers](#papers)
  - [HMM-GMM, Early DNN, and Tone Modeling](#hmm-gmm-early-dnn-and-tone-modeling)
  - [End-to-End and Self-Supervised ASR](#end-to-end-and-self-supervised-asr)
  - [Dialects, Code-Switching, and Robustness](#dialects-code-switching-and-robustness)
  - [Medical Domain](#medical-domain)
  - [Post-Processing and Spoken Language Understanding](#post-processing-and-spoken-language-understanding)
  - [VLSP System Papers](#vlsp-system-papers)
- [Models](#models)
  - [Vietnamese ASR Models](#vietnamese-asr-models)
  - [Multilingual Models with Vietnamese](#multilingual-models-with-vietnamese)
- [Reported Results](#reported-results)
- [Toolkits](#toolkits)
- [Post-Processing Tools](#post-processing-tools)
- [Evaluation](#evaluation)
- [Open Problems](#open-problems)
- [Related Lists](#related-lists)
- [Contributing](#contributing)

## Datasets

Datasets marked *(mirror)* are re-uploads by third parties; the license shown is the mirror's tag and may not match the original release.

### General-Purpose Corpora

- [VIVOS](https://huggingface.co/datasets/AILAB-VNUHCM/vivos) - 15 hours of read speech recorded in a quiet room (46 training speakers, 19 test speakers). It is the most widely reported Vietnamese test set. [[paper](https://aclanthology.org/W16-5207/)] [[Zenodo](https://doi.org/10.5281/zenodo.7068130)] `WLSI 2016` `CC BY-NC-SA 4.0`
- [Common Voice (vi)](https://mozilladatacollective.com/datasets/cmxnvdcsi00ah06mn5vpeoj07) - Crowdsourced read speech; v28.0 has about 23 hours, of which about 8 are validated, from 420 voices. Since late 2025 it is distributed through the Mozilla Data Collective; always report the version. `CC0-1.0`
- [FLEURS (vi_vn)](https://huggingface.co/datasets/google/fleurs) - Read Wikipedia sentences from FLORES (2,994 train / 361 validation / 857 test utterances). [[paper](https://arxiv.org/abs/2205.12446)] `CC BY 4.0`
- [Bud500](https://huggingface.co/datasets/linhtran92/viet_bud500) - About 500 hours of podcasts and other web audio covering regional accents, with 7,500-utterance validation and test splits. The card states both CC BY-NC-SA 4.0 and Apache-2.0. [[repo](https://github.com/quocanh34/Bud500)] `Gated`
- [LSVSC](https://doi.org/10.3390/electronics13050977) - About 100 hours labeled for gender, dialect, and 10 topics. [[mirror](https://huggingface.co/datasets/doof-ferb/LSVSC)] `Electronics 2024` `License: not stated in paper`
- [FPT Open Speech Dataset (FOSD)](https://data.mendeley.com/datasets/k9sxg2twv4/4) - About 30 hours (25,921 utterances) with transcripts and timestamps. `CC BY 4.0`
- [DNU-ViSpeech](https://huggingface.co/datasets/TrangLe2108/DNU-ViSpeech) - 75.6 hours of read speech from 26 speakers, shipped with a locked text normalizer and scoring scripts. `CC BY-NC 4.0`
- [InfoRe-1](https://huggingface.co/datasets/doof-ferb/infore1_25hours) - 25 hours of single-speaker read speech. *(mirror)* `CC BY 4.0`

### VLSP Shared-Task Data

VLSP datasets are distributed to researchers through the [VLSP resource request](https://vlsp.org.vn/resources) and usually carry no public license.

- [VLSP 2020 ASR](https://vlsp.org.vn/vlsp2020/eval/asr) - About 250 hours of transcribed training data plus two test sets: T1 (read and broadcast) and T2 (noisy, spontaneous). A 100-hour subset was released publicly ([mirror](https://huggingface.co/datasets/doof-ferb/vlsp2020_vinai_100h)).
- [VLSP 2021 ASR](https://vlsp.org.vn/vlsp2021/eval/asr) - About 216 hours of general labeled data, 23 hours of labeled online lectures, and 361 hours of unlabeled in-domain audio. [[overview](https://doi.org/10.25073/2588-1086/vnucsce.356)]
- [VLSP 2022 ASR](https://vlsp.org.vn/vlsp2022/eval/asr) - About 50 hours of transcribed data plus about 400 hours of untranscribed in-domain audio.
- [VLSP 2023 ASR + SER](https://vlsp.org.vn/vlsp2023/eval/asr) - 60 hours transcribed, 200 hours unlabeled, and emotion-labeled sets.
- [VLSP 2019 ASR](https://vlsp.org.vn/vlsp2019/eval/asr) - About 415 hours of labeled training data (315K utterances) with the test2018 and test2019 sets.
- [VLSP 2018 ASR](https://vlsp.org.vn/vlsp2018/eval/asr) - A 2-hour news test set (North/South/Central at 50/40/10%).

### Large Web-Scale Corpora

- [GigaSpeech 2 (vi)](https://huggingface.co/datasets/speechcolab/gigaspeech2) - About 6,000 hours of refined, automatically transcribed YouTube audio (7,324 hours raw), with human-checked 10-hour dev and 11-hour test sets. [[paper](https://aclanthology.org/2025.acl-long.135/)] `ACL 2025` `Non-commercial research, gated`
- [YODAS (vi)](https://huggingface.co/datasets/espnet/yodas) - YouTube audio with user-uploaded captions (vi000, about 780 hours) and automatic captions (about 9,200 hours). [[paper](https://arxiv.org/abs/2406.00899)] `ASRU 2023` `CC BY 4.0`
- [MSR-86K (vi)](https://huggingface.co/datasets/Alex-Song/MSR-86K) - About 5,957 hours of YouTube-derived Vietnamese training data. [[paper](https://www.isca-archive.org/interspeech_2024/li24s_interspeech.html)] `Interspeech 2024` `CC BY-NC-ND 4.0, gated`
- [VietSpeech](https://huggingface.co/datasets/NhutP/VietSpeech) - More than 1,100 hours (about 1M utterances) from social media sources; formerly VSV-1100. `Apache-2.0, gated`
- [viVoice](https://huggingface.co/datasets/capleaf/viVoice) - About 1,017 hours from 186 YouTube channels at 24 kHz, built for TTS. `CC BY-NC-SA 4.0, gated`
- [PhoAudiobook](https://huggingface.co/datasets/thivux/phoaudiobook) - About 941 hours of audiobook speech from 710 speakers, built for TTS but usable for ASR. [[paper](https://aclanthology.org/2025.acl-short.81/)] `ACL 2025` `Research/education only, gated`
- [WorldSpeech (vn_vi)](https://huggingface.co/datasets/disco-eth/WorldSpeech) - About 726 hours of Radio Free Asia Vietnamese (transcripts and URLs; audio fetched separately). [[paper](https://arxiv.org/abs/2605.09167)] `CC BY-NC 4.0`
- [InfoRe-2](https://huggingface.co/datasets/doof-ferb/infore2_audiobooks) - About 415 hours of audiobook readings with automatically aligned transcripts. *(mirror)* `CC BY 4.0`

### Dialects and Accents

- [ViMD](https://huggingface.co/datasets/nguyendv02/ViMD_Dataset) - 102.6 hours of provincial TV news covering all 63 provincial dialects (12,955 speakers), for dialect identification and ASR. [[paper](https://aclanthology.org/2024.emnlp-main.426/)] `EMNLP 2024` `CC BY-NC-ND 4.0`
- IARPA Babel Vietnamese (LDC2017S01) - About 201 hours of conversational and scripted telephone speech from four dialect regions. `LDC license`
- [GlobalPhone Vietnamese](https://catalog.elra.info/en-us/repository/browse/ELRA-S0322/) - 25 hours of read news from 160 speakers. `ELRA license`

### Domain-Specific

- [VietMed](https://huggingface.co/datasets/leduckhai/VietMed) - 16 hours of labeled medical conversation plus 1,000 hours of unlabeled medical and 1,200 hours of unlabeled general audio. Transcripts were revised in 2026, so the paper's numbers are not exactly reproducible. [[paper](https://aclanthology.org/2024.lrec-main.1509/)] `LREC-COLING 2024` `MIT`
- [MultiMed](https://huggingface.co/datasets/leduckhai/MultiMed) - Multilingual medical ASR in five languages, including Vietnamese. Its Vietnamese test split appears to overlap VietMed. [[paper](https://aclanthology.org/2025.acl-industry.79/)] `ACL 2025 Industry` `MIT`
- [ViCocktail](https://huggingface.co/datasets/nguyenvulebinh/ViCocktail) - 271 hours of audio-visual speech from 2,411 speakers, the first Vietnamese AVSR dataset. [[paper](https://www.isca-archive.org/interspeech_2025/nguyen25d_interspeech.html)] `Interspeech 2025`
- [VietMDD](https://github.com/VietMDDDataset/VietMDD) - 4.9 hours with canonical and annotated phonemes, for mispronunciation detection. [[paper](https://www.isca-archive.org/interspeech_2023/huu23_interspeech.html)] `Interspeech 2023`
- [VLSP 2023 Mispronunciation Detection](https://vlsp.org.vn/vlsp2023/eval/vmd) - Includes speech from children aged 5–7, with phoneme-level labels.

### Code-Switching

- [ViMedCSS](https://huggingface.co/datasets/tensorxt/ViMedCSS) - About 34 hours of medical speech in which every utterance contains English medical terms, with a "hard" split for rare terms. [[paper](https://arxiv.org/abs/2602.12911)] `LREC 2026` `CC BY 4.0`
- CanVEC - About 10 hours of natural Vietnamese–English conversation from 45 bilinguals, annotated for language and POS; available for research on request. [[paper](https://aclanthology.org/2020.lrec-1.507/)] `LREC 2020`
- VietPrism - Announced 993-hour corpus covering five dialect groups, about half of it code-switched; no public download yet. [[paper](https://arxiv.org/abs/2609.30005)] `arXiv 2026`

### Spoken Language Understanding

- [VN-SLU](https://www.isca-archive.org/interspeech_2024/tran24b_interspeech.html) - 17,321 smart-home utterances from 240 speakers for spoken intent detection and slot filling. `Interspeech 2024`
- [Speech-MASSIVE (vi-VN)](https://huggingface.co/datasets/FBK-MT/Speech-MASSIVE) - Spoken version of the MASSIVE SLU benchmark. [[paper](https://arxiv.org/abs/2408.03900)] `CC BY-NC-SA 4.0`
- [ViToSA](https://www.isca-archive.org/interspeech_2025/do25b_interspeech.html) - About 25 hours of speech annotated for toxic-span detection. `Interspeech 2025` `CC BY-NC-ND 4.0`

### Test Sets and Benchmarks

| Test set | Size | Notes |
|---|---|---|
| VIVOS test | 760 utt., 0.75 h | Read speech, quiet room |
| Common Voice vi test | Varies by version | Always state the version (CV14, CV17, …) |
| FLEURS vi_vn test | 857 utt. | Read Wikipedia sentences |
| VLSP 2020 T1 / T2 | 7.5 h / 6.0 h | T2 is noisy and spontaneous |
| GigaSpeech 2 vi test | 11.0 h | Multi-domain YouTube |
| ViMD test | 10.9 h | 63 provincial dialects |
| VietMed test | 3,437 utt. | Medical conversation |
| Bud500 test | 7,500 utt. | Web audio |

- [Open ASR Leaderboard (multilingual)](https://huggingface.co/datasets/hf-audio/open-asr-leaderboard-multilingual-datasets) - Includes `fleurs_vi` and `mcv_vi` configurations. [[paper](https://arxiv.org/abs/2510.06961)] [[code](https://github.com/huggingface/open_asr_leaderboard)]
- [SEA-SpeechBench (ASR)](https://huggingface.co/datasets/MERaLiON/sea_audiobench_datasets_ASR) - Southeast Asian audio benchmark with Vietnamese Bud500, Common Voice, FLEURS, and VietMed subsets. `CC BY-NC-ND 4.0`
- [Vietnamese ASR leaderboard set](https://huggingface.co/datasets/VietAudio-team/Vietnamese-asr-leaderboard) - A community aggregation of about 212 hours of test and validation portions from nine public sets, with fixed normalization. Source licenses apply.
- [vi-asr-noise-bench](https://huggingface.co/datasets/1qh/vi-asr-noise-bench) - FLEURS vi test clips mixed with MUSAN and babble noise at 20/10/5/0 dB SNR. `CC BY 4.0`

## Shared Tasks

| Year | Campaign | Task | Link |
|---|---|---|---|
| 2025 | VLSP | ASR + speech emotion recognition, with an approved list of external resources | [task](https://vlsp.org.vn/vlsp2025/eval/asr-ser) · [overview](https://aclanthology.org/2025.vlsp-1.1/) |
| 2023 | VLSP | ASR + speech emotion recognition | [task](https://vlsp.org.vn/vlsp2023/eval/asr) |
| 2023 | VLSP | Vietnamese mispronunciation detection | [task](https://vlsp.org.vn/vlsp2023/eval/vmd) |
| 2022 | VLSP | Limited-data ASR (T1) and spontaneous speech (T2) | [task](https://vlsp.org.vn/vlsp2022/eval/asr) |
| 2021 | VLSP | ASR with unlabeled in-domain data (T1) and spontaneous speech (T2); metric changed to syllable error rate | [task](https://vlsp.org.vn/vlsp2021/eval/asr) · [overview](https://doi.org/10.25073/2588-1086/vnucsce.356) |
| 2021 | NIST | OpenASR20: conversational telephone ASR in 10 low-resource languages, including Vietnamese | [paper](https://doi.org/10.21437/interspeech.2021-1930) |
| 2020 | VLSP | Closed-data ASR (T1) and noisy, spontaneous ASR (T2) | [task](https://vlsp.org.vn/vlsp2020/eval/asr) |
| 2019 | VLSP | ASR with about 415 hours of training data | [task](https://vlsp.org.vn/vlsp2019/eval/asr) |
| 2018 | VLSP | News ASR | [task](https://vlsp.org.vn/vlsp2018/eval/asr) |
| 2016 | MediaEval | Zero-Cost Speech Recognition, with Vietnamese as the target language and public data only | [overview](https://ceur-ws.org/Vol-1739/MediaEval_2016_paper_8.pdf) |

There was no VLSP campaign page for 2024, and VLSP 2026 has no ASR task (it has speech quality assessment and speaker recognition instead).

## Papers

Papers in each section are listed from newest to oldest.

### HMM-GMM, Early DNN, and Tone Modeling

- [Development of High-Performance and Large-Scale Vietnamese Automatic Speech Recognition Systems](https://doi.org/10.15625/1813-9663/34/4/13165) - Large-scale Vietnamese ASR systems from the VLSP 2018 special issue. `JCSC 2019`
- [Development of a Vietnamese Large Vocabulary Continuous Speech Recognition System under Noisy Conditions](https://doi.org/10.1145/3287921.3287938) - A 500-hour read-speech system evaluated on noisy test data. `SoICT 2018`
- [A non-expert Kaldi recipe for Vietnamese Speech Recognition System](https://aclanthology.org/W16-5207/) - A Kaldi recipe that also releases the VIVOS corpus. `WLSI 2016`
- [Cross-Gender and Cross-Dialect Tone Recognition for Vietnamese](https://doi.org/10.21437/interspeech.2016-405) - Tone recognition with harmonicity and F0-shape features across genders and dialects. `Interspeech 2016`
- [Improving bottleneck features for Vietnamese large vocabulary continuous speech recognition system using deep neural networks](https://doi.org/10.15625/1813-9663/31/4/5944) - Bottleneck features from DNNs pre-trained as denoising autoencoders. `JCSC 2016`
- [Study on incorporating tone into speech recognition of Vietnamese](https://doi.org/10.1109/ecmsm.2015.7208688) - Compares 15 phoneme-, vowel-, and rhyme-based ways of modeling tone. `ECMSM 2015`
- [The Vietnamese speech recognition based on rectified linear units deep neural network and spoken term detection system combination](https://doi.org/10.1109/iscslp.2014.6936574) - ReLU DNN acoustic models with pitch and tone features on OpenKWS13 data. `ISCSLP 2014`
- [Models of tone for tonal and non-tonal languages](https://doi.org/10.1109/asru.2013.6707740) - Neural tone and pitch features that consistently help Vietnamese and Cantonese ASR. `ASRU 2013`
- [Optimization on Vietnamese large vocabulary speech recognition](https://www.isca-archive.org/sltu_2010/vu10_sltu.html) - Optimizes a large-vocabulary Vietnamese system. `SLTU 2010`
- [Automatic Speech Recognition for Under-Resourced Languages: Application to Vietnamese Language](https://doi.org/10.1109/tasl.2009.2021723) - Bootstraps Vietnamese acoustic models from other languages. `IEEE TASLP 2009`
- [Vietnamese large vocabulary continuous speech recognition](https://doi.org/10.1109/asru.2009.5373424) - Builds the GlobalPhone Vietnamese corpus and system with rapid language adaptation. `ASRU 2009`

### End-to-End and Self-Supervised ASR

- [ViP-VL: Vietnamese Self-supervised Speech Pretraining Model with Vector-Quantization Learning](https://www.isca-archive.org/interspeech_2026/le26b_interspeech.html) - A BEST-RQ-style model pre-trained on 17K hours of Vietnamese for ASR, emotion, and dialect tasks. `Interspeech 2026`
- [How Far Do SSL Speech Models Listen for Tone? Temporal Focus of Tone Representation under Low-Resource Transfer](https://doi.org/10.1109/icassp55912.2026.11463946) - Probes how much tone information self-supervised speech models capture for Burmese, Thai, Lao, and Vietnamese. `ICASSP 2026`
- [Vietnamese Automatic Speech Recognition: A Revisit](https://aclanthology.org/2026.findings-eacl.345/) - A data aggregation and cleaning pipeline for Vietnamese ASR, with the PhoASR model trained on about 3,000 hours. `Findings of EACL 2026`
- [ViSpeechFormer: A phonemic approach for Vietnamese ASR](https://doi.org/10.1016/j.specom.2026.103489) - A phoneme-based Transformer that exploits Vietnamese's transparent grapheme-to-phoneme mapping. `Speech Communication 2026`
- [Optimizing Vietnamese Speech Recognition Models Through Dataset-Level Audio and Speech Characteristics](https://doi.org/10.1145/3797912) - Measures how dataset-level audio factors affect ASR quality. `ACM TALLIP 2026`
- [Beyond Phones: Structured Phonemic Modeling for Vietnamese Automatic Speech Recognition](https://arxiv.org/abs/2605.27874) - Predicts abstract phonemes instead of surface phones so the model stays robust to dialect mergers. `arXiv 2026`
- [VietASR: Achieving Industry-level Vietnamese ASR with 50-hour labeled data and Large-Scale Speech Pretraining](https://www.isca-archive.org/interspeech_2025/zhuo25_interspeech.html) - ASR-biased self-supervised pre-training on 70K hours of unlabeled audio; a 68M-parameter Zipformer beats Whisper large-v3. `Interspeech 2025`
- [Exploring Dynamic Parameters for Vietnamese Gender-Independent ASR](https://arxiv.org/abs/2507.22964) - Combines polar dynamic spectral features with MFCCs, using one of them as an F0 proxy for tone. `CITA 2025`
- [PhoWhisper: Automatic Speech Recognition for Vietnamese](https://arxiv.org/abs/2406.02555) - Whisper fine-tuned on 844 hours of accent-diverse Vietnamese, released in five sizes. `ICLR 2024 Tiny Papers`
- [Automatic Speech Recognition of Vietnamese for a New Large-Scale Corpus](https://doi.org/10.3390/electronics13050977) - Introduces the 100-hour LSVSC corpus with baselines. `Electronics 2024`
- [ViASR: A Novel Benchmark Dataset and Methods for Vietnamese ASR](https://aclanthology.org/2023.paclic-1.38/) - A benchmark dataset with baseline methods. `PACLIC 2023`
- [Efficient Utilization of Large Pre-Trained Models for Low Resource ASR](https://arxiv.org/abs/2210.15445) - wav2vec 2.0 and XLS-R pre-training for low-resource Vietnamese medical telephone speech. `ICASSP 2023 Workshop`
- [A Novel Approach for Vietnamese Speech Recognition Using Conformer](https://doi.org/10.1007/978-981-19-8069-5_53) - Conformer-based end-to-end Vietnamese ASR. `CCIS 2022`
- [An End-to-End Model for Vietnamese Speech Recognition](https://doi.org/10.1109/rivf.2019.8713758) - CTC models with character and toneme label sets. `RIVF 2019`

### Dialects, Code-Switching, and Robustness

- [Phonetic Modeling of Dialectal Variation in Vietnamese Speech](https://arxiv.org/abs/2605.24451) - A dialect-aware phonological framework for ASR. `arXiv 2026`
- [VietSuperSpeech: A Large-Scale Vietnamese Conversational Speech Dataset for ASR Fine-Tuning in Chatbot, Customer Support, and Call Center Applications](https://arxiv.org/abs/2603.01894) - 267 hours of casual conversational speech with pseudo-labels for fine-tuning. `arXiv 2026`
- [Augmentation-Enhanced Whisper for Vietnamese-English Code-Switching Speech Recognition](https://doi.org/10.1109/iscit70453.2026.11695357) - Data augmentation for Whisper on Vietnamese–English code-switched speech. `ISCIT 2026`
- [ViCocktail: Automated Multi-Modal Data Collection for Vietnamese Audio-Visual Speech Recognition](https://www.isca-archive.org/interspeech_2025/nguyen25d_interspeech.html) - The first Vietnamese audio-visual ASR dataset and baseline, aimed at noise robustness. `Interspeech 2025`
- [AdaCS: Adaptive Normalization for Enhanced Code-Switching ASR](https://doi.org/10.1109/icassp49660.2025.10890431) - Bias attention for recognizing foreign terms inside Vietnamese speech. `ICASSP 2025`
- [TSPC: A Two-Stage Phoneme-Centric Architecture for code-switching Vietnamese-English Speech Recognition](https://arxiv.org/abs/2509.05983) - A two-stage phoneme-centric approach to Vietnamese–English code-switching. `arXiv 2025`
- [Whisper based Cross-Lingual Phoneme Recognition between Vietnamese and English](https://arxiv.org/abs/2508.19270) - Builds a bilingual phoneme set for Vietnamese and English. `arXiv 2025`
- [Multi-Dialect Vietnamese: Task, Dataset, Baseline Models and Challenges](https://aclanthology.org/2024.emnlp-main.426/) - Introduces ViMD for dialect identification and ASR. `EMNLP 2024`
- [Decoupling-Enhanced Vietnamese Speech Recognition Accent Adaptation Supervised by Prosodic Domain Information](https://doi.org/10.1109/ijcnn60899.2024.10650455) - Domain-adversarial training to reduce the southern-accent bias of pre-trained models. `IJCNN 2024`
- [Transfer learning methods for low-resource speech accent recognition: A case study on Vietnamese](https://doi.org/10.1016/j.engappai.2024.107895) - Transfers ASR models to Vietnamese accent recognition. `EAAI 2024`
- [Vietnamese ASR for Financial Conversation Data](https://doi.org/10.1007/978-981-97-4985-0_29) - ASR for Vietnamese financial conversations. `LNCS 2024`
- [Enhancing Whisper Model for Vietnamese Specific Domain with Data Blending and LoRA Fine-Tuning](https://doi.org/10.1007/978-981-97-5504-2_18) - Domain adaptation of Whisper with data blending and LoRA. `LNNS 2024`

### Medical Domain

- [ViMedCSS: A Vietnamese Medical Code-Switching Speech Dataset & Benchmark](https://arxiv.org/abs/2602.12911) - 34 hours of medical speech in which every utterance contains English medical terms. `LREC 2026`
- [MultiMed: Multilingual Medical Speech Recognition via Attention Encoder Decoder](https://aclanthology.org/2025.acl-industry.79/) - Medical ASR in five languages, including Vietnamese. `ACL 2025 Industry`
- [VietMed: A Dataset and Benchmark for Automatic Speech Recognition of Vietnamese in the Medical Domain](https://aclanthology.org/2024.lrec-main.1509/) - A labeled and unlabeled Vietnamese medical speech corpus with pre-trained wav2vec 2.0 baselines. `LREC-COLING 2024`
- [Development of Hybrid ASR Systems for Low Resource Medical Domain Conversational Telephone Speech](https://arxiv.org/abs/2210.13397) - Hybrid ASR for German and Vietnamese patient–physician telephone calls. `arXiv 2022`

### Post-Processing and Spoken Language Understanding

- [Towards Efficient Simultaneous Inverse Text Normalization with Pretrained Text-to-Text LM and Read-Tag-Write Policy](https://doi.org/10.21437/interspeech.2026-1060) - Streaming inverse text normalization, evaluated on Vietnamese datasets. `Interspeech 2026`
- [ViSQA: A benchmark dataset and baseline models for Vietnamese spoken question answering](https://doi.org/10.1371/journal.pone.0340771) - A spoken question answering benchmark for Vietnamese. `PLOS ONE 2026`
- [Dynamic Context-Aware Streaming Pretrained Language Model For Inverse Text Normalization](https://doi.org/10.21437/interspeech.2025-1480) - Streaming ITN with a pre-trained language model, evaluated on Vietnamese. `Interspeech 2025`
- [Medical Spoken Named Entity Recognition](https://aclanthology.org/2025.naacl-industry.59/) - VietMed-NER, spoken NER on Vietnamese medical speech with 18 entity types. `NAACL 2025 Industry`
- [VN-SLU: A Vietnamese Spoken Language Understanding Dataset](https://www.isca-archive.org/interspeech_2024/tran24b_interspeech.html) - A spoken intent and slot dataset for smart-home commands. `Interspeech 2024`
- [AdapITN: A Fast, Reliable, and Dynamic Adaptive Inverse Text Normalization](https://doi.org/10.1109/ICASSP49357.2023.10094599) - Neural Vietnamese ITN that uses an external vocabulary to handle phonetized foreign words. `ICASSP 2023`
- [Transformer-Based Joint Learning Approach for Text Normalization in Vietnamese Automatic Speech Recognition Systems](https://doi.org/10.1080/01969722.2022.2145654) - Joint punctuation restoration and spoken-to-written normalization. `Cybernetics & Systems 2022`
- [Vietnamese Capitalization and Punctuation Recovery Models](https://www.isca-archive.org/interspeech_2022/thithuuyen22_interspeech.html) - A public dataset and the JointCapPunc model. `Interspeech 2022`
- [End-to-end named entity recognition for Vietnamese speech](https://doi.org/10.1109/o-cocosda202257103.2022.9997862) - Recognizes named entities directly from Vietnamese speech. `O-COCOSDA 2022`
- [Toward Human-Friendly ASR Systems: Recovering Capitalization and Punctuation for Vietnamese Text](https://doi.org/10.1587/transinf.2020bdp0005) - Restores casing and punctuation in Vietnamese ASR output. `IEICE Trans. 2021`
- [Improving Vietnamese NER from Speech Using Word Capitalization and Punctuation Recovery Models](https://www.isca-archive.org/interspeech_2020/nguyen20d_interspeech.html) - The first Vietnamese spoken NER dataset, with a casing and punctuation recovery pipeline. `Interspeech 2020`
- [Recovering Capitalization for Automatic Speech Recognition of Vietnamese using Transformer and Chunk Merging](https://doi.org/10.1109/kse.2019.8919342) - Transformer-based casing recovery for long ASR transcripts. `KSE 2019`

### VLSP System Papers

- [VLSP 2025 ASR/SER: Vietnamese Speech Recognition and Speech Emotion Recognition Challenge: Technical Analysis and Insights](https://aclanthology.org/2025.vlsp-1.1/) - Overview of the VLSP 2025 ASR and SER challenge. `VLSP 2025`
- [A Comprehensive Pipeline for Vietnamese Speech Recognition and Emotion Recognition](https://aclanthology.org/2025.vlsp-1.4/) - The winning VLSP 2025 system, built on Zipformer RNN-T. `VLSP 2025`
- [Twinkle-ASR: A lightweight and sufficient framework for the ASR shared task at VLSP 2025](https://aclanthology.org/2025.vlsp-1.3/) - A lightweight ASR system for the VLSP 2025 task. `VLSP 2025`
- [VLSP 2021 - ASR Challenge for Vietnamese Automatic Speech Recognition](https://doi.org/10.25073/2588-1086/vnucsce.356) - Overview of the VLSP 2021 ASR task. `VNU JCSCE 2022`
- [Automatic Speech Recognition with Blank Label Re-weighting](https://doi.org/10.25073/2588-1086/vnucsce.321) - An RNN-T system with blank-label re-weighting for noisy, spontaneous speech. `VNU JCSCE 2022`
- [VAIS ASR: Building a conversational speech recognition system using language model combination](https://arxiv.org/abs/1910.05603) - Combines a large written-text LM with a small conversational LM. `VLSP 2019`

## Models

### Vietnamese ASR Models

- [PhoWhisper](https://github.com/VinAIResearch/PhoWhisper) - Whisper fine-tuned on 844 hours of Vietnamese, from tiny (39M) to large (1.55B). [[HF](https://huggingface.co/vinai/PhoWhisper-large)] [[paper](https://arxiv.org/abs/2406.02555)] `BSD-3-Clause, gated`
- [PhoASR-whisper-small](https://huggingface.co/Qualcomm-AI-Research/PhoASR-whisper-small) - whisper-small fine-tuned on about 3,000 hours; outputs punctuation, casing, and word timestamps. [[code](https://github.com/Qualcomm-AI-research/PhoASR)] [[paper](https://aclanthology.org/2026.findings-eacl.345/)] `BSD-3-Clause-Clear + responsible AI license`
- [VietASR](https://github.com/zzasdf/VietASR) - A 68M-parameter Zipformer from ASR-biased self-supervised pre-training on 70K hours. [[HF](https://huggingface.co/zzasdf/viet_iter3_pseudo_label)] [[paper](https://www.isca-archive.org/interspeech_2025/zhuo25_interspeech.html)] `Apache-2.0`
- [ChunkFormer](https://github.com/khanld/chunkformer) - Masked chunking Conformer for long-form audio; Vietnamese [CTC](https://huggingface.co/khanhld/chunkformer-ctc-large-vie) (about 3,000 hours, CC BY-NC 4.0) and [RNN-T](https://huggingface.co/khanhld/chunkformer-rnnt-large-vie) (about 5,000 hours, CC BY 4.0) models. [[paper](https://arxiv.org/abs/2502.14673)] `ICASSP 2025`
- [Zipformer-30M-RNNT-6000h](https://huggingface.co/hynt/Zipformer-30M-RNNT-6000h) - k2 Zipformer transducer trained on about 6,000 hours of public data, with [streaming](https://huggingface.co/hynt/Zipformer-30M-RNNT-Streaming-6000h) and [150M](https://huggingface.co/hynt/ZipFormer-150M-CR-CTC-RNNT-6000h) variants; the same recipe won VLSP 2025. [[paper](https://aclanthology.org/2025.vlsp-1.4/)] `CC BY-NC-ND 4.0`
- [Parakeet-CTC-0.6B-Vietnamese](https://huggingface.co/nvidia/parakeet-ctc-0.6b-Vietnamese) - FastConformer-CTC trained on about 2,000 hours, with Vietnamese–English code-switching support. `NVIDIA Open Model License, gated`
- [wav2vec2-base-vietnamese-250h](https://huggingface.co/nguyenvulebinh/wav2vec2-base-vietnamese-250h) - wav2vec 2.0 pre-trained on 13K hours of Vietnamese YouTube audio and fine-tuned on 250 hours, with a 4-gram LM. VLSP 2020 [base](https://huggingface.co/nguyenvulebinh/wav2vec2-base-vi-vlsp2020) and [large](https://huggingface.co/nguyenvulebinh/wav2vec2-large-vi-vlsp2020) variants are also available. `CC BY-NC 4.0`
- [Moonshine (vi)](https://github.com/moonshine-ai/moonshine) - Tiny monolingual models for edge devices, including [base-vi](https://huggingface.co/moonshine-ai/moonshine-base-vi). [[paper](https://arxiv.org/abs/2509.02523)] `Moonshine Community License (non-commercial)`
- [Gipformer](https://github.com/ggroup-ai-lab/gipformer) - Community Zipformer transducers with a published multi-dataset comparison. `CC BY-NC 4.0`
- [VietNote-Zipformer-78M-Streaming](https://huggingface.co/Kaisye/VietNote-Zipformer-78M-Streaming) - Community streaming model for Vietnamese–English code-switching, with ITN and punctuation. `CC BY-NC-SA 4.0`

### Multilingual Models with Vietnamese

All of these list Vietnamese in their official model card, repo, or paper.

- [Whisper](https://huggingface.co/openai/whisper-large-v3) - large-v3 and [large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo). [[paper](https://arxiv.org/abs/2212.04356)] `Apache-2.0 / MIT`
- [Qwen3-ASR](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) - 1.7B and 0.6B LLM-based ASR models. [[paper](https://arxiv.org/abs/2601.21337)] `Apache-2.0`
- [Omnilingual ASR](https://github.com/facebookresearch/omnilingual-asr) - CTC and LLM-based ASR (300M–7B) for more than 1,600 languages; `vie_Latn` has about 1,025 training hours. `Apache-2.0`
- [Cohere Transcribe 2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) - Supports 14 languages, including Vietnamese. `Apache-2.0`
- [VibeVoice-ASR](https://huggingface.co/microsoft/VibeVoice-ASR) - Long-form ASR in more than 50 languages. [[paper](https://arxiv.org/abs/2601.18184)] `MIT`
- [Nemotron-3.5 ASR Streaming 0.6B](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) - Streaming ASR that lists vi-VN as transcription-ready. `OpenMDW-1.1`
- [Fun-ASR-MLT-Nano](https://huggingface.co/FunAudioLLM/Fun-ASR-MLT-Nano-2512) - A 31-language variant (the non-MLT Fun-ASR-Nano does not include Vietnamese). [[paper](https://arxiv.org/abs/2509.12508)] `Apache-2.0`
- [Dolphin](https://github.com/DataoceanAI/Dolphin) - ASR for Eastern languages, including Vietnamese. [[paper](https://arxiv.org/abs/2503.20212)] `Apache-2.0`
- [OWSM](https://huggingface.co/espnet/owsm_v3.1_ebf) - Open Whisper-style models trained on public data, with a Vietnamese language token. `CC BY 4.0`
- [MMS](https://huggingface.co/facebook/mms-1b-all) - Massively multilingual speech models (`vie`). [[paper](https://arxiv.org/abs/2305.13516)] `CC BY-NC 4.0`
- [SeamlessM4T v2](https://huggingface.co/facebook/seamless-m4t-v2-large) - Speech and text translation and ASR, Vietnamese included. [[paper](https://arxiv.org/abs/2312.05187)] `CC BY-NC 4.0`

Checked and **not** supporting Vietnamese in their official cards: Canary-1b-v2, Parakeet-TDT-0.6B-v3, Voxtral, Kimi-Audio, SenseVoice, FireRedASR, Phi-4-multimodal, and Granite-speech.

## Reported Results

WER (%) as reported in peer-reviewed papers. Numbers from different sources use different text normalization and test-set versions, so **do not compare across tables**.

**[PhoWhisper](https://arxiv.org/abs/2406.02555), Table 2** (CMV = Common Voice 14).

| Model | CMV | VIVOS | VLSP2020 T1 | VLSP2020 T2 |
|---|---:|---:|---:|---:|
| wav2vec2-large-vi-vlsp2020 | 101.41 | 8.61 | 15.18 | 36.75 |
| PhoWhisper-small | 11.08 | 6.33 | 15.93 | 32.96 |
| PhoWhisper-medium | 8.27 | 4.97 | 14.12 | 26.85 |
| PhoWhisper-large | 8.14 | 4.67 | 13.75 | 26.68 |

**[GigaSpeech 2](https://aclanthology.org/2025.acl-long.135/), Table 3, and [VietASR](https://www.isca-archive.org/interspeech_2025/zhuo25_interspeech.html), Table 3.**

| Model | GigaSpeech 2 test | CV17 | FLEURS |
|---|---:|---:|---:|
| MMS L1107 | 46.62 | 43.88 | 55.35 |
| Whisper large-v3 | 17.94 | 13.74 | 8.59 |
| GigaSpeech 2 Zipformer (151.9M) | 12.83 | 14.43 | 11.59 |
| VietASR iter-3 (68M) | 7.68 | 11.46 | 10.96 |

Model cards also report their own comparisons, for example on [ChunkFormer](https://huggingface.co/khanhld/chunkformer-rnnt-large-vie), [Zipformer-6000h](https://huggingface.co/hynt/Zipformer-30M-RNNT-6000h), and [Gipformer](https://github.com/ggroup-ai-lab/gipformer). These are self-reported and not peer-reviewed.

## Toolkits

- [k2 / icefall](https://github.com/k2-fsa/icefall) - Zipformer and transducer training. There is no official Vietnamese recipe, but VietASR, GigaSpeech 2, and several Vietnamese Zipformers are built on it. `Apache-2.0`
- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) - On-device inference, with [pre-trained Vietnamese Zipformer models](https://k2-fsa.github.io/sherpa/onnx/pretrained_models/offline-transducer/zipformer-transducer-models.html) and Moonshine-vi. `Apache-2.0`
- [ESPnet](https://github.com/espnet/espnet) - Includes a `vivos/asr1` recipe (old, 2020) and the OWSM and ML-SUPERB recipes. `Apache-2.0`
- [NeMo](https://github.com/NVIDIA/NeMo) - Training and fine-tuning toolkit behind Parakeet-CTC-0.6B-Vietnamese. `Apache-2.0`
- [GigaSpeech 2 baselines](https://github.com/SpeechColab/GigaSpeech2) - Training recipes and baselines for Vietnamese, Thai, and Indonesian. `Apache-2.0`
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) and [whisper.cpp](https://github.com/ggerganov/whisper.cpp) - Fast Whisper runtimes that can serve converted PhoWhisper checkpoints. `MIT`

## Post-Processing Tools

### Inverse Text Normalization and Text Normalization

- [NeMo-text-processing](https://github.com/NVIDIA/NeMo-text-processing) - WFST-based text normalization and inverse text normalization, with Vietnamese grammars. `Apache-2.0`
- [spoken-norm (AdapITN)](https://github.com/nguyenvulebinh/spoken-norm) - Neural Vietnamese ITN with external vocabulary. [[paper](https://doi.org/10.1109/ICASSP49357.2023.10094599)] `ICASSP 2023`
- [ViTextnormASR](https://github.com/vietbtx/ViTextnormASR) - Joint punctuation and text normalization for Vietnamese ASR output. [[paper](https://doi.org/10.1080/01969722.2022.2145654)] `Apache-2.0`
- [soe-vinorm](https://github.com/vinhdq842/soe-vinorm) - Non-standard word detection and normalization for Vietnamese (written-to-spoken direction). [[paper](https://arxiv.org/abs/2209.02971)] `MIT`
- [Vinorm](https://github.com/v-nhandt21/Vinorm) - Rule-based Vietnamese text normalization (written-to-spoken direction), installable from pip.

### Punctuation, Capitalization, and Correction

- [JointCapPunc](https://github.com/anhtunguyen98/JointCapPunc) - Joint capitalization and punctuation recovery for Vietnamese. [[paper](https://www.isca-archive.org/interspeech_2022/thithuuyen22_interspeech.html)] `Interspeech 2022` `Apache-2.0`
- [vibert-capu](https://huggingface.co/dragonSwing/vibert-capu) - A token classifier that restores casing and punctuation in Vietnamese text, with ASR output as a stated use case. `CC BY-SA 4.0`
- [BARTpho](https://github.com/VinAIResearch/BARTpho) - Vietnamese seq2seq model evaluated on capitalization and punctuation restoration. `MIT`
- [vietnamese-correction-v2](https://huggingface.co/bmd1905/vietnamese-correction-v2) - BARTpho fine-tuned for Vietnamese error correction. `Apache-2.0`

## Evaluation

- [jiwer](https://github.com/jitsi/jiwer) - WER and CER computation. `Apache-2.0`
- **Normalize tone-mark placement before scoring.** "hoà" and "hòa" are both valid spellings, but they count as different words, and Unicode NFC does not merge them: `jiwer.wer("hoà bình", "hòa bình")` is 0.5. A tool such as [underthesea](https://github.com/undertheseanlp/underthesea)'s `text_normalize` maps both to one form.
- **Do not strip diacritics.** Whisper's `BasicTextNormalizer(remove_diacritics=True)` removes every Vietnamese tone (and maps đ → d), which hides most errors. Keep the default `remove_diacritics=False`.
- **State the metric and normalization.** Recent VLSP campaigns use syllable error rate (SyER); some model cards report CER; most papers report WER after lowercasing and removing punctuation. Report the Common Voice version, number handling (digits vs. spoken form), and casing.
- [ML-SUPERB](https://github.com/espnet/espnet/tree/master/egs2/ml_superb) - A multilingual SSL benchmark whose data includes Vietnamese from Common Voice and FLEURS.

## Open Problems

Gaps found while compiling this list. Contributions here are especially welcome.

- **Comparable evaluation:** results across papers and cards use different normalization, Common Voice versions, and VLSP splits, so a shared, versioned evaluation protocol is missing.
- **Children, elderly, and far-field speech:** no public Vietnamese ASR corpus for children (beyond mispronunciation data), elderly speakers, or real microphone arrays.
- **Telephone speech:** IARPA Babel is the only verified real-telephone corpus, and it is behind an LDC license.
- **Open, permissively licensed data:** many large corpora are gated, non-commercial, or re-uploaded without clear provenance.
- **Lectures and meetings:** only VLSP 2021/2022 in-domain data, with no dedicated public lecture corpus.
- **Ethnic minority languages:** no public ASR corpora found for languages such as Tày, Mường, H'Mông, or Khmer as spoken in Vietnam.
- **LLM-based Vietnamese ASR:** many multilingual LLM-ASR models list Vietnamese, but there is little peer-reviewed Vietnamese-specific analysis.

## Related Lists

- [awesome-vietnamese-speech-datasets](https://github.com/lienlt10/awesome-vietnamese-speech-datasets) - A machine-readable catalogue of Vietnamese speech datasets.
- [Vietnamese speech dataset collection](https://huggingface.co/collections/doof-ferb/vietnamese-speech-dataset) - A Hugging Face collection of Vietnamese speech dataset mirrors.
- [fine-tune-whisper-vi](https://github.com/phineas-pta/fine-tune-whisper-vi) - Notebooks and a dataset list for fine-tuning Whisper on Vietnamese.
- [awesome-vietnamese-mt](https://github.com/tuandung222/awesome-vietnamese-mt) - The companion list for Vietnamese machine translation, including speech translation.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
