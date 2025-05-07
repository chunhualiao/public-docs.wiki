## model files

To display the full file paths of models managed by Ollama, you can follow these steps:

1. **Locate the Models Directory:**
   Ollama stores its models in a default directory, which varies depending on your operating system:

   - **Linux:** `/usr/share/ollama/.ollama/models`
   - **macOS:** `~/.ollama/models`
   - **Windows:** `C:\Users\%username%\.ollama\models`

   If you've set the `OLLAMA_MODELS` environment variable to customize the storage location, models will be stored in the directory specified by this variable.

2. **List Model Files:**
   Once you've identified the models directory, you can list the files within it to view the full paths of the stored models. For example, on a Linux or macOS system, you can use the `find` command:

   ```bash
   find /usr/share/ollama/.ollama/models -type f
   ```


   This command will recursively list all files in the models directory, displaying their full paths.

3. **Cross-Reference with `ollama list`:**
   The `ollama list` command provides a list of installed models by name. You can cross-reference this list with the files in the models directory to match model names with their corresponding file paths. Keep in mind that the filenames may include unique identifiers or hashes, so they might not exactly match the model names displayed by `ollama list`.

By following these steps, you can identify the full file paths of the models managed by Ollama on your system. 


## Installation

download manually, then install, restart, pull new models requiring newer version of ollama

```
 wget https://ollama.com/download/ollama-linux-amd64.tgz

 sudo tar -xzf ollama-linux-amd64.tgz -C /usr/bin

Or 
  sudo tar -xzf ollama-linux-amd64.tgz -C /usr/local/bin

 ls -l /usr/bin/ollama

-rwxr-xr-x 1 root root 31811296 Apr  2 19:00 /usr/bin/ollama

there are other lib files must be installed
* still best option is to revise official install.sh file to go through the process!!
* I have a modified version under ~/Download/ollama-install.sh

pkill ollama

nohup ollama serve &

ollama run gemma3:27b-it-q8_0

```

[[Open WebUI]]

https://github.com/open-webui/open-webui
* support pdf uploads
* open-webui serve

ollama-gui works, but does not support file uploads
* also the installation process is compilicated. 



Ollama's dependencies vary across its ecosystem components and installation methods. Based on the available technical documentation:

**Core Dependencies:**
- **Python 3.8+** (required for Python client integrations) [4]
- **HTTPX** (v0.27-0.29) for HTTP client operations [4]
- **Pydantic** (v2.9.0) for data validation [4]
- **CUDA/ROCm** drivers for GPU acceleration (Nvidia GPUs require compute capability ≥5.0) [6]

**Development Tooling:**
- **Poetry** for Python dependency management [2]
- **Testcontainers** (v1.19.1) for Java integration testing [3]
- **Pytest** (+ plugins) for Python testing infrastructure [4]
- **Ruff** (v0.9.x) for Python linting [4]

**System Requirements:**
- **cURL** and **unzip** for Linux installations [2]
- **Chocolatey** for Windows package management [2]
- **Homebrew** for macOS installations [2]
- **Docker** for containerized deployments [6]

**GPU-Specific Requirements:**
| Component | Requirement |
|-----------|-------------|
| NVIDIA GPUs | Compute Capability ≥5.0 |
| AMD GPUs | ROCm-supported hardware |
| Docker Setup | NVIDIA Container Toolkit |

**Language-Specific Clients:**
1. **Python Client:**
   ```python
   pip install ollama  # Installs core + OpenAI integration
   ```

2. **JavaScript Client:**
   ```javascript
   npm install ollama  // Requires Node.js environment
   ```

3. **Java Integration:**
   ```xml
   <dependency>
     <groupId>dev.langchain4j</groupId>
     <artifactId>langchain4j-ollama</artifactId>
     <version>1.0.0-alpha1</version>
   </dependency>
   ```

For GPU-accelerated workloads, Ollama requires proper configuration of environment variables like `OLLAMA_ORIGINS` for CORS and `OLLAMA_MODELS` for custom model storage paths [6]. The system leverages platform-specific package managers (Homebrew, Chocolatey, apt) for simplified installation across operating systems [2].

Citations:
[1] https://github.com/ollama/ollama/actions/runs/9434394084/job/25986648739
[2] https://www.cohorte.co/blog/a-comprehensive-guide-to-ollama
[3] https://docs.langchain4j.dev/integrations/language-models/ollama/
[4] https://github.com/ollama/ollama-python/blob/main/pyproject.toml
[5] https://github.com/ollama/ollama-js/blob/main/package.json
[6] https://www.restack.io/p/ollama-answer-requirements-cat-ai
[7] https://www.npmjs.com/package/ollama?activeTab=dependencies
[8] https://github.com/ollama/ollama-python/actions/runs/8455634379/job/23163581569
[9] https://quickcreator.io/quthor_blog/essential-ollama-hardware-requirements-for-top-performance/
[10] https://github.com/ollama/ollama/actions/runs/9434394084/job/25986648739
[11] https://www.reddit.com/r/ollama/comments/1i8qav7/a_list_of_all_the_top_open_source_chat_ui_for/
[12] https://github.com/ollama/ollama/issues/2418
[13] https://hostadvice.com/blog/ai/how-to-setup-and-use-ollama/
[14] https://github.com/ollama/ollama/blob/main/docs/linux.md
[15] https://www.reddit.com/r/ollama/comments/1d527xg/ollama_prerequisites/
[16] https://dev.to/ajmal_hasan/setting-up-ollama-running-deepseek-r1-locally-for-a-powerful-rag-system-4pd4
[17] https://stackoverflow.com/questions/78486506/ollama-running-with-github-actions/78539440
[18] https://www.gpu-mart.com/blog/run-llms-with-ollama
[19] https://www.hostinger.com/tutorials/how-to-install-ollama
[20] https://github.com/ollama/ollama/blob/main/docs/windows.md
[21] https://github.com/ollama/ollama/blob/main/docs/development.md