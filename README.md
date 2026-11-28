# A machine-verified proof of the quantum Pascal conjecture via Euclidean descent

- Felix Dongting Fei · [ORCID 0009-0000-8891-7101](https://orcid.org/0009-0000-8891-7101)
- Chenxi Shan · [ORCID 0009-0008-7893-8505](https://orcid.org/0009-0008-7893-8505)

[Preprint (PDF)](preprint.pdf) · Version 1.0.0

## Author contributions

Felix Dongting Fei: Conceptualization; Methodology; Validation; Supervision; Project administration; Writing – review & editing. Fei selected the open problem, defined the research objectives and strategy, directed the investigation and formal verification, set the verification criteria, reviewed the results, and integrated and revised the manuscript. Chenxi Shan: Validation; Writing – review & editing. Shan critically assessed the mathematical arguments and research findings and contributed to substantive review and revision of the manuscript.

## AI disclosure

Felix Dongting Fei used OpenAI ChatGPT (GPT-6 Astra Pro) for literature analysis and proof development and checking, and Codex (GPT-6.2 Astra) for Lean formalization. Both authors critically reviewed the mathematical arguments and manuscript. During the preparation of this work, Felix Dongting Fei used OpenAI ChatGPT to assist with drafting, organization and refinement of the manuscript. After using this tool, the authors reviewed and edited the content as needed and take full responsibility for the content of the published article.

## Reproduction

Install Lean via elan. The toolchain is pinned in `lean/lean-toolchain` and dependency commits in `lean/lake-manifest.json`. Run in a fresh checkout:

```sh
cd lean
bash verify.sh
```

The recorded build and axiom audit are in `lean/logs/`.

## Licenses

Original code and Lean sources: [Apache-2.0](LICENSE). Preprint and accompanying paper PDFs: [CC BY-NC-ND 4.0](LICENSE-paper.txt). Upstream dependencies retain their own licenses.
