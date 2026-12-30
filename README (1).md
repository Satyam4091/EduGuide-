# StudyBuddy: AI Study Tutor (SDG 4: Quality Education)

A prompt-built AI chatbot that helps Class 8–10 students who cannot afford tuition. Created for the Lenovo AI Internship Capstone Project.

**Live chatbot:** https://vdk-viber-runtime-prod.bot.botpress.host/edge/?botId=2a173c4c-3e4a-4101-9e1f-6a263cee5275

## Problem statement
Many students cannot clear their doubts or practise with feedback outside class, especially when coaching is costly or far away. Weak basics in maths and science make later chapters harder and can lower confidence.

## Objective
To give students free, simple and friendly study help, supporting UN Sustainable Development Goal 4.

## Features
- **Simple explanations** with one everyday example
- **Language matching** in English, Hindi or Hinglish
- **Quiz on request:** 5 questions, one at a time, with score and mistake explanations
- **7-day study plan** based on weak topics, listed Day 1 to Day 7
- **Free resources** such as NCERT books and DIKSHA
- **Safe scope:** refuses unrelated topics, admits uncertainty and asks for no personal details

## How it works
1. The student greets the bot or asks a question.
2. The bot checks its FAQ knowledge base.
3. It explains the answer with an example.
4. It asks whether the student wants a quiz.
5. After the quiz, it shows the score and explains mistakes.

## Technology stack
| Part | Technology |
|---|---|
| Chatbot platform | Botpress |
| Building method | Natural language prompts (vibe coding) |
| AI | Generative AI and NLP through Botpress |
| Knowledge base | 6 FAQs |
| Channel | Botpress Webchat |

## Knowledge base topics
Atoms, molecules, conservation of mass, the mole, Newton's laws of motion and linear equations.

## Try these prompts
- `Explain Newton's second law`
- `What is one mole?`
- `मुझे परमाणु और अणु का अंतर समझाओ`
- `I am weak in algebra. Make a 7-day study plan.`

## Test results
| Test | Result |
|---|---|
| Explanation and quiz offer | Pass |
| 5-question quiz with score | Pass |
| 7-day study plan | Pass (after a prompt fix) |
| Off-topic question | Pass (refused politely) |
| Hindi question | Pass |

Tests were run on the draft. The quiz was tested on Newton's laws and the study plan on algebra.

## How to run
**Online:** open the live chatbot link above.

**Webpage:** download `index.html`, open it in a browser and click **Chat with StudyBuddy**.

**Rebuild:** create an agent in Botpress, give it the instructions in `prompt.txt`, add the questions and answers in `faqs.txt` as FAQs, test in Preview and publish.

## Repository structure
```
StudyBuddy/
├── README.md
├── index.html
├── prompt.txt
├── faqs.txt
└── screenshots/
```

## Screenshots
![Greeting](screenshots/1-greeting.png)
![Explanation](screenshots/2-explanation.png)
![Quiz score](screenshots/3-quiz.png)
![Study plan](screenshots/4-plan.png)
![Refusal](screenshots/5-refusal.png)

## Limitations
- The FAQ knowledge base covers only a few topics.
- AI answers can be wrong, so students should check them with textbooks or teachers.
- It needs an internet connection, and the Botpress free plan limits conversations.

## Future scope
- More subjects and chapters
- Voice input and more Indian languages
- WhatsApp or mobile app access
- Progress tracking for better revision suggestions

## Author
**Satyam Vishwanath Ghorpade**  
TY B.Tech, CSIT, RIT  
Email: Satyamghorpade96@gmail.com  
Lenovo AI Internship
