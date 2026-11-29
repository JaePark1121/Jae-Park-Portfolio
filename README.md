# Jaeyoung (Jae) Park — Software Engineering Portfolio

Hi! I am a Statistics and Machine Learning student at Carnegie Mellon University interested in software engineering, backend development, and AI-powered applications.

In this repo, I have selected some projects from my internship experience, university coursework, and personal development.

---

## 1. Internship Experience — QiMeta (Summer 2025)

**Role:** Software Engineering Summer Associate  
**Focus:** Backend Development, AI Integration, LLM Applications

During my internship at QiMeta, an AI-powered educational technology company, I worked on two AI-driven tools designed to enhance students' learning experiences.

### Project 1: PDF Chat Prototype

Developed a PDF-based learning application as part of a two-person engineering team, integrating the OpenAI Assistant API with a Retrieval-Augmented Generation (RAG) pipeline.

**Key Features**
- Accepts academic articles in PDF format.
- Generates contextual summaries of uploaded articles.
- Automatically generates five multiple-choice questions (MCQs) per article.
- Supports interactive follow-up questions with context-aware AI responses.

**My Contributions**
- Designed and implemented the backend pipeline using Django, handling prompt orchestration and API integrations.
- Integrated PDF text extraction using `pdfplumber` and document retrieval through the OpenAI Assistant v2 File Search API.
- Implemented summary caching and token usage optimizations to reduce processing latency.
- Integrated streaming Assistant Runs to support interactive follow-up Q&A.

**Technologies:** Python, Django, OpenAI Assistant API (v2), RAG, pdfplumber

### Project 2: Scientific Diagram Generator

Developed an AI-powered diagram generation tool in collaboration with my internship teammate. The application transforms textual descriptions of scientific concepts into rendered LaTeX TikZ diagrams.

**Key Features**
- Generates compilable LaTeX/TikZ code from user-provided scientific concepts.
- Supports optional custom instructions to guide diagram generation.
- Renders generated code into visual diagrams.
- Uses an iterative feedback loop to refine diagrams and improve visual clarity.

**My Contributions**
- Implemented backend functionality using Django and integrated OpenAI and Anthropic APIs.
- Developed prompting strategies to generate accurate and structured scientific diagrams.
- Integrated Claude-based feedback and refinement to improve diagram quality and prevent overlapping elements.
- Implemented SVG rendering and streaming feedback for iterative diagram generation.

**Technologies:** Python, Django, OpenAI API, Anthropic Claude API, LaTeX, TikZ, SVG

*Note: Source code for both internship projects is not publicly available due to company confidentiality requirements.*

---

## 2. Campus App — Full-Stack Development

**Role:** Full-Stack Developer (Team Project)  
**Technologies:** Next.js 15, TypeScript, Capacitor, Firebase Authentication, Cloud Firestore

Developed a cross-platform campus application to help university students organize ride-sharing and campus events. The application was built with Next.js and integrated with Capacitor to support deployment to iOS and Android.

**Key Features**
- User authentication and account management.
- Ride creation, management, and real-time data synchronization.
- Dynamic ride editing and management interfaces.
- Cross-platform application deployment.

**My Contributions**
- Configured Firebase Authentication and Cloud Firestore for user management and real-time ride data.
- Implemented dynamic routes, including `/edit-ride/[rideId]`, while maintaining compatibility with Next.js static exports.
- Developed the static export workflow and configured Capacitor to generate iOS build artifacts (`.ipa`) for teammates.
- Debugged dynamic routing and Firebase configuration issues during Capacitor integration.

**Repository:** [JaePark1121/campus](https://github.com/JaePark1121/campus)

---

## 3. MOMS Group Website — Web Development

**Period:** Fall 2024  
**Context:** University Course Project  
**Technologies:** HTML, CSS, JavaScript

Collaborated on the development of a website for the Mothers of Murdered Sons (MOMS) Group, an organization founded by Tina Ford. The project aimed to provide the organization with an accessible online presence to communicate its mission, share community initiatives, and connect with supporters.

**My Contributions**
- Designed and implemented frontend components using HTML, CSS, and JavaScript.
- Developed responsive layouts following a mobile-first approach.
- Improved basic web accessibility and cross-device usability.
- Contributed to content editing and page structuring, including the MOMSologue and Turkey Drive sections.

**Repository:** [JaePark1121/MOMS-Website](https://github.com/JaePark1121/MOMS-Website)

---

## 4. Smart Note-Taking Mobile App — Android Development

**Period:** Summer 2023  
**Technologies:** Java, Android Studio, OpenAI GPT-3.5 Turbo API, Firebase

Designed and developed an AI-powered note-taking application to help students organize study materials and automate note generation.

**Key Features**
- Converts bullet-point notes into structured summaries using the GPT-3.5 Turbo API.
- Supports voice-to-text transcription through Android's SpeechRecognizer API.
- Generates notes from real-time speech input.
- Generates summary and vocab list for the saved notes.
- Uses Firebase Authentication and cloud storage to manage user accounts and synchronize notes across devices.

**My Contributions**
- Developed the Android application using Java and Android Studio.
- Integrated the OpenAI API to transform raw notes into structured summaries.
- Implemented speech recognition functionality for voice-based note generation.
- Integrated Firebase Authentication and cloud storage for user data persistence.

**Repository:** [JaePark1121/notelearning](https://github.com/JaePark1121/notelearning)

---

## Technical Skills

| Category | Technologies |
|---|---|
| Languages | Python, Java, JavaScript, TypeScript, HTML, CSS |
| Backend | Django, REST APIs |
| Frontend | Next.js, React |
| AI / LLM | OpenAI APIs, Anthropic Claude API, RAG, Prompt Engineering |
| Databases & Cloud | PostgreSQL, Firebase, Cloud Firestore |
| Mobile Development | Android Studio, Java, Capacitor |
| Tools | Git, GitHub, LaTeX, TikZ |

---

*Thank you for taking the time to review my work!*
