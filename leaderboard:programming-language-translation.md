Cross-programming language translation leaderboards are frameworks used to compare the performance of models designed to translate code from one programming language to another. These leaderboards typically evaluate models based on various metrics, including translation accuracy, execution correctness, and the ability to handle complex code structures[5][8].

## Notable Benchmarks and Leaderboards

1. CodeTransOcean: A comprehensive multilingual benchmark covering 45 programming languages, including popular and niche ones. It consists of three datasets:
   - MultilingualTrans: For translations between multiple popular languages
   - NicheTrans: For translating between niche and popular languages
   - LLMTrans: For evaluating code executability[1][2]

2. AdvBench: Designed to evaluate TransCoder, focusing on Java, C++, and Python translations. It uses metrics like BLEU, Exact Match, and Code Execution Accuracy[3].

3. CodeNet: A vast dataset containing 14 million code samples across 50 programming languages, providing a comprehensive foundation for evaluating translation models[3].

4. CodeXGLUE: Evaluates various programming tasks, including code translation, with execution-based metrics to ensure functional correctness[3].

5. RustRepoTrans: The first benchmark to include repository-level dependencies for Rust code translation, addressing limitations of function-level datasets[3].

6. RepoTransBench: Features 100 repositories with automated test suites to evaluate translation quality at the repository level[3].

7. ClassEval-T: A class-level code translation benchmark for Python, C++, and Java, with high-coverage test suites. It evaluates translation correctness and the ability to handle dependencies and library invocations[5].

These benchmarks and leaderboards help researchers and developers assess the effectiveness of code translation models, identify areas for improvement, and track progress in the field of cross-language code translation.

Citations:
* [1] https://aclanthology.org/2023.findings-emnlp.337.pdf
* [2] https://openreview.net/forum?id=hv3VpXDIh8
* [3] https://arxiv.org/html/2501.16050v1
* [4] https://www.reddit.com/r/LocalLLaMA/comments/18kf5pb/translation_model_leaderboard/
* [5] https://arxiv.org/html/2411.06145v1
* [6] https://www.acorn.io/resources/learning-center/best-llm/
* [7] https://dl.acm.org/doi/10.1145/3093334.2989232
* [8] https://www.shakudo.io/blog/demystifying-llm-leaderboards-what-you-need-to-know