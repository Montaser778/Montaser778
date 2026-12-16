<div align="center">
  <img src="assets/gold-signal-header.gif" width="900" alt="Montaser Hussam | Signal Lab | Voice systems and applied ML">
  <img src="assets/gold-signal-typing.gif" width="900" alt="Real-time voice AI, applied machine learning, and AI / ML engineering">
</div>

**AI/ML engineering · Real-time voice agents · Applied ML**

[Engineering portfolio](https://eng7montaser.tech/) · [LinkedIn](https://www.linkedin.com/in/programmer-montaser)

[About](#about) · [Projects](#featured-projects) · [Stack](#tech-stack)

---

## About

I build real-time voice agents and applied ML projects. My public work spans interview agents, phishing detection, AI-powered web apps, and data science notebooks.

### Inside Muhawir

Muhawir turns a live interview into a scored report. The voice reply does not wait for the scorer.

![WebRTC audio is transcribed, answered and spoken back while scoring runs separately](assets/signal-lab-pipeline.gif)

<details>
<summary>Unfold the voice pipeline</summary>

1. **Audio in.** WebRTC carries two-way audio between the browser and the voice agent.
2. **Detect turn.** Voice activity detection marks when the speaker stops, so the agent can take its turn.
3. **Transcribe.** Groq Whisper turns the incoming speech into text.
4. **Generate.** The conversation model uses the interview context to produce the next question.
5. **Speak.** Cartesia streams synthesized speech back through the live audio connection.
6. **Score.** A background scorer uses the transcript to build the report without delaying the live reply.

</details>

---

## Featured projects

### Muhawir

`REAL-TIME VOICE`

An adaptive voice interviewer with a scored report at the end of the call.

<details>
<summary>Engineering notes</summary>

A WebRTC audio loop feeds the transcription, model and speech stages. Scoring runs separately from the live audio path.

</details>

[View Muhawir source](https://github.com/Montaser778/muhawir)

### Network Security ML

`APPLIED ML`

An end-to-end phishing detection project, from data pipeline to API.

<details>
<summary>Engineering notes</summary>

The repository lists scikit-learn, MLflow, MongoDB and FastAPI, and documents Docker and AWS ECR/EC2 setup.

</details>

[View Network Security ML source](https://github.com/Montaser778/End-to-End-Network-Security-ML)

### AI Engineering Portfolio

`FULL-STACK WEB`

An English and Arabic portfolio with an AI chat widget and a FastAPI backend.

<details>
<summary>Engineering notes</summary>

The front end uses vanilla JavaScript and Three.js; the backend uses PostgreSQL and SQLAlchemy.

</details>

[View AI Engineering Portfolio source](https://github.com/Montaser778/ai-engineer-portfolio)

### AI & Data Science

`NOTEBOOKS`

A notebook collection for preprocessing, visualization, classification and regression.

<details>
<summary>Engineering notes</summary>

Public experiments use Python, Jupyter, pandas, NumPy, scikit-learn, Matplotlib and Seaborn.

</details>

[View AI & Data Science source](https://github.com/Montaser778/AI_DS-Projects)

---

## Tech stack

Languages, libraries and tools shown in my public projects.

<details open>
<summary>Languages &amp; formats (9)</summary>

`Python` · `JavaScript` · `PHP` · `SQL / PL/pgSQL` · `Shell` · `HTML` · `CSS` · `Blade templates` · `Jupyter Notebooks`

[Portfolio](https://github.com/Montaser778/ai-engineer-portfolio) · [Course Registration](https://github.com/Montaser778/CourseRegistration) · [SQL dashboard](https://github.com/Montaser778/ptc-hybrid-dashboard) · [My-ChatGPT](https://github.com/Montaser778/My-ChatGPT) · [Notebooks](https://github.com/Montaser778/AI_DS-Projects)

</details>

<details>
<summary>Voice &amp; audio (12)</summary>

`Pipecat` · `WebRTC` · `Groq` · `Cartesia` · `Whisper` · `Silero VAD` · `Daily` · `Pipecat Cloud` · `Librosa` · `SciPy` · `SoundFile` · `noisereduce`

[Muhawir](https://github.com/Montaser778/muhawir) · [Audio Transcriber](https://github.com/Montaser778/ai-audio-transcriber)

</details>

<details>
<summary>Machine learning &amp; LLMs (14)</summary>

`scikit-learn` · `PyTorch` · `TensorFlow / Keras` · `Hugging Face Transformers` · `Hugging Face Datasets` · `PEFT` · `TRL` · `Accelerate` · `OpenAI API` · `pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `NLTK`

[LLM capstone](https://github.com/Montaser778/LLM) · [CNN experiments](https://github.com/Montaser778/CNN_CIFAR10) · [Data science notebooks](https://github.com/Montaser778/AI_DS-Projects) · [Spam detection](https://github.com/Montaser778/NaiveBayes_SpamDetection) · [Career Pulse Pro](https://github.com/Montaser778/career-pulse-pro)

</details>

<details>
<summary>Frontend &amp; apps (9)</summary>

`Three.js` · `React` · `Vue` · `Inertia.js` · `Tailwind CSS` · `Bootstrap` · `Vite` · `Streamlit` · `Gradio`

[Portfolio](https://github.com/Montaser778/ai-engineer-portfolio) · [Course Registration](https://github.com/Montaser778/CourseRegistration) · [LLM capstone](https://github.com/Montaser778/LLM) · [AI Mock Interview](https://github.com/Montaser778/ai-mock-interview)

</details>

<details>
<summary>Backend, data &amp; deploy (16)</summary>

`FastAPI` · `Flask` · `Laravel` · `Pydantic` · `Uvicorn` · `SQLAlchemy` · `PostgreSQL` · `Neon` · `Supabase` · `MongoDB` · `Docker` · `MLflow` · `DagsHub` · `AWS ECR / EC2` · `Render` · `GitHub Pages`

[Portfolio](https://github.com/Montaser778/ai-engineer-portfolio) · [SQL dashboard](https://github.com/Montaser778/ptc-hybrid-dashboard) · [Course Registration](https://github.com/Montaser778/CourseRegistration) · [Network Security ML](https://github.com/Montaser778/End-to-End-Network-Security-ML)

</details>

---

## Focus

`Real-time voice agents` · `Applied machine learning` · `LLM applications`

GitHub's own contribution graph and activity are displayed separately on the profile.
