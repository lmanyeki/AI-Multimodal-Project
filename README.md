# AI Multimodal Agent

A simple multimodal AI agent that can handle:
- **Text Q&A**  
- **Wikipedia lookups**  
- **Image generation with Stable Diffusion**  
- **YouTube video retrieval**  
- **Interactive Gradio interface**

---

## 🔧 Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/lmanyeki/AI-Multimodal-Project.git
   cd AI-Multimodal-Project
   ```
2. **Create and activate a virtual environment**
   
   python -m venv venv  
   source venv/bin/activate   
   
   On Windows: venv\Scripts\activate

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
4. **Configuration**

   Create a .env file in the project root with your keys (never commit these):

   HF_TOKEN=your_huggingface_token
5. **Usage**

   Run the notebook in Jupyter or VS Code:

   `jupyter notebook AI_agent_multimodal.ipynb`


   Or launch the Gradio interface (if included in the notebook):

   `python app.py`