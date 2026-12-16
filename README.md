<p align="center">
  <img src="assets/hero-banner.gif" alt="Animated banner: Montaser Hussam, AI/ML Engineer, real-time voice AI and multi-agent systems" width="100%" />
</p>

# Montaser Hussam

**AI/ML Engineer · Real-time voice AI · Multi-agent systems**

I build WebRTC voice agents, LangGraph workflows, and FastAPI backends. Based in Palestine and open to remote international work.

[Visit my engineering portfolio](https://eng7montaser.tech/) · [Connect with me on LinkedIn](https://www.linkedin.com/in/programmer-montaser)

## Selected work

### Muhawir

**Real-time voice AI.** An adaptive voice interviewer that returns a scored report at the end of the call.

[Read the Muhawir source and architecture](https://github.com/Montaser778/muhawir)

<details>
<summary>How the voice pipeline works</summary>

- Pipecat and WebRTC handle the live call. Groq transcribes speech, an LLM generates the next question, and Cartesia speaks it.
- The repository sets a response latency target of under 800 ms from silence to first audio. Scoring runs outside the live audio path.

[Play the short voice pipeline animation](assets/muhawir-pipeline.gif)

Diagram: WebRTC receives audio, Groq transcribes it, an LLM responds, and Cartesia synthesizes speech. Scoring runs separately.

</details>

### AI Engineering Portfolio

**Full-stack development.** A bilingual English and Arabic portfolio with an AI chat widget and a FastAPI backend.

[Open the live portfolio](https://eng7montaser.tech/) · [Browse the portfolio source code](https://github.com/Montaser778/ai-engineer-portfolio)

<details>
<summary>What powers the portfolio</summary>

- The front end uses vanilla JavaScript and Three.js with no build step. It supports right-to-left layout.
- The backend uses FastAPI, PostgreSQL and SQLAlchemy; a role-based dashboard manages site content.

</details>

### Network Security ML

**Applied machine learning.** A machine learning project for phishing detection.

[Browse the phishing detection repository](https://github.com/Montaser778/End-to-End-Network-Security-ML)

<details>
<summary>See the packaging and deployment setup</summary>

- The repository documents a Docker and AWS ECR/EC2 setup.

</details>

### AI & Data Science

**Experiments and notebooks.** A collection of data preprocessing, machine learning, and deep learning projects.

[Explore the AI and data science notebooks](https://github.com/Montaser778/AI_DS-Projects)

<details>
<summary>See what the collection covers</summary>

- The broader public notebook work includes sentiment analysis, image classification, and spam detection.

</details>

## Technical stack

- **AI/ML:** Python · LangGraph · scikit-learn
- **Voice:** Pipecat · WebRTC · Groq · Cartesia
- **Backend:** FastAPI · PostgreSQL · Docker
- **Frontend:** JavaScript · Three.js · English and Arabic interfaces

## Current focus

I’m building Muhawir and learning more about agent evaluation and LLM observability. I’m open to collaborating on open-source voice AI and agent projects.

## Contribution activity

<p align="center">
  <img src="assets/contribution-wave.gif" alt="Decorative animation of a green contribution-style grid with a slow light wave" width="100%" />
</p>

<sub>Decorative artwork. The live record of my work is GitHub's own contribution graph below.</sub>
