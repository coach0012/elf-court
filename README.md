# Elf Court 🧑‍⚖️

**Bring a silly argument/Complaint/Problem or Question . An elf judge rules on it, out loud.**

> "My flatmate ate my leftovers. Again."
>"I don't have money"
>"I have depression"
>"somebody stole phone from me"

Built during Fly.io Hack-mas 2026.

## Try it
1. Enter the passcode.
2. Tap the red button and complain, or type your complaint.
3. Hear the verdict and copy it to share.

## What happens behind the scenes
| Step | What it does | Service |
|---|---|---|
| 1 | Turns your voice into text | Deepgram |
| 2 | Finds similar past cases | Pinecone |
| 3 | Writes the case name, ruling, silly penalty and precedent | Gemini |
| 4 | Reads the verdict aloud | Deepgram |
| 5 | Saves a certificate | Box |
| 6 | Remembers the new case | Pinecone |

## A court that remembers
Pinecone matches cases by meaning, so "my roommate ate my food" can bring up
an earlier leftovers case. If Pinecone finds nothing or is unavailable, the
judge uses the latest 10 cases saved on the Sprite.

## Built on Fly.io Sprites
- One Python file using only the standard library, run as a Sprite service.
- All four services are reached through Sprites connectors, so no API keys are
  in the code.

## Run your own
1. Create a Sprite and give it Gemini, Deepgram, Box and Pinecone connectors.
2. In Pinecone, create an index named `elf-cases` with a string field
   `chunk_text`, embedded with `llama-text-embed-v2`.
3. Copy `court.py` to `/home/sprite` and start it:

       sprite-env services create web --cmd "$(which python3)" --args /home/sprite/court.py --env "PASSCODE=yours" --http-port 8080

4. Make the Sprite URL public.

## Good to know
- **No real names, please.** Complaints are stored in Pinecone, and past cases
  can appear in later verdicts.
- The judge is told not to joke about harm or real distress.
- The passcode protects the service quotas.
