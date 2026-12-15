

# RAG System

A RAG (Retrieval-Augmented Generation) is a technique where a language model retrieve an external data before generating an answer instead relying only on its training data. The RAG searches a knowledge source (like a database or document collection) to produce more accurate, grounded, and updated responses. The RAG techinique acts improving the response retrievel to external provided data.

RAG combines **retrieval** (fetching external data) and **generation** (creating responses) to build smarter and more factual AI systems. For example, it can use a vector database feed with a business data to reply based on this business data.

## Key Components in RAG

1. **Embeding model**  
   - Is a model that uses external resource documents (text, PDFs, databases) to be splited into small chunks, chunking (like paragraphs in a text), and transformed into embeddings (numerical vectors).  
   - When using large files, first load the documents using appropriate document loaders and then use text splitters to automatically generate meaningful chunks.
   - These embeddings are stored in a vectorial database (PineCone, QDrant, Vespa, Chroma and so on) with metadata and links to the original content.

2. **Retrieval**  
   - When a user asks something, the query is converted into an embedding.  
   - The system retrieves the most similar embeddings (relevant texts) from the vector database.

3. **Augmentation / Prompt Construction**  
   - The retrieved data is added to the model’s prompt or context window.  
   - This gives the model the extra knowledge it needs to answer more precisely.

4. **Generation**  
   - The LLM processes the combined prompt (user query + retrieved context).  
   - The final answer is more factual, context-aware, and source-grounded.

5. **Source Attribution (optional)**  
   - The model or system can return the sources of the retrieved information, increasing transparency and reliability.
  
6. **Chunk**
   - Chunking is the process of breaking down large documents into smaller, manageable pieces (chunks) to facilitate embedding and retrieval.
  
7. **Text Splitter**
   - The process of dividing large text documents into smaller, meaningful chunks to facilitate embedding and retrieval. It's generally done by a text splitter tool or library like for example LangChain's `TextSplitter`.
  
8. **Embedding**
   - The process of converting chunks into numerical vectors (embeddings) that capture semantic meaning.
  
9. **Vector Database**
   - The chunks are stored in a vector database along with their embeddings and metadata.
   - This allows for efficient similarity search when retrieving relevant information for a user query.

## RAG Ingestion Flow

Knowledge Sources → Document Loaders → Text Splitters → Chunks → Embeddings → Vector Store

| Step	Component	Responsibility |
|------|-----------|------------------|
| 1	| Knowledge Sources	| Provide raw knowledge from PDFs, Markdown files, websites or databases. |
| 2	| Document Loaders	| Load and convert content into Document instances containing pageContent and metadata. |
| 3	| Text Splitters	| Divide large documents into smaller, meaningful segments. |
| 4	| Chunks	| Represent individual units of knowledge with their corresponding metadata. |
| 5	| Embedding Model	| Convert each chunk's content into a numerical vector representing its semantic meaning. |
| 6	| Vector Store	| Store embeddings, text content and metadata for subsequent similarity searches. |

## RAG Usage
The RAG usage in practice is basically based on the flow below:
1. Source data is split into chunks. An embedding model converts each chunk into a numeric vector (embedding). The vector database stores the embeddings alongside their original chunks and metadata, or references to them.
2. The user asks a question.
3. An embedding model converts the question into a numeric vector.
4. The vector database retrieves the most similar vectors and their corresponding text chunks.
5. The original question and retrieved text chunks are sent to the LLM as context.
6. The LLM generates a natural-language response.
The vector database typically stores both chunks and embeddings.

The LLM doesn't need to generate a new embedding to answer the user. It generates text using the retrieved context.

## Most used Rag usecases

- Document retrieval and question answering
- Knowledge base augmentation
- Customer support automation
- Personalized content recommendation
- Semantic search across large datasets

### RAG usage examples by industry

- Healthcare: Medical document retrieval, patient support, and clinical decision support.
- Finance: Financial document analysis, customer support, and fraud detection.
- E-commerce: Personalized product recommendations, customer support, and inventory management.
- Legal: Legal document search, case law retrieval, and contract analysis.
- Education: Personalized learning, content recommendation, and academic research assistance.

## Deploying RAG systems to production to be consumed as API using Python

1. Create your RAG through Jupyter Notebook using .ipynb files.
2. Activate the venv running the command `source /your_machine_venv_path/.venv/bin/activate`
3. Navigate to the file folder, and convert your .ipynb files to .py files using the command `python3 -m jupyter nbconvert --to python --no-prompt my_file.ipynb `
4. Adjust the generated .py files code to work only with functions, generaly a single .py file is generated, so at end of this file, create a funcion to call AWS Lambda to execute your script in the cloud. If there is some environemnt variable, read it from os.envinron, do not pass it hardcoded.
5. Create a .installers.py file to tell Docker wich libraries your project depends on. Pay attention on replacing all "_" for "-" because the environment differences.
6. Create .Dockerfile containing the instructions to generate your application image.
7. Build the Docker image for linux/x86_64 platform using the command `docker build --platform linux/x86_64 -t myimage .`.
8. Install the AWS CLI, log into your AWS account, access the IAM resource, select your user, click on `Security credentials`, click on `Crete access key`, generate a new new access key for command line.
9. Run the command `aws configure`, provide the access key, and secret key generated from step 9, provide a ragion name ex `us-east-1` to configure the AWS CLI locally.
10. Create the ECR on AWS accessing the resource ` ECR - Elastic Container Register`, create a new repository providing a name for it. The repository will be created with no images.
11. Click on `View push commands` to see the Docker image push commands instructions. Pay attention to build the image, tag it, and push it using the same image name.
12. Push your image to AWS ECR (AWS Elastic Container).
13. Search for Lambada on AWS, create a new Lambda function selecting the the uploaded image. Pay attention to use the same architecture used to build the image (x86_64), define the execution time to 10 minutes, and add the environment variables need to execute the Lambda function.
14. Test the lambda function calling it passing the same param as defined on Python code on event.get("yourEvent").
15. After tested the lambda function, adjust the lambda function in the Python code to read events from body instead of event.get. 
16. Test calling the Lambda function from the AWS provided endpoint using Curl or a REST client.


## General tips 
- At building RAG's systems manually, defined chunk overlap of 20, and chunk size of 4000 tokens for paragraphs and 1500 to FAQ's.
- Chunk sizes, chunk overlay and top keys must vary according the kind of document are you analysing. How shorter is your chunk size, how many top keys (relevant chunks) you will need.
- Pay attention to not provide documents that contains information that is not correct in real life beucase the RAG system will considerate the document content over real life.
- Computers in general always works better with numbers because it's more easy to convert in bits. So the embeding models transform the piece of data in a bunch of numeric vetctors and send it to vectorial database.
- At building Rag Systems, configure the chunk_sizes, chunk_overlaps, and top_keys according to the content you are working on. Pay attenttion to not use chunk_sizes too small, and it getting in the way to highlight top_keys. The more small are chunk_sizes, more top_keys you will need to consider as relevant for your answer. Test these values according the document you are working.
- Always work with Parent RAG architecture instead of Base RAG splitting the chunks in large chunks (parent chunks) and then splitting them into smaller chunks (children chunks) to finally retrieve it to solve the precision/context correlation problem at building RAGs.
- At working with Parent RAG, defined at least 10 known chunks to create a solid ranking for wich response is the more appropriated.

---

#ai #database #concepts

**Related:** [[introduction_to_ai]] | [[prompt_engineering]] | [[chatbots]]
