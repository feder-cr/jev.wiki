# llama.cpp and GGUF

The jevos-v4 release ships the model as GGUF files for llama.cpp and similar tools; jev itself runs 8-bit OpenVINO weights and uses llama.cpp only as its tokenizer. These pages explain the pieces for someone deploying a classifier rather than chatting with a model.

- [What is GGUF, for someone deploying a classifier](what-is-gguf)
- [GGUF quantization types explained: Q4_K_M, Q8_0 and others](gguf-quantization-types-explained)
- [GGUF vs safetensors](gguf-vs-safetensors)
- [llama.cpp vs Ollama for a classification service](llama-cpp-vs-ollama-for-classification)
- [llama-cpp-python vs calling llama.cpp through ctypes](llama-cpp-python-vs-ctypes)
- [llama.cpp on Windows without compiling](llama-cpp-on-windows)
- [Running llama.cpp CPU only](llama-cpp-cpu-only)
- [Using llama.cpp prebuilt binaries instead of building](llama-cpp-prebuilt-binaries)
- [Download a GGUF model from Hugging Face](download-a-gguf-model-from-hugging-face)

