# ASR Benchmark for Indian Conversational Telephony Speech

Benchmarking Deepgram, Whisper, IndicConformer, and Sarvam on noisy multilingual Indian conversational speech with a focus on locality entity preservation under telephony conditions.

---

## Problem Statement

Traditional ASR benchmarks optimize for Word Error Rate (WER), but production systems often care more about preserving critical entities such as:
- locality names
- addresses
- candidate locations
- proper nouns

This project investigates:

> Can modern ASR systems reliably preserve Indian locality entities during noisy phone-call conversations?

The benchmark focuses on:
- Hindi-English code-switching
- Kannada support
- telephony degradation
- conversational speech
- entity extraction reliability

---

## Research Questions

1. Which ASR systems best preserve locality entities in Indian conversational speech?
2. How do models degrade under telephony and noisy conditions?
3. How robust are multilingual systems to Hinglish code-switching?
4. What tradeoffs exist between accuracy, latency, deployability, and cost?
5. Is WER sufficient for evaluating entity-heavy speech pipelines?

---

## Models Evaluated

| Model | Type | Category |
|---|---|---|
| Deepgram Nova-2 | API | Multilingual |
| Whisper large-v3 | Open-source | Multilingual |
| IndicConformer (AI4Bharat) | Open-source | Indic-specific |
| Sarvam saarika:v2 | API | India-focused |

---

## Dataset

- 29 self-recorded conversational clips
- 25 Bangalore locality names
- Hindi, Hinglish, Kannada
- Realistic noisy conditions:
  - fan noise
  - street/crowd
  - low-volume speech
  - telephony simulation
  - phone-call recordings

Telephony stress testing used:
- µ-law encoding
- 8kHz resampling
- codec degradation simulation

---

## Evaluation Metrics

| Metric | Purpose |
|---|---|
| WER | Transcription accuracy |
| CER | Character-level accuracy |
| Entity Recall | Locality detected anywhere |
| ELM | Exact locality match |
| EPS | Fuzzy entity preservation |
| Latency | Production viability |
| RTFx | Real-time factor |

---

## Key Finding

> WER and entity preservation were weakly correlated.

Some models produced fluent but geographically incorrect outputs such as:

- "Banashankari" → "Banaras"
- "Koramangala" → "Kerala"
- "BTM Layout" → "Paytm Layout"

This is operationally more dangerous than a blank transcript because incorrect entities silently pass downstream validation.

---

## Project Structure

```bash
asr-benchmark-india/
│
├── data/
├── outputs/
├── notebooks/
├── report/
├── README.md
└── requirements.txt