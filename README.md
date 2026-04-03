# 🧠 ExtractAI  
Python · Unsloth · Ollama · GGUF  

A lightweight, high-performance AI system designed to extract structured product data from raw HTML using fine-tuned LLMs. Built with efficient LoRA training and deployed locally via Ollama, this project focuses on speed, accuracy, and offline usability.

---

## 🌟 Key Features  

**Structured Data Extraction:** Converts messy HTML into clean, usable JSON with high accuracy.  

**Fine-Tuned LLM:** Powered by a customized Phi-3 Mini model trained specifically for extraction tasks.  

**LoRA Optimization:** Uses parameter-efficient fine-tuning for faster training with minimal GPU usage.  

**GGUF Deployment:** Runs locally with ultra-fast inference using GGUF format.  

**Offline Capability:** No internet required after setup — fully local AI system.  

**Lightweight & Fast:** 4-bit quantization ensures low memory usage and high performance.  

---

## 🛠️ Tech Stack  

**Model:** Phi-3 Mini (4-bit quantized)  
**Training:** Unsloth  
**Fine-Tuning:** LoRA (PEFT)  
**Trainer:** TRL (SFTTrainer)  
**Format:** GGUF  
**Runtime:** Ollama  

---

## 🚀 Getting Started  

### Prerequisites  

- Python 3.8+  
- GPU (recommended for training)  
- Ollama installed locally  

---

### ⚙️ Training (Google Colab)  

Install dependencies:

```bash
pip install unsloth trl peft accelerate bitsandbytes

Train and export model:

model.save_pretrained_gguf("gguf_model", tokenizer, quantization_method="q4_k_m")

Download the .gguf file to your local machine.

💻 Local Setup (Ollama)

Create a folder:

MyModel/
 ├── model.gguf
 ├── Modelfile
📄 Modelfile
FROM ./model.gguf

PARAMETER temperature 0.9
PARAMETER top_p 0.9

PARAMETER stop "<|end|>"
PARAMETER stop "<|user|>"

TEMPLATE """<|user|>
{{ .Prompt }}
<|assistant|>
"""

SYSTEM You are a helpful AI Assistant.
▶️ Run the Model
ollama create extractai -f Modelfile
ollama run extractai
💬 Example

Input:

<div class='product'>
<h2>iPad Air</h2>
<span class='price'>$1344</span>
<span class='category'>audio</span>
<span class='brand'>Dell</span>
</div>

Output:

{
  "name": "iPad Air",
  "price": "$1344",
  "category": "audio",
  "brand": "Dell"
}
🧠 System Design & Logic

The system follows an efficient fine-tuning + local inference pipeline:

Data Formatting: Raw dataset is structured into prompt-response format.

Model Training: Phi-3 Mini is fine-tuned using LoRA for task-specific learning.

Optimization: 4-bit quantization reduces memory usage while maintaining performance.

Export: Model is converted into GGUF format for compatibility.

Inference: Ollama loads the model locally and processes user prompts in real-time.

⚠️ Important Notes

Local Execution: Ollama must be run on your system — not supported in Colab.

File Matching: Ensure .gguf filename matches the Modelfile exactly.

Performance: Works best with GPU but can run on CPU with reduced speed.

🛡️ Design Principles

Efficiency First: Minimal compute, maximum performance.

Privacy Focused: Fully offline — no data leaves your system.

Task-Specific Intelligence: Model trained specifically for structured extraction.

📈 Future Roadmap
🌐 Web UI for interactive usage
📱 Android app integration
🔗 REST API using FastAPI
🧠 Multi-format extraction (PDF, images, invoices)
📊 Larger and more diverse training dataset
📄 License

Distributed under the MIT License.

🤝 Contributing

Contributions are welcome!

Fork the project
Create your feature branch (git checkout -b feature/AmazingFeature)
Commit changes (git commit -m 'Add AmazingFeature')
Push to branch (git push origin feature/AmazingFeature)
Open a Pull Request
