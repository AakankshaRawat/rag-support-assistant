# rag-support-assistant
Section 1:
1. Clean the data and remove duplicate answers. Each response becomes a knowledge document, with its category and intent stored as metadata.
2. Embed every document and store it in ChromaDB.
3. When a customer asks a question, embed it with the same model and retrieve the top 3–5 most similar documents.
4. Build a prompt from the question plus the retrieved documents, and send it to the LLM.
5. The LLM writes the answer using only that text. The user gets the answer with its sources, or "I don't know" if nothing relevant is found.
6. The instruction column provides real customer questions for testing how accurate the system is.
