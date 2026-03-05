Currently, this repository contains the exact prompt template used for our zero-shot LLM framework, as well as the partition used for the experiments:

* **`prompts/prompt.yaml`**: The complete, highly constrained French-language prompt. This file details the exact instructions provided to the LLMs, including:
    * The conversational expert persona instructions.
    * The definition of satisfaction.
    * The strict numeric mapping rules (float $\in [0,1]$ to affective ranges like severe frustration).
    * Constraints enforcing smooth temporal transitions and forbidding explanatory text.
*  In partitions, the custom split for our experiments.
We provide this prompt to ensure full reproducibility of the LLM generation phase described in the paper's Methodology section.
