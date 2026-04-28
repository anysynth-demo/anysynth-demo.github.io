# Project Overview: AnySynth (Zero-Shot Instrument Cloning)

## 1. Core Mission
**AnySynth** is a novel neural synthesizer designed for **zero-shot instrument cloning**. Given an arbitrary Target MIDI sequence and a short Reference Audio and Reference MIDI pair, AnySynth renders the target sequence using the exact acoustic identity of the unseen reference instrument.

## 2. The Problem with Existing Methods
Current state-of-the-art models, such as Control-Transfer-Diffusion and TokenSynth, rely on pre-trained semantic encoders like CLAP or MuLan to extract a fixed-length timbre embedding from the reference audio. 

**The Bottleneck:** This compression inherently discards fine-grained, low-level acoustic details, including short transients, vibrato, and room acoustics, which are essential for high-fidelity timbre reconstruction.

---

## 3. Our Solution: AnySynth Architecture
AnySynth fundamentally bypasses the embedding bottleneck by reformulating the task as an **In-Context Learning (ICL) audio generation problem**.

* **Embedding-Free Flow Matching:** Instead of compressing the reference, AnySynth feeds the uncompressed reference mel spectrogram directly as an in-context prefix.
* **Diffusion Transformer (DiT) Backbone:** Using a DiT, the model's self-attention mechanism dynamically interacts with the raw continuous features of the reference prompt, retrieving acoustic details without information loss. The reference MIDI acts as a structural map teaching the model where each acoustic cue belongs.

---

## 4. Key Technical Innovations

### Asymmetric Hierarchical CFG
Standard classifier-free guidance (CFG) symmetrically combines multiple conditions, which causes gradient conflicts for tightly entangled attributes like pitch and timbre. AnySynth introduces **Asymmetric Hierarchical CFG**:
* It explicitly formulates a semantic-then-acoustic hierarchy.
* It uses the Target MIDI as the primary structural semantic anchor, and the Reference Prompt as a conditional acoustic refinement.
* This prevents interference between melody adherence and timbre fidelity.

### Prompt-Length Scaling
Because AnySynth uses in-context learning, it exhibits a unique property absent in traditional embedding-based systems: **Prompt-Length Scaling**.
* As the reference prompt grows from 3 seconds to 15 seconds, AnySynth steadily improves in both timbre fidelity and note accuracy.
* Baseline models fail to benefit from longer contexts and show stagnant or degrading performance.

---

## 5. Performance Highlights
Experiments conducted across four datasets (NSynth, Slakh, MAESTRO, GuitarSet) demonstrate that AnySynth achieves state-of-the-art results:
* **Ranks 1st** in MERT (timbre fidelity and melodic accuracy), PANNs (timbre consistency), and Onset F1 (structural accuracy).
* Successfully recovers fine spectral transients and vibrato while baselines either blur the spectrogram or deviate from the target melody.

---

## 6. Guidance for Demo Page Construction
When designing the interactive demo page for AnySynth, please ensure the UI highlights the following capabilities:

* **Input Pairings:** The interface must clearly show that generation requires three inputs: a Target MIDI, a Reference Audio, and an aligned Reference MIDI.
* **Prompt-Length Scaling Showcase:** Include a feature or section demonstrating how the output quality improves when providing 3s, 8s, and 15s reference prompts. 
* **Baseline Comparisons:** Provide comparison sections featuring AnySynth against TokenSynth and CTD to visually and audibly demonstrate the preservation of high-frequency transients and melody adherence.