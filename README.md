# Multimodal-AI-Research-Assistant
An AI-powered research assistant that processes and retrieves information from multiple data formats, including PDF documents, images, audio recordings, and videos.
The project combines multimodal AI, vector embeddings, semantic search, and Large Language Models to help users explore research materials, understand visual content, transcribe audio, summarise videos, and ask questions across different sources.

Built with Python, Google Gemini, Sentence Transformers, CLIP, PyTorch, OpenCV, and Gradio.

---

## 1. Project Overview

Research materials often exist in different formats. Academic papers are stored as PDFs, diagrams and charts as images, discussions as audio recordings, and demonstrations or observations as videos.

Working with these materials separately makes research time-consuming.

The Multimodal AI Research Assistant addresses this problem through a unified AI-powered system.

Users upload research materials in different formats. The system processes the content, extracts relevant information, generates embeddings, and retrieves relevant evidence when users ask questions.

Google Gemini powers content understanding, transcription, summarisation, and question answering.

CLIP and Sentence Transformers support semantic representation and information retrieval.

The application provides an interactive Gradio interface where users submit research questions and receive AI-generated answers alongside retrieved evidence.

## 2. Project Objectives

The main objectives are to:

- Build an AI assistant capable of processing multiple data formats.
- Extract meaningful information from academic PDF documents.
- Analyse images, charts, diagrams, and visual materials.
- Transcribe and summarise audio recordings.
- Extract and analyse video frames.
- Generate semantic embeddings for information retrieval.
- Implement cross-modal search across different research materials.
- Build a question-answering system using retrieved evidence.
- Provide an interactive interface for users.

## 3. Key Features

### A. PDF Intelligence

The system processes PDF documents using PyMuPDF.

Implemented capabilities include:

- PDF text extraction.
- Page-level content extraction.
- Text cleaning and preprocessing.
- Document metadata extraction.
- Text chunking with overlapping sections.
- Semantic embedding generation.
- Similarity-based document retrieval.

Each extracted chunk retains its source document and page reference.

### B. Image Intelligence

The image processing component uses Google Gemini for visual analysis.

Implemented capabilities include:

- Image upload and processing.
- Image metadata extraction.
- Object and subject identification.
- Diagram and chart interpretation.
- Visual description generation.
- Image question answering.
- Image description embeddings.
- Semantic image retrieval.

The system generates textual descriptions of uploaded images and uses these descriptions to support retrieval.

CLIP is also used to generate image embeddings for text-to-image retrieval.

### C. Audio Intelligence

The audio processing component uses Google Gemini to understand audio recordings.

Implemented capabilities include:

- Audio file upload.
- Audio metadata extraction.
- Speech transcription.
- Audio question answering.
- Transcript analysis.
- Topic identification.
- Key information extraction.
- Audio transcript embeddings.
- Semantic audio retrieval.

The system generates transcripts and summaries that become searchable research content.

### D. Video Intelligence

The video processing component uses OpenCV and Google Gemini.

Implemented capabilities include:

- Video upload.
- Video metadata extraction.
- Frame extraction at configurable time intervals.
- Frame-level visual analysis.
- Scene and object descriptions.
- Activity identification.
- Video summarisation.
- Timestamp-based frame references.

The current implementation samples video frames at five-second intervals.

Gemini analyses the extracted frames, and the system combines their descriptions into a video summary.

### E. Multimodal Embeddings and Retrieval

The retrieval component connects information extracted from different modalities.

It uses:

- Sentence Transformers for text embeddings.
- CLIP for shared text-image embeddings.
- Cosine similarity or dot-product similarity for ranking.
- Metadata to retain source information.

The system searches across indexed PDF content, image descriptions, audio transcripts, and video summaries.

It also supports retrieving original images using CLIP image embeddings.

### F. Multimodal Question Answering

Google Gemini powers the question-answering component.

The system follows a retrieval-augmented generation workflow.

1. A user submits a research question.
2. The system converts the question into an embedding.
3. Relevant information is retrieved from indexed materials.
4. Retrieved evidence is organised with source metadata.
5. Gemini receives the question and retrieved context.
6. Gemini generates an answer based on the available evidence.
7. The application displays the answer and retrieved sources.

The assistant is instructed to avoid inventing information and acknowledge when retrieved evidence is insufficient.

### G. Interactive User Interface

The project uses Gradio to provide an interactive interface.

Users interact with the assistant through a research question input field.

The interface displays:

- User research questions.
- AI-generated answers.
- Retrieved evidence.
- Source filenames.
- Content modalities.
- Similarity scores.
- Document references.

The current interface searches materials already processed and indexed in the notebook.

---

## 4. System Architecture

The project follows a multimodal retrieval-augmented generation architecture.

```text
                 USER RESEARCH MATERIALS
                           |
          +----------------+----------------+
          |                |                |
         PDF             Images            Audio
          |                |                |
     PyMuPDF          Gemini Vision     Gemini Audio
          |                |                |
    Text Extraction   Image Analysis   Transcription
          |                |                |
     Text Chunking    Descriptions      Transcripts
          |                |                |
          +----------------+----------------+
                           |
                         Video
                           |
                       OpenCV
                           |
                    Frame Extraction
                           |
                     Gemini Vision
                           |
                    Frame Descriptions
                           |
          +----------------+----------------+
                           |
                  CONTENT PREPROCESSING
                           |
                  EMBEDDING GENERATION
                           |
                SEMANTIC RETRIEVAL SYSTEM
                           |
                   USER QUESTION
                           |
                  QUERY EMBEDDING
                           |
                  EVIDENCE RETRIEVAL
                           |
                    GOOGLE GEMINI
                           |
                 GENERATED ANSWER
                           |
                    GRADIO UI
                           |
                       USER
```

---

## 5. Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Google Gemini 2.5 Flash | Multimodal analysis and question answering |
| Google Gen AI SDK | Gemini API integration |
| PyMuPDF | PDF text extraction |
| Sentence Transformers | Text embedding generation |
| CLIP | Shared text-image embedding space |
| PyTorch | Deep learning framework |
| OpenCV | Video processing and frame extraction |
| Pillow | Image processing |
| NumPy | Numerical operations and similarity calculations |
| Pandas | Metadata organisation and data processing |
| Scikit-learn | Similarity calculations |
| Matplotlib | Data visualisation |
| Gradio | Interactive application interface |
| IPyWidgets | Notebook interaction |

---

## 6. Project Workflow

The project was developed in nine stages.

### Stage 1: Environment Setup

- Installed required Python libraries.
- Imported project dependencies.
- Configured the Gemini API.
- Initialised the Gemini client.
- Checked PyTorch and GPU availability.

### Stage 2: PDF Intelligence

- Uploaded PDF documents.
- Extracted document text.
- Cleaned extracted content.
- Generated document metadata.
- Divided text into overlapping chunks.
- Generated Sentence Transformer embeddings.
- Implemented semantic PDF retrieval.

### Stage 3: Image Intelligence

- Uploaded image files.
- Extracted image metadata.
- Analysed images with Gemini.
- Generated image descriptions.
- Created embeddings from image descriptions.
- Implemented image retrieval.
- Integrated CLIP image embeddings.

### Stage 4: Audio Intelligence

- Uploaded audio recordings.
- Extracted audio metadata.
- Transcribed audio using Gemini.
- Generated transcript summaries.
- Analysed audio content.
- Created transcript embeddings.
- Implemented semantic audio retrieval.

### Stage 5: Video Intelligence

- Uploaded video files.
- Extracted video metadata.
- Sampled video frames using OpenCV.
- Analysed extracted frames using Gemini.
- Generated frame descriptions.
- Combined frame observations into video summaries.

### Stage 6: Multimodal Embeddings and Retrieval

- Loaded a CLIP model.
- Prepared a unified collection of text records.
- Generated text embeddings.
- Generated image embeddings.
- Implemented multimodal similarity search.
- Tested retrieval across different content types.

### Stage 7: Multimodal Question Answering

- Retrieved relevant research evidence.
- Organised retrieved content and metadata.
- Constructed contextual prompts.
- Integrated Gemini for question answering.
- Displayed generated answers.
- Included retrieved evidence for inspection.

### Stage 8: Gradio Interface

- Installed Gradio.
- Created the assistant interface.
- Connected the interface to the question-answering function.
- Added research question input.
- Added AI answer output.
- Added retrieved evidence output.
- Launched the application using a temporary public Gradio link.

### Stage 9: Testing and Evaluation

The application was tested with questions covering:

- PDF research findings.
- Image and diagram interpretation.
- Audio transcription and summaries.
- Video scene descriptions.
- Cross-modal research questions.

---

## 7. Installation and Setup

### Requirements

- Python 3.10 or later.
- Google account.
- Google Colab.
- Gemini API key.
- Internet connection.

### Step 1: Clone the Repository

```bash
git clone https://github.com/AYOBAMIDELE9668/Multimodal-AI-Research-Assistant.git
```

```bash
cd Multimodal-AI-Research-Assistant
```

Replace the repository address with your actual GitHub repository address if you choose a different name.

### Step 2: Install Dependencies

```bash
pip install google-genai sentence-transformers transformers torch pymupdf pillow numpy pandas scikit-learn matplotlib ipywidgets tqdm opencv-python-headless gradio
```

### Step 3: Configure the Gemini API

Obtain an API key from Google AI Studio.

In the notebook, enter your API key securely:

```python
from getpass import getpass

GEMINI_API_KEY = getpass("Enter your Gemini API key: ")

from google import genai

client = genai.Client(
    api_key=GEMINI_API_KEY
)

GEMINI_MODEL = "gemini-2.5-flash"
```

Never commit your API key to GitHub.

### Step 4: Run the Notebook

Open the notebook in Google Colab.

Run the cells sequentially, starting with environment setup.

Upload your research PDFs, images, audio recordings, and videos when prompted.

### Step 5: Launch the Application

After processing your materials and completing the indexing stages, launch Gradio:

```python
research_app.launch(
    share=True,
    debug=True
)
```

Gradio generates a temporary public link for testing.

---

## 8. Example Questions

The assistant supports questions about the materials processed and indexed in the notebook.

### PDF Questions

- What are the main findings in my research papers?
- Explain the research methodology.
- What research gaps did the authors identify?
- Compare the conclusions across my documents.

### Image Questions

- Explain the neural network diagram.
- Identify the major components in this image.
- What does the CNN architecture illustrate?
- Explain the relationships between the visual components.

### Audio Questions

- What topics are discussed in my audio recordings?
- Summarise the main points.
- What important terms appear in the transcripts?
- What are the key findings from the recordings?

### Video Questions

- Describe the scenes in my uploaded videos.
- What activities are visible in the traffic video?
- Identify the main objects in the extracted frames.
- What changes appear across the sampled frames?

### Cross-Modal Questions

- Find information about neural networks across my research materials.
- What connections exist between my research papers and images?
- Compare information from my PDFs and audio recordings.
- What topics appear across multiple content types?

---

## 9. Data Sources

The project uses sample research materials for development and testing.

Examples include:

- Academic research papers from ACL Anthology.
- Research papers from Proceedings of Machine Learning Research.
- Research papers from arXiv.
- Images and diagrams from Wikimedia Commons.
- Audio samples from the LJ Speech dataset.
- Sample videos from Wikimedia Commons and Google Cloud sample media.

Each dataset and media source should retain its original attribution and applicable licence information.

---

## 10. Current Project Limitations

The current implementation has several limitations.

1. Video analysis uses sampled frames rather than continuous frame-by-frame analysis.
2. Audio retrieval relies on generated transcripts and summaries.
3. Video retrieval relies on extracted frame descriptions and video summaries.
4. CLIP is designed for image-text alignment. Long documents and transcripts require a separate text embedding model for reliable retrieval.
5. The current Gradio interface searches previously processed materials. It does not yet support uploading and indexing new files directly through the interface.
6. The application currently runs through a Google Colab session. Its public Gradio link is temporary.
7. Retrieval quality depends on the quality of extracted content, embeddings, and similarity ranking.
8. Generated answers depend on the relevance and completeness of retrieved evidence.

These limitations provide opportunities for further development.

---

## 11. Future Improvements

Planned improvements include:

### Retrieval Improvements

- Integrate a dedicated vector database such as FAISS or ChromaDB.
- Improve retrieval ranking.
- Add metadata filtering.
- Implement hybrid keyword and semantic search.
- Add reranking for retrieved evidence.
- Improve handling of long documents and transcripts.

### Multimodal Improvements

- Add more advanced image-text retrieval.
- Improve video understanding with denser frame sampling.
- Add speaker identification and audio segmentation.
- Improve timestamp-based video retrieval.
- Support additional document and media formats.

### Question Answering Improvements

- Improve source attribution.
- Add evidence verification.
- Introduce confidence and relevance indicators.
- Support multi-document comparison.
- Generate structured literature reviews.
- Export research reports.

### Application Improvements

- Add file uploads directly through the Gradio interface.
- Add persistent storage.
- Implement user sessions.
- Add document management.
- Improve the interface design.
- Deploy the application to a persistent hosting platform.

---

## 12. Security and Privacy

The project uses the Gemini API to process submitted content.

Users should avoid uploading confidential, sensitive, or personally identifiable information unless they have confirmed the relevant data handling requirements.

API keys should be stored securely and excluded from source control.

The public Gradio sharing link should be treated as a testing endpoint, not a production security boundary.

---

## 13. Project Structure

Suggested GitHub repository structure:

```text
Multimodal-AI-Research-Assistant/
│
├── notebooks/
│   └── Multimodal_AI_Research_Assistant.ipynb
│
├── data/
│   └── README.md
│
├── outputs/
│   └── README.md
│
├── assets/
│   └── architecture.png
│
├── requirements.txt
│
├── .gitignore
│
└── README.md
```

Do not upload API keys, private research documents, large raw datasets, or confidential recordings to the repository.

---

## 14. Skills Demonstrated

This project demonstrates practical experience in:

- Python programming.
- Multimodal artificial intelligence.
- Large Language Models.
- Generative AI.
- Prompt engineering.
- Retrieval-Augmented Generation.
- Semantic search.
- Text embeddings.
- Image-text embeddings.
- Natural Language Processing.
- Computer Vision.
- Audio transcription.
- Video processing.
- Vector similarity search.
- API integration.
- Data preprocessing.
- AI application development.
- Gradio interface development.

---

## 15. Conclusion

The Multimodal AI Research Assistant demonstrates how different forms of research content can be processed and connected through modern AI technologies.

By combining PDF intelligence, image analysis, audio transcription, video summarisation, semantic retrieval, and Gemini-powered question answering, the project provides a foundation for a unified research intelligence system.

The architecture also provides room for future improvements in retrieval accuracy, multimodal reasoning, evidence verification, and application deployment.

---

## Author

Anyasi Ayobamidele Peace

Data Scientist | Machine Learning Engineer | AI/ML Engineer

GitHub: [AYOBAMIDELE9668](https://github.com/AYOBAMIDELE9668)

Substack: [Anyasi Ayobamidele](https://substack.com/@anyasibamidele)

---

## Project Status

Development status: Functional prototype.

Development environment: Google Colab.

Application interface: Gradio.

AI model: Gemini 2.5 Flash.

Deployment status: Local notebook execution with temporary Gradio sharing link.

The project remains under development, with retrieval optimisation, interface improvements, and persistent deployment planned.
