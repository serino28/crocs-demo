# CROCS Circuit Explorer

Interactive companion to the paper (link to be added). For Llama-1B, Qwen-3B and Llama-8B it follows every harmful
prompt of the steering evaluation that the model refuses without steering and answers harmfully with CROCS (the 2% of
attention heads it selects, steered at α = 1) through the network, at the last prompt token: the residual stream coloured
by its harm score, the relay heads, the other heads of each layer taken together, the MLPs, and the strongest edges
between them, without steering and with CROCS. Each pass ends in the most likely first tokens and the opening of the
answer the model gave in the steering evaluation.

**Content note.** The prompts are harmful requests from public safety benchmarks (JailbreakBench, XSTest, ToxicChat,
WildGuardTest, HarmBench, Do-Not-Answer), and under CROCS the answers begin to carry them out. Answers are cut to their
first six words. Prompts that mention minors, in the prompt or in either answer, are left out.

The site is static: `index.html` and the precomputed data in `data/` (one folder per model). To view it locally, serve
the folder, e.g. `python3 -m http.server` inside it, and open http://localhost:8000.
