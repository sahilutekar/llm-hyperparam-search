# llm-hyperparam-search

RAG Hyperparameter Evaluation Metrics

Faithfulness – Measures if the model’s answer strictly adheres to the retrieved document context. High score = less hallucination.

Answer Relevancy – Checks if the answer addresses the user question meaningfully. High score = on-topic response.

Answer Correctness – Compares the answer with ground truth (GT). High score = factually accurate answer.

Average Score – Simple average of the three metrics, used to rank hyperparameter configurations.

Interpretation:

High faithfulness + relevancy + correctness → robust, reliable RAG system.

Metrics guide selection of optimal temperature, max tokens, and chunk size.
