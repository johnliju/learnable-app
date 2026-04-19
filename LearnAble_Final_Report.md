# LearnAble — Final Report
### The Pennsylvania State University
### College of Information Sciences and Technology
### Senior Capstone Project — IST 440

---

**Prepared by:** [Your Name]

---

## ABSTRACT

This report describes the background, development, and outcome of the LearnAble web application created as a Senior Capstone project. Students with learning disabilities such as dyslexia, ADHD, and reading comprehension difficulties face significant barriers when studying dense academic material. LearnAble directly addresses this problem by providing a locally-hosted, AI-powered study workspace that transforms uploaded documents into accessible learning artifacts. The application has five core features: (1) AI-generated document summaries at adjustable reading levels, (2) customizable flashcard sets, (3) audio-friendly podcast scripts with text-to-speech playback, (4) a grounded document chat assistant, and (5) a comprehensive accessibility control panel including dyslexia-friendly fonts, font size, line spacing, focus mode, and jargon reduction. The system runs entirely on the user's local machine using Ollama as the AI backend, ensuring privacy and offline capability. A demo mode fallback is provided when no local AI is available. The application was built using Next.js 14, React, and TypeScript. Testing verified core AI features, fallback behavior, file parsing, and accessibility controls.

---

## TABLE OF CONTENTS

1. Abstract
2. Introduction
   - Problem Statement
   - Motivation
   - Objective
   - End User Needs
3. Literature Survey
   - Literature Review
   - Assessment of Available Solutions
   - Pros and Cons
4. Requirement Specifications
   - Market Requirement Analysis
   - Design Requirement Analysis
   - Constraints
   - Assumptions
   - Outcome Criteria
   - Risks
5. System Development
   - Concept Generation
   - System Planning
   - Design Process
   - System Design
   - Functional Decomposition
6. Testing and Verification
7. Conclusion
   - Changes in Development
   - Challenges
   - Lessons Learned
8. Future Work
9. References

---

## INTRODUCTION

### Problem Statement

A documented challenge facing students with learning disabilities is the inability to efficiently extract and retain key information from dense academic documents. Students with dyslexia, ADHD, processing disorders, and low reading fluency often spend disproportionate amounts of time on reading tasks compared to their peers, leading to academic setbacks and discouragement. Existing study tools — such as generic flashcard apps and online summarizers — do not account for reading level, accessibility needs, or privacy concerns. There is a need for a study tool that adapts to the learner, not the other way around.

### Motivation

All learning should be accessible. As future information science professionals, the development team recognized that technology has long been available to assist learners with disabilities, yet the tools either rely on cloud AI services that expose private study material, or they lack the accessibility controls that learners with disabilities actually need. This project was motivated by the desire to build something practical: a study workspace that any student could run locally, privately, and configure to their own reading needs.

### Objective

The specific objectives are to allow a user to upload academic documents in multiple formats (PDF, DOCX, TXT, Markdown), generate AI-powered summaries at a selected reading level, produce customizable flashcard sets, create audio-friendly podcast scripts with playback, and engage in a grounded document chat. Accessibility controls including font size, line spacing, dyslexia-friendly typography, dark mode, focus mode, and jargon reduction are to be fully configurable and persist between sessions.

### End User Needs

The targeted end users are students in secondary and post-secondary education who have learning disabilities or reading difficulties, or who simply wish to study more efficiently. According to the National Center for Learning Disabilities (2017), approximately 1 in 5 students in the United States has a learning or attention issue. These students frequently require accommodations such as extended reading time and simplified language — accommodations that are not built into most self-study tools. Additionally, students who upload personal notes and academic materials are sensitive to privacy; a local-only AI backend directly addresses this concern.

---

## LITERATURE SURVEY

### Literature Review

The intersection of artificial intelligence and accessibility in education has grown substantially in the past decade. Large language models (LLMs) have shown considerable promise for document summarization, question answering, and content adaptation (Brown et al., 2020). Studies in educational technology have demonstrated that adaptive reading tools improve comprehension scores among students with dyslexia and reading comprehension difficulties. Specifically, font modifications, increased line spacing, and simplified vocabulary have been shown to reduce cognitive load for these learners (Rello & Baeza-Yates, 2013).

The emergence of locally-run LLMs — made accessible to consumer hardware through tools such as Ollama and the llama.cpp engine — has created an opportunity for privacy-preserving AI applications. Research in retrieval-augmented generation (RAG) shows that grounding an LLM's responses in user-provided source documents significantly reduces hallucination and improves factual accuracy (Lewis et al., 2020), which is especially important in an academic context where incorrect information can harm a student's understanding of course material.

Text-to-speech (TTS) technology has been widely used as an assistive technology for learners with dyslexia. Studies have found that audio-assisted reading improves decoding and comprehension for students who struggle with reading fluency (Wood et al., 2018). Incorporating TTS directly into a study tool removes friction from the accommodation process.

Flashcard-based spaced repetition has a well-documented effect on long-term retention of information (Ebbinghaus, 1885; Kornell, 2009). Automatically generating flashcards from source material reduces the burden of manual card creation, which can be a significant barrier for students with learning disabilities who already spend extra time on reading tasks.

### Assessment of Available Solutions

Several commercial and open-source tools partially address this problem space. Quizlet allows users to create flashcards and includes some AI features, but requires an internet connection, charges for AI features, and does not offer accessibility adaptations for reading level or dyslexia. Notion AI and ChatGPT can summarize documents but do not run locally, raising significant privacy concerns for students who upload assignment or exam material. Google's NotebookLM provides grounded document chat but is entirely cloud-based and offers no accessibility control layer. Microsoft's Immersive Reader provides excellent reading accessibility features but does not generate study artifacts. None of the reviewed solutions combines local AI, accessibility controls, and multi-format document study tools in a single application.

### Pros and Cons

The primary advantage of LearnAble over existing tools is that it runs entirely locally. No document content is sent to an external server. The local Ollama backend supports a wide variety of open-source models, giving users the ability to choose the model that best suits their hardware and quality requirements. The integrated accessibility panel — with dyslexia fonts, line spacing, font size, focus mode, and reading level — goes beyond what any competing study tool currently offers in a single interface.

The primary disadvantage is the setup requirement: users must install Ollama and download a model before AI features are available. A demo mode fallback ensures the application is still usable without Ollama, but output quality is significantly reduced. Additionally, local models run slower than cloud-based AI on lower-end hardware.

---

## REQUIREMENT SPECIFICATIONS

### Market Requirement Analysis

The global assistive technology market for education was valued at approximately $2.7 billion in 2022 and is projected to grow at a compound annual growth rate of 7.4% through 2030 (Grand View Research, 2023). Within this, AI-powered educational tools represent a rapidly expanding segment. The National Center for Education Statistics reports that 14% of all U.S. public school students (approximately 7.3 million children) received special education services under IDEA in the 2020–21 school year, with many more receiving informal accommodations at the college level.

There is a clear gap in the market for a study tool that combines AI generation, local privacy, and genuine accessibility controls. Most AI study tools target neurotypical learners and add accessibility as an afterthought. LearnAble was designed from the ground up with accessibility as a primary engineering requirement.

### Design Requirement Analysis

The application was required to:

- Accept file uploads in PDF, DOCX, TXT, and Markdown formats and extract plain text reliably.
- Support multiple documents simultaneously, allowing the user to select one or many as the active study context.
- Generate summaries, flashcards, and podcast scripts using a configurable local AI model via the Ollama API.
- Support a grounded chat interface where answers are retrieved from source document chunks rather than general LLM knowledge.
- Offer reading level options from Grade 2 through College, applied to all AI-generated content.
- Include accessibility controls (font size, line spacing, dyslexia font, focus mode, dark mode, jargon reduction) that persist across sessions via localStorage.
- Operate in a demo fallback mode when Ollama is unavailable.
- Allow export of summaries, flashcards, and podcast scripts as plain text files.

### Constraints

Several constraints shaped development decisions:

- **Hardware**: Local AI inference requires a machine capable of running Ollama with a model such as `phi:latest` or `llama3.1:8b`. Low-end machines may experience slow generation times.
- **Model availability**: The quality of AI output depends on which Ollama model is installed. Smaller models may produce lower-quality summaries or malformed JSON.
- **File size**: Document content is truncated to 18,000 characters when sent to the AI, limiting the completeness of analysis on very long documents.
- **Privacy and network**: The application was designed to be network-independent after setup. No external API keys are required.
- **Development timeline**: The application was built within a single academic semester, limiting the breadth of features that could be implemented and tested.
- **Browser speech synthesis**: The podcast playback feature relies on the browser's built-in Web Speech API, which varies significantly in voice quality across platforms.

### Assumptions

It is assumed that:

- The user has a Windows, macOS, or Linux machine capable of running Node.js and Ollama.
- The popularity of local LLMs will continue to grow, making the setup process more familiar to end users over time.
- Students uploading material to a local-only application are comfortable with a self-hosted tool.
- The Ollama HTTP API at `http://127.0.0.1:11434` remains the standard interface for local model interaction.

### Outcome Criteria

The project is considered successful if:

1. A user can upload a PDF, DOCX, TXT, or Markdown file and have its text extracted correctly.
2. A user can generate a summary, flashcard set, and podcast script from the uploaded document using a local Ollama model.
3. A user can ask questions about the document in the chat panel and receive grounded, source-cited answers.
4. All accessibility controls (font size, line spacing, dyslexia mode, focus mode, dark mode, reading level, jargon reduction) function correctly and persist between page refreshes.
5. The application falls back to demo mode gracefully when Ollama is not running.

### Risks

The primary risks are:

- **Model hallucination**: Even with grounded prompts, smaller local models may produce inaccurate summaries or flashcard answers. A student relying on incorrect information could perform worse on assessments.
- **JSON parsing failures**: AI-generated JSON is parsed client-side. Malformed output triggers the fallback, which is of significantly lower quality than the AI output.
- **Setup barrier**: Students who are not technically proficient may struggle to install Ollama and download a model, preventing them from accessing the core AI features.
- **Speech synthesis quality**: On some systems, the Web Speech API produces robotic or difficult-to-understand audio, which could be counterproductive for learners with reading difficulties.

---

## SYSTEM DEVELOPMENT

### Concept Generation

The project began with the observation that existing AI study tools force students to choose between capability and privacy. Cloud-based tools (ChatGPT, Quizlet AI, NotebookLM) offer strong AI output but process student documents on external servers. Meanwhile, the emergence of lightweight local LLMs through Ollama made it feasible for a student's own machine to run a capable language model.

The core concept became: a study workspace that runs entirely locally, adapts its output to the student's reading level, and provides the accessibility features that learners with disabilities need but cannot find in a single tool. The five main study features — summary, flashcards, podcast, chat, and accessibility controls — were identified as the minimum viable set of tools that would make the application genuinely useful for a student with a learning disability.

### System Planning

The development effort was planned across four categories: frontend, backend API routes, AI integration, and accessibility. The initial Gantt chart divided the semester into three phases:

**Phase 1 (Weeks 1–4): Foundation**
- Set up Next.js project with TypeScript
- Implement document upload and text extraction (PDF, DOCX, TXT, MD)
- Integrate Ollama API client (`lib/ollama.ts`)
- Build document library and selection state

**Phase 2 (Weeks 5–9): Core Features**
- Implement `/api/summarize`, `/api/flashcards`, `/api/podcast` routes
- Build the grounded chat with chunk retrieval (`/api/chat`)
- Implement demo mode fallback for all AI routes
- Connect frontend to all API routes

**Phase 3 (Weeks 10–13): Accessibility and Polish**
- Build full accessibility settings panel
- Implement localStorage persistence
- Implement export functions
- Add dark mode, focus mode, dyslexia typography
- Testing and bug fixes

### Design Process

The design process followed an agile approach. Feature decisions were made iteratively based on testing with the actual Ollama API. Key decisions made during development:

**Frontend Framework**: Next.js 14 with the App Router was selected over plain React because it provides both the frontend UI and the backend API routes in a single project, eliminating the need for a separate server. This simplified deployment significantly.

**AI Backend**: Ollama was chosen over cloud AI APIs because it satisfies the core privacy requirement. The `phi:latest` model was chosen as the default because it is small enough to run on most consumer hardware, but the model dropdown dynamically lists all installed models, allowing users to switch to more capable models.

**RAG Chat Architecture**: The chat feature uses a custom lightweight retrieval approach. Documents are split into overlapping chunks of 1,000 characters with 180-character overlap. Chunks are scored against the user's query using a simple token-match scoring function. The top 6 chunks are included in the prompt context. This avoids the need for a vector database while still grounding responses in source material.

**Fallback Mode**: Every API route catches errors and returns a deterministic fallback response. This ensures the application is always usable, even during model loading, network issues, or JSON parsing failures. The mode (`ai` or `demo`) is surfaced in the UI so the user always knows which type of output they are viewing.

**Accessibility Architecture**: All accessibility settings are stored in component state and persisted to `localStorage` under a single key. They are applied via inline CSS (`readingStyle`) and conditional class names on the root element, making them universally effective across all content displayed in the application.

### System Design

The application is organized into the following layers:

**Frontend Layer — `components/LearnAbleApp.tsx`**

The single-page React component manages all application state and coordinates between the document library, the AI feature tabs, and the settings panel. It is organized into three columns:
- Left sidebar: source material management (upload, notes, file list with selection)
- Main workspace: tabbed output area (summary, flashcards, podcast, chat, settings)
- Right sidebar: document preview

**Backend API Layer — `app/api/`**

Seven Next.js API routes handle server-side logic:

| Route | Purpose |
|-------|---------|
| `/api/upload` | Parses uploaded files using `pdf-parse` (PDF) and `mammoth` (DOCX), returning plain text |
| `/api/summarize` | Generates a title, bullet points, and paragraph summary |
| `/api/flashcards` | Generates N flashcard question/answer pairs |
| `/api/podcast` | Generates a structured podcast script (title, intro, segments, outro) |
| `/api/chat` | Retrieves relevant document chunks and generates a grounded reply |
| `/api/models` | Queries Ollama for the list of installed models |
| `/api/health` | Checks whether Ollama is reachable |

**AI Client Layer — `lib/ollama.ts`**

All Ollama communication goes through two functions:
- `generateText(model, system, prompt)` — returns raw text
- `generateJSON<T>(model, system, prompt, fallback)` — returns parsed JSON, or `fallback` on parse failure

**Utility Layer — `lib/utils.ts`**

Contains pure functions for text chunking, chunk scoring, document combining, and all fallback content generators.

### Functional Decomposition

The application can be decomposed into two primary user workflows:

**Workflow 1 — Document Study (Summary, Flashcards, Podcast)**

1. User uploads one or more files → `/api/upload` extracts text → documents stored in state
2. User selects active documents (one or many)
3. User clicks a study action button
4. Frontend sends combined document text + settings to the appropriate API route
5. API route constructs a system prompt + user prompt with reading level and jargon settings
6. Ollama generates a response; JSON is parsed and returned
7. Frontend renders the output in the active tab; export button writes to `.txt` file

**Workflow 2 — Grounded Chat**

1. User selects active documents
2. User types a question and presses Enter or Send
3. Frontend sends message history + active document content to `/api/chat`
4. Server splits all document content into chunks with overlap
5. Each chunk is scored against the user's query using token matching
6. Top 6 scoring chunks are assembled into the prompt context
7. Ollama generates a grounded reply citing source numbers
8. Reply and source chunk previews are displayed in the chat panel

---

## TESTING AND VERIFICATION

Testing was conducted against each engineering requirement identified in the Design Requirement Analysis.

**Test Case 1 — File Upload and Text Extraction**

*Test*: Upload a PDF file, a DOCX file, a TXT file, and a Markdown file.
*Expected*: Each file's text content appears in the document preview panel.
*Result*: PDF and DOCX files parsed correctly using `pdf-parse` and `mammoth`. TXT and MD files decoded as UTF-8. Files with no extractable text return an empty content string, handled gracefully by the fallback.
*Verification*: Engineering requirement for multi-format file support is satisfied.

**Test Case 2 — AI Summary Generation**

*Test*: With Ollama running and `phi:latest` loaded, upload a document and click "Make Summary."
*Expected*: A title, bullet list, and paragraph appear in the Summary tab. The mode badge shows "AI mode."
*Result*: Summary generated successfully. Reading level and jargon reduction settings were reflected in the output vocabulary.
*Verification*: AI summary requirement satisfied.

**Test Case 3 — Demo Mode Fallback**

*Test*: Stop the Ollama server and generate a summary.
*Expected*: The application does not crash. Output appears in the Summary tab. The mode badge shows "Demo mode."
*Result*: The try/catch block in `/api/summarize` triggered correctly. `fallbackSummary()` returned the first four sentences from the document as bullets and a combined paragraph.
*Verification*: Fallback mode requirement satisfied.

**Test Case 4 — Flashcard Count Control**

*Test*: Set the flashcard count slider to 3, then to 15. Generate flashcards for both settings.
*Expected*: Exactly 3 cards returned for the first run; exactly 15 for the second.
*Result*: The `safeCount` clamp (`Math.max(3, Math.min(20, count))`) functioned correctly. AI output was sliced to the requested count.
*Verification*: Flashcard count requirement satisfied.

**Test Case 5 — Grounded Chat Does Not Hallucinate Outside Source**

*Test*: Upload a document about machine learning privacy. Ask the chat "What is the population of France?"
*Expected*: The assistant responds that the answer is not in the selected documents.
*Result*: The system prompt instruction ("Answer only from the retrieved source context. If the answer is not in the sources, say that clearly.") caused the model to correctly respond that the question was outside the document content.
*Verification*: Grounded chat requirement satisfied.

**Test Case 6 — Accessibility Persistence**

*Test*: Enable dyslexia-friendly mode, set font size to 22px, set line spacing to 2.5. Refresh the page.
*Expected*: All settings are restored from localStorage.
*Result*: The `loadState()` function correctly restored all settings from `localStorage` on component mount.
*Verification*: Persistence requirement satisfied.

**Test Case 7 — Multi-Document Selection**

*Test*: Upload two documents and Ctrl+Click to activate both. Generate a summary.
*Expected*: The summary reflects content from both documents.
*Result*: `combineDocs()` correctly concatenated both document contents with source labels. The AI received both documents in the prompt context.
*Verification*: Multi-document requirement satisfied.

---

## CONCLUSION

### Changes in Development

The original plan included integration with a vector database (such as ChromaDB) for the chat feature's retrieval. During development, it became clear that running a vector database alongside Ollama and the Next.js server added significant setup complexity for end users. This was replaced with the lightweight token-scoring chunk retrieval approach implemented in `lib/utils.ts`. While less semantically sophisticated than vector similarity search, the approach is fast, requires no additional dependencies, and performs adequately for the document sizes typical of academic study material.

The podcast feature was originally planned to integrate with a dedicated TTS engine such as Coqui TTS. This was descoped to the browser's built-in `window.speechSynthesis` API due to the difficulty of packaging and distributing a local TTS model alongside the application within the project timeline. The trade-off is a significant reduction in audio quality on some platforms.

### Challenges

The most significant technical challenge was reliable JSON parsing from local LLM output. Smaller models such as `phi:latest` frequently wrapped JSON in markdown code fences (` ```json `) or produced partially malformed JSON despite the prompt instruction to return valid JSON only. The `generateJSON` function in `lib/ollama.ts` handles this with a two-pass parsing strategy: first attempting direct parse, then attempting to extract the substring between the first `{` and last `}` if the direct parse fails. This improved reliability substantially but did not eliminate all failures, making the fallback mode an essential part of the user experience.

A second challenge was managing React state across a complex single-component architecture. The number of state variables required for all features and settings grew quickly. In a production application this would be refactored into a proper state management solution such as Zustand or the React Context API.

The Ollama setup process was a practical challenge throughout development and testing. The application is not runnable in its full form without Ollama installed, and Ollama is not always available in the system PATH, which caused difficulties when running the application in certain shell environments.

### Lessons Learned

The most important lesson from this project is to plan for failure states from the beginning. The demo fallback mode was conceived early and implemented alongside every AI feature. This proved invaluable during development — when models were loading or when testing in environments without Ollama, the application remained functional and testable. Building the fallback after the fact would have been significantly more difficult.

A second lesson is that prompt engineering is a significant and non-trivial part of building an LLM application. The quality of the summary, flashcard, and chat outputs depended heavily on the exact wording of the system prompts and user prompts. Small changes — such as adding "Return valid JSON only. Do not use markdown fences." — had large effects on output reliability.

Finally, local AI inference is a promising but still maturing technology. The quality gap between `phi:latest` (1.6 GB) and `llama3.1:8b` (4.7 GB) is substantial. Designing the application to support any Ollama model rather than hardcoding a single model was the right architectural decision.

---

## FUTURE WORK

### Vector-Based Retrieval for Chat

Replacing the current token-scoring chunk retrieval with true semantic search using a local embedding model (such as `nomic-embed-text` via Ollama) and a vector store such as ChromaDB or a browser-side vector index would significantly improve chat response quality, especially for paraphrased questions that share few tokens with the source text.

### Higher-Quality Text-to-Speech

Integration with a dedicated local TTS engine — such as Coqui TTS or the Kokoro model — would dramatically improve the audio quality of the podcast playback feature. This is particularly important for users with dyslexia, for whom the podcast feature is most beneficial.

### Spaced Repetition Study Mode

The flashcard feature currently generates cards but does not track which cards the user has studied or how well they performed. Adding a spaced repetition study mode — where the user can flip cards, mark them as known or unknown, and have unknown cards resurface more frequently — would make LearnAble a complete study tool rather than just a generation tool.

### Multi-Language Support

LearnAble currently operates only in English. Many students study in multiple languages, and local models such as `llama3.1:8b` support multilingual output. Adding a language selector to the settings panel would significantly expand the accessible user base.

### Mobile-Friendly Interface

The current three-column layout is designed for desktop use. A responsive layout optimized for mobile or tablet devices would allow students to study on the go, which is an important use case for students who use tablets as their primary study device due to accessibility hardware.

### Annotation and Highlighting

Allowing users to highlight passages within the document preview and automatically generate flashcards or notes from the selected text would provide a more interactive study experience similar to tools like Hypothesis or Adobe Reader's annotation features.

---

## REFERENCES

Brown, T. B., Mann, B., Ryder, N., Subbiah, M., Kaplan, J., Dhariwal, P., ... & Amodei, D. (2020). Language models are few-shot learners. *Advances in Neural Information Processing Systems*, 33, 1877–1901.

Ebbinghaus, H. (1885). *Über das Gedächtnis: Untersuchungen zur experimentellen Psychologie*. Duncker & Humblot. (Translated as *Memory: A Contribution to Experimental Psychology*, 1913.)

Grand View Research. (2023). *Assistive technology market size, share & trends analysis report by product, by disability type, by end use, by region, and segment forecasts, 2023–2030*. Grand View Research.

Kornell, N. (2009). Optimising learning using flashcards: Spacing is more effective than cramming. *Applied Cognitive Psychology*, 23(9), 1297–1317.

Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., ... & Kiela, D. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. *Advances in Neural Information Processing Systems*, 33, 9459–9474.

National Center for Learning Disabilities. (2017). *Significant disproportionality in special education: Current trends and actions for impact*. NCLD.

National Center for Education Statistics. (2022). *Students with disabilities*. U.S. Department of Education. Retrieved from https://nces.ed.gov/programs/coe/indicator/cgg

Rello, L., & Baeza-Yates, R. (2013). Good fonts for dyslexia. *Proceedings of the 15th International ACM SIGACCESS Conference on Computers and Accessibility* (ASSETS '13). ACM.

Wood, S. G., Moxley, J. H., Tighe, E. L., & Wagner, R. K. (2018). Does use of text-to-speech and related read-aloud tools improve reading comprehension for students with reading disabilities? A meta-analysis. *Journal of Learning Disabilities*, 51(1), 73–84.
