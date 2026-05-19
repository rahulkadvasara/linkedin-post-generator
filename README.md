# genai-post-generator

This AI-powered tool helps LinkedIn influencers generate new posts in their **own writing style** using past content as reference. Powered by large language models (LLMs), it enables consistent content creation tailored to tone, topics, and post length.

Let’s say **Rahul** is a LinkedIn influencer. He can upload his previous posts to this tool. It will analyze his post patterns, extract key topics, and help him generate new posts by selecting topic, length, and language. The generated content closely mimics his personal style.

## 🔧 Technical Architecture

**Stage 1** – Analyze & Extract:  
- Input past LinkedIn posts.  
- Extract metadata like **topic**, **tone/language**, and **length**.

**Stage 2** – AI-Powered Post Generation:  
- Select your desired topic, tone, and length.  
- The tool uses **few-shot learning** with previous posts to guide the LLM and generate personalized content.

## 🚀 Set-up Instructions

1. **API Key**:  
   - Get your `GROQ_API_KEY` from [Groq Console](https://console.groq.com/keys).
   - Create a `.env` file and add:  
     ```
     GROQ_API_KEY=your_api_key_here
     ```

2. **Install dependencies**:  
   ```bash
   pip install -r requirements.txt

3. Run the streamlit app:
   ```bash
   streamlit run main.py
   ```

