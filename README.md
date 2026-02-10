# RAG-based-healthcare-chatapp

<h2>Project Overview</h2>
This is a intelligent Electronic Health Records (EHR) Question & Answer system using Retrieval-Augmented Generation (RAG) in Python. Electronic Health Records contain critical patient information scattered across various documents.


<h2>Setup instructions</h2>
python 3.8
create virtual enviornment
activate env
pip install langchain-community 
pip install streamlit
pip install google-genai
pip install sentence-trancformers
pip install langchain_text_splitters
pip install faiss

<h2>Usage examples</h2>
1. To retrieve information of patient.
2. Follow-up question about patients illenes.
3. LLM should not hallucinate.



<h2>Architecture explanation</h2>
Download EHR dataset -> Load pdf -> convert into chunks -> convert chunks into vector -> store in vector databse(FAISS) -> retrive most relevent context -> build prompt -> load model -> give prompt to LLM.
