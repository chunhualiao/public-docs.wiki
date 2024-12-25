## Basics

agent
* An “intelligent” system that interacts with some “environment”
  * Physical environments: robot, autonomous car, …
  * Digital environments: DQN for Atari, Siri, AlphaGo, …
  * Humans as environments: chatbot

Why LLM Agents?
* Solving real-world tasks typically involves a trial-and-error process
* Leveraging external tools and retrieving from external knowledge expand LLM’s capabilities
* task decomposition: allocation of subtasks to specialized modules

## Challenges

List
* Reasoning and planning: LLM agents tend to make mistakes when performing complex tasks end-to-end
* Embodiment and learning from environment feedback
  * LLM agents are not yet efficient at recovering from mistakes for long-horizon tasks
  * Continuous learning, self-improvement
  * Multimodal understanding, grounding and world models
* safety and privacy: LLMs are susceptible to adversarial attacks, can emit harmful messages and leak private data
* human-agent interaction, ethics: How to effectively control the LLM agent behavior, and design the interaction mode between humans and LLM agents

## Domains
* [[code generation]]: Cursor, Github Copilot, Devin, Replit...
* workflow automation: Microsoft Copilot, Multi-On
* personal assistant: Google Astra, OpenAI GPT-ro
* Robotics: Figure AI, Tesla Optimus
* Education
* Law
* Finance
* Healthcare
* Cybersecurity


https://rdi.berkeley.edu/
<img width="592" alt="Screenshot 2024-12-22 at 8 45 11 PM" src="https://github.com/user-attachments/assets/3f484ba5-136b-487c-9f0d-7e8cd7949c7d" />
* https://llmagents-learning.org/slides/intro.pdf

## Tool Use

Tools could be
* search engines
* calculators
* task specific models
* APIs

Unnatural format requires task/tool-specific fine-tuning

papers
* TALM: Tool Augmented Language Models
* Toolformer: Language Models Can Teach Themselves to Use Tools

## Frameworks: 

prompting techniques

[[Reflexion]]: Language Agents with Verbal Reinforcement Learning, 2023

FireAct: Toward Language Agent Fine-tuning, 2023

[[AutoGen]]: mutil-agent conversation programming // seems popular

Langraph:graph-based control flow

CrewAI: high-level static agent-task workflow 


Several popular frameworks have emerged to help developers create multi-agent solutions using large language models (LLMs). These frameworks enable the creation of sophisticated AI systems that can tackle complex problems through collaboration between multiple specialized agents. Here are some of the most notable options:

## LangChain

LangChain is a widely-used open-source framework for building LLM-powered applications. It offers:

- An extensive library of pre-built components
- Support for multiple LLM providers
- Memory management and context handling capabilities

LangChain is known for its flexibility in designing complex agent behaviors and easy integration with various data sources and external tools[1].

## AutoGen

Developed by Microsoft, AutoGen is a framework for building multi-agent conversational systems. Key features include:

- Support for multi-agent conversations and workflows
- Integration with LLMs and external tools
- Customizable agent roles and behaviors

AutoGen is highly flexible and scalable, making it suitable for both simple chatbots and complex multi-agent applications[1][4].

## CrewAI

CrewAI is an open-source framework designed for multi-agent orchestration. It enables:

- Role-based agent definitions
- Intelligent collaboration between agents
- Integration of custom tools and APIs
- Automated workflow management

CrewAI is particularly well-suited for scenarios requiring intelligent teamwork among agents[10].

## MetaGPT

MetaGPT is an open-source framework that aims to simplify the development of multi-agent systems. It offers:

- A user-friendly interface
- Tools suitable for both beginners and experienced programmers
- Easy integration of multiple agents
- Seamless integration with existing frameworks and LLMs

MetaGPT is ideal for developers looking to quickly experiment with complex agent interactions[7].

## Microsoft Semantic Kernel

While not as prominently mentioned in the search results, Microsoft Semantic Kernel is another framework worth noting. It provides a flexible architecture for integrating AI services and building intelligent applications[1].

These frameworks offer developers powerful tools to create sophisticated multi-agent systems that can collaborate, reason, and solve complex problems across various domains. By leveraging the strengths of multiple specialized agents, these solutions can often outperform single-agent systems in tackling real-world challenges.

Citations:
* [1] https://www.chatbase.co/blog/ai-agent-frameworks
* [2] https://telnyx.com/learn-ai/multi-agent-language-models
* [3] https://smythos.com/artificial-intelligence/multi-agent-systems/multi-agent-systems-frameworks/
* [4] https://www.superannotate.com/blog/multi-agent-llms
* [5] https://www.ijcai.org/proceedings/2024/0890.pdf
* [6] https://www.ema.co/additional-blogs/addition-blogs/understanding-multi-agent-ai-frameworks
* [7] https://www.thesunflowerlab.com/5-frameworks-multi-agent-ai-system/
* [8] https://arxiv.org/abs/2410.22932
* [9] https://arxiv.org/html/2402.16713v2
* [10] https://botpress.com/blog/ai-agent-frameworks
* [11] https://www.ibm.com/think/topics/multiagent-system
* [12] https://aws.amazon.com/blogs/machine-learning/design-multi-agent-orchestration-with-reasoning-using-amazon-bedrock-and-open-source-frameworks/
* [13] https://highpeaksw.com/blog/top-ai-agent-frameworks-to-consider/

## Courses

Large Language Model Agents

https://llmagents-learning.org/f24

## Benchmarks

[[benchmark]]
* [[GAIA]]

## Hackathons

https://rdi.berkeley.edu/llm-agents-hackathon/

## Organizations

https://rdi.berkeley.edu/