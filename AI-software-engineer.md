common challenges , remember issues related to [[CompilerGPT]]. also key steps in software engineering
* understanding complex and evolving software requirements for a domain: must be an iterative process, with domain knowledge
* designing correct and efficient algorithms
* understanding hardware to write codes implementing the algorithms
* handling edge cases as the work progress
* able to debug problems and correct errors
* collaborate and communicate with stakeholders: customers, product managers, QA, sales, finance??
* large code bases vs limited context window sizes of LLMs
* may need accompanying program analyses besides text form codes: AST, CFG, data-flow analysis, domain knowledge, etc. 
* halluciations of LLMs: incorrect outputs
* complex and varying testing processes
* randomness of LLMs for output patches/changes
* adding new reproducers or regression tests
* high costs: lots of tokens consumed when providing history and running using many iterations. 
* sensitive to the choices of prompts, LLMs used, temperatures, examples in context, etc. 
* interacting with a wide range of different entities in the development ecosystems: terminals, web browsers, build systems, continuous integration systems, github issue trackers, wiki, word docs, compilers, debuggers, etc. 

[[AutoCodeRover]]

https://arxiv.org/pdf/2411.01114

![Screenshot 2024-12-30 at 9 15 04 AM](https://github.com/user-attachments/assets/20372162-1893-447f-8b62-d74ab7e15a48)


OpenDevin：https://github.com/OpenDevin/OpenDevin

[[SWE-Bench]]

3 月 13 日，微软提交了一篇关于全自动软件开发框架的论文AutoDev，还介绍了多智能体协同（Multi-Agent）的概念。
* https://arxiv.org/pdf/2403.08299.pdf

AutoCoder 是国人祝威廉团队在 3 月 18 日首次发布的命令行版 Devin。
* https://github.com/allwefantasy/auto-coder

Devika 是一个富有主动性的AI软件工程师，依托于Claude 3能够理解人类的高级指令，把这些指令分解成具体步骤，搜集所需的信息，并据此编写代码来完成既定目标。
* https://github.com/stitionai/devika

4月3日，普林斯顿大学的NLP团队开发了一个开源AI程序员SWE-agent，它利用GPT-4模型在GitHub存储库中自动解决问题。
* https://github.com/princeton-nlp/SWE-agent
