## MusicComposer

Feed it rules. It writes music.

MusicComposer combines Markov chain melody generation with an evolutionary algorithm to compose original MIDI pieces that actually sound intentional — shaping notes through music theory constraints, then refining them across generations toward consonance and rhythmic coherence.

**What it does:**
- Takes user-defined scales, chord progressions, and rhythm patterns as compositional rules
- Builds a Markov chain melody generator trained on those rules
- Runs a genetic algorithm (selection, crossover, mutation) to evolve melodies toward a fitness score
- Exports finished compositions as playable MIDI files
- Renders a piano roll visualization of the final score

**What is inside:**
- A probabilistic melody engine driven by music theory we encode ourself
- A full genetic algorithm loop with a custom fitness function for musical quality
- A MIDI generation and export pipeline
- A piano roll renderer for score visualization

**Stack:**
- `numpy` — probability matrices and stochastic sampling
- `midiutil` — MIDI file construction and export
- `matplotlib` — piano roll visualization
- `random` — evolutionary randomness and variation