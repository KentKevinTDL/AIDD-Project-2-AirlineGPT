# AirlineGPT: Conversational Assistant with Face Verification

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![Rasa](https://img.shields.io/badge/Rasa-3.4.5-5A17EE?logo=rasa&logoColor=white)
![DeepFace](https://img.shields.io/badge/DeepFace-Face%20Verification-0A9EDC)
![Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab&logoColor=white)

AirlineGPT is an airline customer-service chatbot built with **Rasa**. It answers common passenger questions, such as check-in, baggage allowance, seat booking, departure gates and restricted items. It also verifies a passenger's identity by comparing a live photo with their passport image using **DeepFace**.

🎥 **[Watch the demo](demo/AirlineGPT_demo.mp4)** (about 4 minutes)

---

## Features

**Conversational assistant (Rasa)**
- The bot recognises 23 intents with Rasa's DIET classifier, combined with the memoization, TED and rule policies.
- Covered topics: check-in, luggage limits, cancellations and cancellation policy, take-off and landing times, travel time, departure gates, restricted items, and seat booking in Economy or Business, including upgrades.
- Multi-turn flows: for example, the bot asks for your destination (US or Canada) before telling you the departure gate, and asks for the travel class and number of seats before confirming a booking.

**Passenger verification (DeepFace)**
- 1:1 face verification compares the passenger's current photo with their passport photo, looked up by passport number.
- Facial emotion analysis on the same photo is included as an extra security check.
- A custom Rasa action (`verify_the_passenger`) connects verification to the chat flow.

### Example conversation

```
User: hi
Bot:  Hey! Welcome to our Air line, I'm AirlineGPT, How may i help you?
User: where is my departure gate
Bot:  Please confirm your destination. Is it to US or Canada?
User: US
Bot:  Departure gate for passengers who are traveling to US is gate No.A12
```

---

## Project structure

```
AIDD-Project-2-AirlineGPT/
├── notebooks/
│   └── AirlineGPT_chatbot.ipynb   # Rasa training data, model training, chat tests, face verification
├── demo/
│   └── AirlineGPT_demo.mp4        # Screen recording of the working system
├── docs/
│   ├── sprint_plan.xlsx           # Scrum sprint plan (4 sprints) with stand-up notes
│   └── test_plan.xlsx             # Test plan with expected and actual results
├── requirements.txt
└── README.md
```

---

## Getting started

The notebook was built for **Google Colab**. Rasa 3.4.5 is pinned for compatibility with Colab.

1. Open `notebooks/AirlineGPT_chatbot.ipynb` in Colab and select a GPU runtime.
2. Run the cells in order. They:
   - install Rasa and its dependencies
   - create a Rasa project
   - write `config.yml`, `nlu.yml`, `stories.yml` and `domain.yml`
   - train the model
   - start an interactive chat
3. For face verification, put the passport photos and current photos in two Google Drive folders, `PP image/` and `Current image/`, named `<passport_number>.jpg`. Then update the paths in the verification cells.

---

## Development process

The project ran over four Scrum sprints:

| Sprint | Goal |
|---|---|
| 1 | Research Rasa and build the core chatbot (intents, stories, responses) |
| 2 | Integrate face recognition with DeepFace |
| 3 | Review, refine and prepare the presentation |
| 4 | Final testing and submission |

The [test plan](docs/test_plan.xlsx) covers setup, training, conversations and face verification. Every test case with a recorded result passed.

---

## Tech stack

Python · Rasa Open Source · Rasa SDK · spaCy · DeepFace · dlib · OpenCV · Google Colab

---

## Future work

- Connect to a real flight database or API so the bot can give live flight status and manage actual bookings.
- Run verification against a camera feed instead of stored images.
- Deploy the bot behind a web or messaging interface using Rasa channels.
- Add multilingual support.
