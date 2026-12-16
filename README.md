# Patient message routing with Python and Groq

An independent prototype built while preparing for an Oviva working student role. It assigns a message to one of five queues and drafts a reply for review. It does not send replies or connect to a patient system.

**Start with [the evaluation results](results.csv)** to compare expected and predicted labels. Then open [agent.py](agent.py) to see how the prompt handles overlapping requests.

## A case that changed the prompt

“I want to change my coach, this one doesn't understand me” was classified as a scheduling request. The word “change” was a plausible source of confusion. The revised prompt distinguishes a complaint about a coaching relationship from a request to move an appointment.

The recorded score went from **16/17 to 17/17** after that edit. The same examples informed the prompt and the evaluation, so this measures regression on a small English/German test set. It cannot establish accuracy on unseen messages or clinical safety.

## Run the evaluation

Use Python 3 and a Groq API key. The following commands run in Bash from the repository root.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
read -rs -p "Groq API key: " GROQ_API_KEY
export GROQ_API_KEY
python agent.py
unset GROQ_API_KEY
```

Running the script sends the test messages to Groq and **overwrites results.csv**. Use synthetic examples only. API usage may incur charges. To inspect the saved run offline, open the CSV directly.

## How to read the output

- The model (`openai/gpt-oss-20b`) returns a category, confidence estimate and draft reply as JSON.
- The evaluation compares category labels. The CSV records each message, both labels, correctness and confidence. It does not score reply quality.
- Confidence comes from the model itself. A separate held-out set and human review would be needed to evaluate escalation decisions.
