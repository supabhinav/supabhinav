# Abhinav Jha

M.Tech in Computer Science and Engineering at NIT Silchar. I build machine learning systems, retrieval and LLM applications, and the backend services around them.

[LinkedIn](https://www.linkedin.com/in/supabhinav/) · [LeetCode](https://leetcode.com/u/supabhinav/)

I'm interested in software engineering, AI/ML and generative AI roles. My recent work covers multimodal fake news detection, news recommendation and document question answering. I care about honest evaluation: time-based splits, strong baselines, and stating what a model can't do.

## Selected projects

### [TRIAGE: multimodal fake news detection](https://github.com/supabhinav/triage-fakenews)

Research code for a paper under review, with Ujwala Baruah. It routes each post between image-text models and LLM fact-checkers, depending on which is more trustworthy for that post.

- **Result:** mean AUC across three datasets rises from 0.753 to 0.812 when each dataset is held out in turn
- **Stack:** PyTorch, CLIP, SigLIP, DeBERTa, Qwen2.5-VL, LoRA

### [NewsSphere: diversified news recommendation](https://github.com/supabhinav/NewsSphere-Diversified-News-Recommendation-System)

A live English and Hindi news site that personalises the feed while keeping it varied, groups reports of the same event, and answers questions with sources.

- **Result:** AUC 0.684 on a held-out day, against 0.554 for a hybrid baseline
- **Stack:** PyTorch, DistilBERT, Flask, PostgreSQL, Docker
- **Demo:** [try the model](https://supabhinav-newssphere.hf.space/model/) (no account needed)

### [Prepdesk: resume analysis and interview prep](https://github.com/supabhinav/Prepdesk-Resume-Analyser-Assistant)

Scores a resume against a job description, and answers questions across your documents with file and page citations.

- **Result:** embedding search ranks the right page first 88% of the time, against 56% for keyword search
- **Stack:** FastAPI, React, pgvector, LangChain, Gemini
- **Demo:** [prepdesk-pink.vercel.app](https://prepdesk-pink.vercel.app)

### [E-Commerce Customer Analytics](https://github.com/supabhinav/Ecommerce-Customer-Analytics)

Customer segmentation, churn and lifetime value prediction, served through an API and an interactive dashboard.

- **Result:** churn ROC-AUC 0.808 on the final 90 days, which were kept out of model selection
- **Stack:** scikit-learn, XGBoost, SHAP, FastAPI, Streamlit, Docker

## More work

- [Linux Task Scheduler Simulation](https://github.com/supabhinav/Linux-Task-Scheduler-Simulation): the ideas behind Linux's Completely Fair Scheduler, in C++
- [Hotel Booking Application](https://github.com/supabhinav/Hotel-Booking-Applications): rooms, bookings and role-based access with Spring Boot, React and MySQL
- [Device Monitor](https://github.com/supabhinav/CPP-Device-Monitoring): TCP telemetry server and client in C++17 with Boost.Asio
- [DSA solutions](https://github.com/supabhinav/DSA-LC): 50 LeetCode problems, mostly in C++

## Skills

| Area | Tools |
|---|---|
| Languages | Python, C++, Java, JavaScript, SQL |
| ML and AI | PyTorch, Transformers, scikit-learn, XGBoost, LangChain, RAG, LoRA fine-tuning |
| Backend and web | FastAPI, Flask, Spring Boot, Express, React |
| Data and infrastructure | PostgreSQL, pgvector, MySQL, Docker, GitHub Actions, Linux |
