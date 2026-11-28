# Edu_Material_for_project
Material For my project for 3rd Sem
Objectives

Design a syllabus-to-period planning module that allocates teaching periods by topic weightage and complexity.
Build a RAG-based assessment generator producing competency-tagged questions (MCQ, short answer, case-based) with answer keys and Bloom's taxonomy levels.
Develop validation and security safeguards: answer verification, duplicate and quality checks, prompt-injection defense and student data anonymization.
Implement post-assessment analytics (item difficulty, discrimination, topic mastery, distractor analysis, student clustering) and a remedial lecture planner.
Evaluate with teacher expert ratings, item-analysis statistics and simulated and public datasets.

Teacher UI (Streamlit)
        |
   FastAPI backend
   |-- Curriculum KB (NCERT -> chunks -> embeddings -> FAISS/Chroma)
   |-- Period Planner
   |-- Assessment Generator (RAG + LLM + validators)
   |-- Response Ingestion (CSV upload, anonymizer)
   |-- Analytics Engine
   |-- Remediation Planner
   |-- Security layer (input sanitizer, logging)
        |
   SQLite/PostgreSQL
