## MODEL ARCHITECTURE AND KEY COMPONENTS

![Model flowchart](https://github.com/abhi9160/image_caption/assets/115026164/f3bf935c-5895-4a3c-97eb-4aaac4a07d5e)

* Retrieval-Augmented Generation(RAG) - RAG is a method that combines the capabilities of retrieval-based models and generative models to produce high-quality text. It retrieves relevant documents or passages from a large dataset and then uses these documents as context to generate a response or completion.

* LLM - A Large Language Model is a type of artificial intelligence model, typically based on deep learning architectures like transformers, that is trained on massive amounts of text data. These models can understand, generate, and manipulate human language with a high degree of fluency and accuracy. 

* vectorDB - A vector database is a type of database designed to store and retrieve high-dimensional vectors efficiently. These vectors usually represent data such as text embeddings, which are used in various machine learning and natural language processing tasks.
some steps taken before storing documents in vectorDB - 
  * data preprocessing - All documents, regardless of their original format (PDF, HTML, CSV, etc.), are converted into a suitable format to make possible the creation of vector embeddings.
  * chunking - Chunking is the process of dividing a large text or dataset into smaller, more manageable pieces, or chunks. In the context of RAG and vector databases, chunking helps in creating smaller segments of text that can be individually processed, embedded, and retrieved.
  * Embedding model - An embedding model converts data (such as words, sentences, or documents) into numerical vectors in a continuous vector space. These vectors capture the semantic meaning of the data and are used in various tasks.

* Retriever - A retriever is a component in information retrieval systems that searches through a database or corpus to find and return the most relevant documents or passages based on a given query. In RAG, the retriever finds relevant text chunks to aid the generation process.

* Reranker - A reranker is a model or algorithm used to reorder the results retrieved by the retriever. It is a type of model that, given a query and document pair, will output a similarity score. We use this score to reorder the documents by relevance to our query.

* evaluation metrics for RAG - The RAG triad that is used to evaluate RAG are: context relevance, groundedness and answer relevance. If RAG model scores high on all of them, we can confidently assert that it is free from hallucination. 
  * Context Relevance: The first step in any Retrieval-Augmented Generation (RAG) application is retrieval. To ensure the quality of this retrieval, it's important to verify that each retrieved piece of context is relevant to the input query. This is essential because the LLM will use this context to generate an answer, and any irrelevant information could lead to inaccuracies or "hallucinations" in the response.
  * Groundedness: After retrieving the context, the LLM generates an answer. However, LLMs can sometimes fabricate information that seems plausible but is incorrect. To address this, we break down the response into individual claims and search for evidence supporting each claim within the retrieved context. Groundedness assesses how well the LLM's claims can be traced back to the source text.
  * Answer Relevance: The final response must effectively answer the original question. We confirm this by evaluating how relevant the response is to the user's input, ensuring it remains helpful and on-topic.

## FUNCTIONALITIES
* If there is any spelling mistake in the user input then model will first correct it. 
* If user inputs anything unrelated to GE CT system, model will be able to identify it and tell the user to be on topic.
* If documents have no information related to the error message provided by the user, model will tell that it has no information on the error message instead fabricating the answer.
* If documents contain potential causes and recommended actions for the error message entered in the user input, then the model will output exactly all the potential causes and recommended actions. 
* If documents do not have the potential causes and recommended actions for the provided user error message but have some related information on it, then model will provide that in the output.
* If user ask any question related to GE CT machine, then model will provide the answer based on the content from the documents.

## LIMITATIONS
* sometimes the spell corrector may try to correct a word(GE CT specific word) that is already correct. 
* 
