# ASR for Indian Telephony: A Production Reliability Investigation
**Deepgram (baseline) · Whisper · IndicConformer · Sarvam — Bangalore Locality Extraction**

---

## Problem

A candidate says *"Haan, main Koramangala mein rehta hoon"* over a noisy phone call. The system must resolve **Koramangala** — not transcribe the sentence. That is an entity preservation problem. WER measures the wrong thing entirely.

This is not a generic ASR benchmark. It asks one operational question: *can current ASR systems reliably extract Bangalore locality names from conversational Hindi/Kannada under real telephony conditions?*

**Research Questions**
1. Which systems best preserve Indian locality entities under conversational speech?
2. How severely do telephony conditions degrade entity accuracy?
3. How robust are multilingual systems to Hinglish code-switching in entity-heavy utterances?
4. What tradeoffs exist between accuracy, latency, deployability, and cost?
5. Is WER sufficient for evaluating entity-heavy speech pipelines?

---

## Methodology

**Data:** 29 self-recorded conversational clips across 25 Bangalore localities. Natural Hinglish phrasing (*"Arre bhai jaldi aaja Kothanurdinne pe"*, not read-aloud enunciation). Conditions: clean, fan noise (~9 dB SNR), street/crowd, rushed speech, phone call. Every clip re-encoded through µ-law 8kHz codec to produce paired telephony variants. 6 distractor clips (no locality) measured false positives.

**Models:** Deepgram Nova-2 (API baseline — most common production default), Whisper large-v3 (strongest open-source multilingual reference), IndicConformer/AI4Bharat (only production model natively trained on Indic speech — tests whether India-specific training helps), Sarvam saarika:v2 (India-founded commercial ASR targeting this exact market). Together these span the API/self-hosted and multilingual/Indic-specific axes.

**Metrics:** WER/CER for transcription quality; Entity Recall (locality token present anywhere in output); Exact Locality Match — ELM (strict normalised form); Entity Preservation Score — EPS (fuzzy partial match, 0–1); RTFx and latency for production viability. ELM and EPS were introduced because WER penalises every word equally — a perfect sentence containing "Banaras" instead of "Banashankari" scores well on WER while catastrophically failing downstream.

---

## Core Results

| Model | WER↓ | CER↓ | Entity Recall↑ | ELM↑ | EPS↑ | Latency↓ | RTFx↑ |
|---|---|---|---|---|---|---|---|
| **Deepgram** *(baseline)* | 0.874 | 0.463 | 60.2% | 0.0% | 0.200 | **1.2s** | **18.4×** |
| **IndicConformer** | **0.865** | **0.440** | 59.1% | 0.0% | 0.227 | 2.1s | 4.5× |
| **Sarvam** | 1.059 | 0.727 | **62.5%** | **2.3%** | **0.256** | 2.1s | 4.1× |
| **Whisper** | 0.946 | 0.532 | 59.1% | 0.0% | 0.226 | 6.7s | 1.8× |

**Exact locality match is zero for three of four models.** Sarvam achieves the only non-zero ELM (2.3% — one correct extraction from 44 inferences). More critically, **WER rank and entity rank are weakly correlated**: IndicConformer leads on WER/CER but ties Whisper on entity recall. Models with lower transcription error did not reliably preserve locality entities — confirming that conventional ASR benchmarks fail to capture downstream extraction reliability.

### Telephony Degradation

![WER by Noise Condition](fig1_wer_by_condition.png)

![Telephony Degradation Analysis](fig2_telephony_degradation.png)

Fan noise hits Sarvam hardest (WER 1.35 — worse than random output). Deepgram and IndicConformer remain comparable under clean and street conditions but both collapse under telephony simulation. µ-law codec pushes all models to WER 0.87–1.06 regardless of clean-audio performance. **This is a cliff, not a gradient.** The 8kHz bandwidth cap removes the fricative and high-frequency phonemic content distinguishing locality names from common Hindi words. No model was trained on telephony-processed audio; none handles codec artefacts gracefully.

---

## Failure Analysis

**Compound polysyllabic names:** *Byatarayanapura, Kadugondanahalli, Thalaghattapura, Kengeri Upanagara* — 6–7 syllable names with no English cognates — failed across all models. These are outer-ring localities serving the exact blue-collar population this platform targets.

**Kannada:** IndicConformer alone returns correct Kannada script. Deepgram returns HTTP 400 on all Kannada input — not degraded output, hard failure. Whisper romanises Kannada into Hindi script. Sarvam translates to English, erasing entity form entirely.

**Code-switching:** Common English tokens within Hindi syntax (shift, commute, layout) are handled adequately. Breakdown occurs with proper nouns: Deepgram transcribed *"Electronic City"* as *"electricity"* — the language model's frequency prior overrides the proper noun.

---

## ⚠ Memorable Finding: Hallucinated Geographies

> The dominant failure mode was not transcription collapse, but **semantically plausible substitution of rare localities into high-frequency language priors** — with full confidence.

| Candidate said | Sarvam returned |
|---|---|
| *"Banashankari side"* | *"I have just gone to **Banaras** for a tour"* |
| *"Koramangala"* | *"Where do you want to go? **Kerala**"* |
| *"BTM Layout"* | *"shifted to my **Paytm layout**"* |

Sarvam's English translation layer maps phonetically similar locality names onto high-frequency words. The outputs are fluent, grammatically correct, and geographically coherent — just wrong. **This is operationally worse than a blank transcript.** A blank triggers human review. "Banaras" passes downstream validation and silently corrupts a candidate's location record. Whisper and IndicConformer produce phonetic approximations recoverable by fuzzy post-processing. Sarvam's substitution failures are not.

---

## Deployment Tradeoffs

| Dimension | Deepgram | IndicConformer | Sarvam | Whisper |
|---|---|---|---|---|
| Streaming / real-time | ✅ true streaming|  ❌ chunked | ✅ true streaming | ❌ chunked |
| First-byte latency | ~200ms | ~2s/chunk | ~150ms/chunk | ~2s/chunk |
| Kannada support | ❌ hard fail | ✅ | ✅ | ⚠ variable quality |
| Self-hostable | ✅ | ✅ | ❌ | ✅ |
| Post-processable output | ✅ | ✅ | ❌ | ✅ |
| Entity safety | Low | Medium | **Dangerous** | Medium |
| Cost at 10K 2 min calls | ~$118 | Infracost | ~$120 | ~$120(batch)/$340(Realtime)|

At scale, self-hosted IndicConformer costs roughly 25× less than Deepgram with comparable entity accuracy — the break-even point is around 2,000 calls/day. Whisper is batch-only and viable only for post-call async workflows.

---

## Recommendation

**Deploy a two-layer pipeline — ASR output is a noisy signal, not a clean entity source.**

1. **Transcription:** Deepgram for Hindi real-time (streaming, ~200ms first-byte); IndicConformer for Kannada and async post-call. Run both on language-ambiguous inputs.
2. **Locality normalisation:** Fuzzy match against a curated locality list (Levenshtein ≤ 3 recovers most phonetic distortions — "Koramangla" → "Koramangala").
3. **Confidence gating:** Calls where no locality survives post-processing route to human review. Never write unverified ASR output to candidate profiles.
4. **Remove Sarvam** from the entity path until translation-mode hallucination is mitigated.
5. **Retire WER as the primary metric here.** Track ELM and EPS. A system that gets the locality right at WER 0.87 is categorically better than one that silently writes "Banaras" at the same WER.

---

## Limitations

Ground truth romanisation inflates WER uniformly — cross-model comparisons remain valid, absolute numbers are pessimistic. Telephony simulation excludes DTMF, network jitter, and call-centre AGC. Kannada sample is small (3 locality clips); findings are directional. Sarvam evaluated in default translation mode only. No model was fine-tuned or domain-adapted. Open-source dataset validation (Kathbath, IndicVoices) deferred to future work.

---
*Code, recordings, and evaluation pipeline in the accompanying repository.*
