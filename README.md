# Elf Court 🧑‍⚖️

Bring a petty dispute. An elf judge rules on it, out loud.
Built during Fly.io Hack-mas 2026.

> "My flatmate ate my leftovers. Again."

## How it works
1. Tap the red button and complain (up to 30 seconds), or type it.
2. Deepgram turns your voice into text.
3. Gemini, as the judge, returns a case name, ruling, silly penalty and precedent.
4. Deepgram reads the verdict aloud. If that fails, the browser's voice takes over.
5. Copy the verdict and share it.

## Precedent
The court saves past case names and rulings on the Sprite's disk (up to 50)
and shows the judge the latest 10, so it can cite earlier cases.

## Built on Sprites
- Runs as a Sprite service.
- Gemini and Deepgram are reached through Sprites connectors, so no API keys
  are in the code or on the Sprite.
- One Python file, standard library only.

## Run your own
1. Create a Sprite and give it access to a Gemini and a Deepgram connector.
2. Copy `court.py` to `/home/sprite`.
3. Start it:

       sprite-env services create web --cmd "$(which python3)" --args /home/sprite/court.py --env "PASSCODE=yours" --http-port 8080

4. Make the Sprite URL public.

## Good to know
- Please don't use real names: cases are shared with later visitors.
- The judge is instructed not to joke about harm or real distress.
- A passcode protects the API quota.
