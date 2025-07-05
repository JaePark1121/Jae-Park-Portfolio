# Jae-Park-Portfolio
Portfolio of Jaeyoung (Jae) Park's previous works:

Internship Projects (QiMeta, Summer 2025):

    1. PDF Chat Prototype
    
    As part of a two-person team, I developed a working prototype that integrates the OpenAI Assistant API and a Retrieval-Augmented Generation (RAG) pipeline. The goal was to create a web app that:
    
    Accepts academic articles (PDF format)
    
    Summarizes them using OpenAI Assistant
    
    Generates 5 multiple choice questions (MCQs) per article
    
    Enables students to ask follow-up questions and receive contextual answers
    
    My contributions:
    
    Designed the backend pipeline with Django, including prompt handling and API integrations
    
    Implemented summary caching and token usage optimization to reduce latency
    
    Used pdfplumber, Assistant v2 File Search API, and streaming Assistant Runs for interactive follow-up Q&A
    
    View project on GitHub: https://github.com/JaePark1121/Article_Summary-Automated-MCQ
    
    
    2. Diagram Generator Tool
    
    In collaboration with my internship teammate, I built a diagram generation tool that uses OpenAI and Anthropic APIs to convert textual scientific concepts into LaTeX TikZ diagrams.
    
    Key Features:
    
    Users input a concept and optionally a custom instruction
    
    System generates compilable LaTeX code and a rendered diagram
    
    Implemented feedback loop for iterative diagram improvement using Claude
    
    Emphasized diagram clarity (no overlapping elements) with accurate and specific prompts
    
    Technical highlights: Django backend, OpenAI Assistant v2, Claude API refinement, SVG rendering, and streaming feedback
    
    View project on GitHub: https://github.com/JaePark1121/diagram_generator



1. MOMS Group Website (Fall 2024)

Built as part of a university course project, this website supports the Mothers of Murdered Sons (MOMS) organization, founded by Tina Ford. Our goal was to deliver a clean, responsive, accessible site to help the organization amplify its message.

Responsibilities:

Frontend design and implementation using HTML, CSS, and JavaScript

Ensured mobile-first responsive design and basic accessibility

Contributed to copy editing and content structuring of key pages such as "MOMSologue" and "Turkey Drive"

View project on GitHub: https://github.com/jae1121/moms-website



2. Smart Note-Taking Mobile App (Summer 2023)

I designed and built a smart note-taking app aimed at students who want to automate and organize their study process using AI.

Tech stack: Java, Android Studio, GPT-3.5 Turbo API, Google Firebase

Key Features:

Converts bullet-point notes into complete summaries using GPT-3.5

Voice-to-text transcription with real-time note generation using Android SpeechRecognizer API

Firebase user authentication and cloud storage for saving notes across devices

View project on GitHub: https://github.com/JaePark1121/notelearning




3. Campus App

Role: Full-stack Developer (Team project)
Technologies: Next.js (App Router), Capacitor, Firebase Authentication, Firestore, Static Export

Overview:
Developed a cross-platform campus application to manage ride-sharing and events for students. Built with the latest version of Next.js (v15) and deployed using Capacitor, the app supports both iOS and Android. Key functionalities included secure user authentication, ride management, and a responsive UI with full offline support.

My Contributions:

Set up Firebase Authentication and Firestore for real-time ride data

Implemented dynamic routes like /edit-ride/[rideId] with static export using app-router

Built a system to statically export the app and generate a .ipa file for iOS teammates

Debugged build issues related to dynamic routing and Firebase config in Capacitor

View project on GitHub: https://github.com/JaePark1121/campus
