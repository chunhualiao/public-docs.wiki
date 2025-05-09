[[cline]]

## Specific Prompting

When asking Cline to help with LaTeX papers, use specific prompting techniques: 

For example:
* "Create a LaTeX document structure for a research paper on [topic]"
* "Help me format this equation in LaTeX: [equation]"
* "Generate a BibTeX entry for this paper: [paper details]"


## Custom instructions

The most effective way to tailor Cline for LaTeX papers is by adding custom instructions in the VS Code extension settings:
* Open VS Code
* Click the Cline extension settings dial ⚙️
* Find the "Custom Instructions" field
* Add LaTeX-specific instructions README.md:6-14
* Your custom instructions should include LaTeX best practices, document structure preferences, and citation styles. These instructions will influence all interactions with Cline when working on LaTeX documents.


## project-specific rules


The key differences in Cline's behavior between source code and LaTeX paper repositories are determined by the `.clinerules` file and custom instructions. Let me explain the main differences:



| Category               | Source Code Repo                                                                 | LaTeX Paper Repo                                                                |
|------------------------|----------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **File Operations and Patterns** | - Focuses on code files (`*.py`, `*.cpp`, `*.js`, etc.)<br>- Watches for build artifacts, dependencies (`package.json`, `requirements.txt`)<br>- Handles testing files, configuration files<br>- Manages source code organization (`src/`, `tests/`, etc.) | - Focuses on TeX files (`*.tex`, `*.bib`)<br>- Watches for figure files and bibliography<br>- Handles LaTeX-specific auxiliary files (`.aux`, `.log`, etc.)<br>- Manages paper section organization |
| **Quality Checks**     | - Code style and formatting<br>- Function/class documentation<br>- Error handling<br>- Test coverage<br>- Performance considerations<br>- Security vulnerabilities | - Academic writing style<br>- Citation completeness<br>- Figure/table references<br>- Mathematical notation consistency<br>- Section flow and transitions<br>- Spelling and grammar |
| **Build Process**      | - Compiling/building executables<br>- Running test suites<br>- Package management<br>- Deployment procedures<br>- CI/CD integration | - LaTeX compilation (`pdflatex`/`bibtex`)<br>- Figure generation/inclusion<br>- Bibliography processing<br>- PDF output generation<br>- Spell checking |
| **Tool Usage**         | - Heavy use of terminal commands for building/testing<br>- Code editing and refactoring tools<br>- Version control operations<br>- Dependency management tools | - LaTeX-specific build commands<br>- Figure handling tools<br>- Bibliography management<br>- PDF viewer integration |
| **Content Assistance** | - Code completion<br>- Algorithm implementation<br>- API usage<br>- Design patterns<br>- Performance optimization | - Academic writing style<br>- Technical explanations<br>- Equation formatting<br>- Citation management<br>- Logical flow improvement |


## example .clonerules

```
# LaTeX Paper Writing Guidelines for CompilerGPT-CP3O

## Project Structure
- Main paper file: main.tex
- Bibliography: citations.bib
- Section files: 
  - abstract.tex
  - intro.tex
  - bg.tex
  - compgpt.tex
  - eval.tex
  - relwork.tex
  - conclusion.tex
- Supporting files:
  - defs.tex (definitions and macros)
  - figures/ (directory for figures)

## LaTeX Best Practices
- Use consistent notation throughout the paper
- Maintain proper cross-referencing between sections
- Follow consistent citation style
- Use vector graphics in figures/ when possible
- Keep equations and algorithms properly numbered and referenced

## Writing Style Guidelines
- Focus on compiler design, optimization, and AI/ML integration
- Maintain academic tone appropriate for systems/PL venues
- Use precise technical terminology
- Ensure clear transitions between sections
- Support claims with empirical evidence from evaluation

## Build and Compilation
- Use Makefile for building the paper
- Keep intermediate files clean
- Ensure all figures are properly included
- Verify all citations are present in citations.bib

## Quality Checks
- Verify all citations are used and properly formatted
- Check figure/table references
- Ensure consistent terminology across sections
- Validate mathematical notation consistency
- Check for proper section hierarchy and flow

## File Patterns to Watch
- *.tex files for content
- citations.bib for references
- figures/* for diagrams and plots
- Makefile for build instructions
```

