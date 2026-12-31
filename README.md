# Family Health Room

A website with English text and a Hindi voice, where visitors first choose patient or family and their languages. Patients get spoken, animated medicine explanations, a daily AI check-in, five quick questions, a health history and a home remedy checker. Family far away gets a page of the day's updates. Text and voice can each be switched to Hindi, English or Spanish.

## Run it
No build step. Serve this folder and open it, for example `python3 -m http.server`, then http://localhost:8000. It also runs on GitHub Pages.

## Files
| File | What it holds |
|---|---|
| `data.js` | All text in three languages, the five questions, the four medicines and their sources |
| `scenes.js` | The animated scenes and drawings |
| `app.js` | Chat, animation player, voice, photo reading, survey, family summary |
| `qrcode.js` | [qrcode-generator](https://www.npmjs.com/package/qrcode-generator) 1.4.4, MIT licence |

## How the chat builds an animation
The AI gets the medicine facts and a list of 15 scenes. It returns which scenes to show, in what order, with a short caption for each. The page checks the scene names, plays them and reads the captions aloud. With no AI, a written story for each medicine plays instead.

## Safety
- Symptoms such as dizziness or chest pain are checked in the page itself, before any AI, and put on the family page at once.
- Questions about stopping, skipping or changing a dose always go to "ask your doctor" and are saved for the next visit.
- Combination products are never treated as the single medicine with the same brand name.
- Home remedies are checked against a short sourced list first, and the list overrides the AI. The AI may only say "fine" when it found a trusted source; otherwise the answer is "unknown".
- Health history an elder adds is visible to everyone in the room and is sent to the AI for context.
- Medicine facts are paraphrased from MedlinePlus. Have a clinician and a native speaker check them before real use.

## What needs what
| Feature | On claude.ai | Any other host |
|---|---|---|
| Animations, survey, summary, alerts | Yes | Yes |
| AI answers, reading a photo | Yes | No, uses built-in answers and a pick list |
| Room shared between devices | Yes, for invited people who are signed in | No, one browser only |

Joining without an account from any phone needs a small server and is not built yet.
