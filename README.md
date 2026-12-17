# PDPL-Shield


A fine-tuned Arabic detector of Saudi personal data, for AI-bound text

**Deep Learning Mini-Project – Level 3 (Fine-tuned model)**  
Najran University  
Author: Maryam Fagbo

Colab notebook (with outputs and screenshots):  
https://colab.research.google.com/drive/1_M-njJGqlFCKzNenXyVe_JIxc8zUb2f8?usp=sharing

---

## Why I built this

During the Deep Learning Workshop at Najran University we moved from the basics of neural networks to CNNs and transfer learning, then to RNNs and LSTMs, and finally to transformers and fine-tuning pretrained models from Hugging Face. I already had a background in machine learning, and the privacy and cybersecurity angle has always interested me. 

I kept noticing the same practical problem: employees and students paste customer messages or internal notes straight into AI tools. In a Saudi context those messages often contain full names, national ID or Iqama numbers, mobile numbers, IBANs and email addresses. All of these are personal data under the Personal Data Protection Law (PDPL). Once the text leaves the organisation the risk is real.

So I decided to build a small filter that runs *before* the text is sent. The idea is simple: the model reads the Arabic sentence, marks the personal entities it finds, and returns a redacted version that is safer to paste into an AI tool. The project is Level 3 because I did not just wrap a ready pipeline — I fine-tuned a model on my own data and added a verification layer on top.

---

## What I actually did

**Data.** Everything is synthetic. I wrote a generator that builds Arabic sentences from templates. First names and family names are split into three completely disjoint pools (train / validation / test) so the test set never contains a name the model has seen. National IDs and IBANs are constructed so that they pass the real checksums. I also generated hard negatives — numbers that look like IDs but fail the check — so the system learns not to flag every long digit sequence.

**Model.** I started from `aubmindlab/bert-base-arabertv02` (AraBERTv02), a BERT-base model pretrained on Arabic text. I added a token-classification head with eleven labels (O plus B- and I- tags for five entity types: PERSON, NATIONAL_ID, PHONE, IBAN, EMAIL) and continued training it on the synthetic data. This is the same overall recipe we practised in the workshop, only with token labels instead of sentence labels.

**Checksum layer.** After the model proposes spans, a second layer validates the numbers:
- Saudi national ID / Iqama: 10 digits, starts with 1 or 2, Luhn-style check
- IBAN: SA + 22 digits, ISO mod-97 check
- Phone and email: format checks (including Arabic-Indic digits)

Any candidate that fails is dropped. The regex baseline is already strong on clean, well-formatted numbers. The real contribution of the fine-tuned model is on names and on numbers written in unusual ways.

**Baselines and evaluation.** I compared four systems on the same held-out test set:
- A: regex + simple name heuristic
- A+: the same plus the checksum layer
- B: pretrained CAMeL Arabic NER (person names only)
- C / D: my fine-tuned model alone, then with the checksum layer

I also wrote twelve sentences in my own style (Gulf dialect, mixed spacing, Arabic-Indic digits, the letter “و” attached to names) and evaluated the system on them by hand. At least three cases failed or were weak — which is exactly what the project brief asked for.

**Interface.** A small Gradio app takes the raw text, shows the detected entities, returns the redacted version, and notes any spans the checksum rejected.

---

## What I learned

The regex was already excellent on clean phone numbers, IBANs and emails. The fine-tuned model’s real gain appeared on names. Informal writing and the Arabic conjunction “و” still cause problems; two names joined without a space are often merged or partially missed. An invalid ID number is correctly rejected by the checksum, yet it remains personal data in practice — so the system under-reports some real risk.

The largest limitation is the gap between synthetic data and messy real text. The model looks very strong on the generated test set and weaker on sentences I write myself. I did not hide this; it is the most honest finding of the project.

Everything ran on free Colab (T4 GPU). No paid API, no credit card, no real personal data at any stage. The app is a helper, not a compliance guarantee.

This project grew directly out of the workshop material and out of a problem I care about in the privacy and security space.
