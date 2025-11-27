# Consensus Examples (PoW, PoA, PBFT, PoS)

Short, educational Python examples to use in a presentation.

Files:
- consensus_examples.py — contains all four tiny demos and a runnable __main__.

How to run
- Requires Python 3.6+
- Run: `python3 consensus_examples.py`
- Each section prints a minimal demonstration:

  - PoW: mines a nonce meeting a small difficulty (adjust difficulty for demo speed)
  - PoA: shows round-robin proposers from an authority validator list
  - PBFT: simulates a tiny pre-prepare / prepare / commit flow and prints quorum checks
  - PoS: picks proposers proportional to stake; runs 1000 picks to show distribution

Presentation notes / talking points
- PoW: energy-intensive, security via computational cost, used by Bitcoin
- PoA: low-latency, permissioned, relies on identity/trust of validators
- PBFT: classical BFT algorithm for small permissioned networks (fast finality)
- PoS: security via economic stake, energy-efficient, various selection schemes

License: Feel free to fork, adapt, and include these snippets in your slides.
If you want separate files per mechanism, GUI-style runners, or Jupyter notebook versions for slides, I can prepare them.
