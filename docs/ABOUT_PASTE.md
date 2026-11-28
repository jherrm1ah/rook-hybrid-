## The problem

Billions of people now use AI, but most of them **pay for it with their privacy**. Every question, every client's name, every email address and every line of company code is sent to a server far away, even when a small model on their own computer could have answered. For small businesses in places like Nigeria it is worse: every request costs money, every answer needs a strong connection, and a customer's private details end up somewhere they never agreed to.

And when AI helps, it usually just **tells** you what to do, then leaves you alone with a long list of steps.

ROOK solves both: it **thinks on your device first**, and it **does the task with you**, watching your screen step by step.

## What ROOK prevents

- **Leaking people's details.** Names, emails, phone numbers and account numbers are hidden on your device before anything reaches the cloud.
- **Confident wrong answers.** Gemini Nano grades its own answer; if it's unsure (fresh facts, tax, law, medicine), ROOK asks a stronger cloud model instead of guessing.
- **Paying for questions your computer can answer.** Everyday requests cost nothing.
- **Being stuck when the internet drops.** ROOK keeps working offline.
- **Following AI blindly.** You stay in control and see every step: ROOK never clicks for you, and you can check exactly what the cloud saw.

## Things ROOK does with you, while you watch

- **Code with you, and help you understand it.** Share your editor and ask "what does this function do?" or "why is this failing?". ROOK reads the code on your screen, explains it line by line in plain words, and tells you exactly what to change and where. You make the change yourself, so you learn how your code works instead of copying something you don't understand.
- **Text someone.** "Remind Tunde about the invoice, politely." Gemini Nano drafts it on your device, with Tunde's name and number never sent anywhere. You read it, change a word if you like, and send it.
- **Fill in a form or set up an account.** ROOK sees the page and tells you the next field and what to type, one step at a time.
- **Understand anything on your screen.** A confusing bill, an error message, a chart: tap Look and ROOK explains it.

## Wow facts about ROOK

- **The AI checks its own homework.** Gemini Nano writes an answer, then grades it on your device. Only if it's unsure does the cloud get involved.
- **The cloud never sees your secrets, and you can prove it.** "What the cloud saw" shows, side by side, what you wrote and what the cloud actually received: `[NAME_1]`, `[EMAIL_1]`, never the real thing.
- **Unplug the internet and it keeps thinking.** Gemini Nano runs entirely inside Chrome.
- **It floats over everything.** ROOK becomes a small bird on top of every tab and app, ready when you need it.
- **The bird is alive.** It moves the way ROOK is working: thinking, checking, guarding your details, drafting. You know what it's doing without reading a word.
- **It's honest about itself.** Every answer shows where it ran (your device or the cloud), how sure it was, and how long each step took.

## Inspiration

Most AI assistants send everything to the cloud: the names, emails and phone numbers of the people you work with, and every small question, even ones a model on your own computer could answer. For small businesses in places like Nigeria, that means paying for every request, needing a strong connection, and trusting a server with customers' private details.

We wanted an assistant that behaves like a careful person: handle what you can yourself, ask for help only when you're unsure, and never share more than you need to.

## What it does

ROOK is an AI assistant that runs Gemini Nano inside Chrome and uses the cloud only when needed.

It doesn't just tell you what to do. **It does the task with you.** With your permission, ROOK watches your screen and guides you step by step ("click Settings, now type the invoice number here"), checking each step as you go. It's like a patient colleague sitting next to you.

- **Do it with you (Follow).** Share your screen and ask for help with any task: filling a form, setting up an account, finding a setting. ROOK sees what you see and tells you the next click or the next thing to type, one step at a time. You stay in control: ROOK never clicks for you, and you can stop sharing at any moment.

- **Device first.** Everyday requests are answered on the device by Gemini Nano: private, fast and free. Simple calculations are answered instantly without any AI.
- **Self-check.** After answering, Gemini Nano grades its own answer on the device. If it is confident, the cloud is never called. If it is unsure (fresh facts, expert topics, hard reasoning), ROOK asks the cloud model to improve the answer, and you can still see the device's first answer.
- **Privacy Shield.** Before anything goes to the cloud, ROOK replaces emails, phone numbers, card and account numbers on the device, and Gemini Nano finds people's names and addresses. The cloud sees placeholders like [NAME_1]; ROOK puts the real details back into the answer locally.
- **What the cloud saw.** Every cloud answer can show, side by side, what you wrote and exactly what the cloud received. Privacy you can check, not just a promise.
- **How.** Each answer shows the route it took: device, self-check score, shield, cloud, and how long each step took.
- **Offline.** If the connection drops, ROOK keeps answering on the device.
- **Research.** Questions that need the live web use the cloud model with Google Search grounding, with sources, and Gemini Nano writes a short summary card on the device.
- **Look.** Share a window and ROOK explains what's on it; a scan line shows exactly what it captured.
- **The living ROOK.** The ROOK bird moves the way ROOK is working (thinking, checking, guarding your details, drafting), so you always know what's happening without reading status text.
- **Speak instead of typing**, using Chrome's on-device speech recognition when it's available.
- **Scan and Record.** Take a photo with the camera, or turn a voice note or meeting into notes and action items.
- **Projects.** Notes (goals, tone, prices) that ROOK reads with every question in that project; kept on the device and cleaned by the shield.
- **Research reports** with section tabs, tables, numbered sources, and a summary card and follow-up questions written by Gemini Nano on the device.
- **Result cards.** Research results emerge as cards beside the report, each joined to its section by a line.
- **Float.** ROOK becomes a floating icon on top of every tab and app (Document Picture-in-Picture). One tap on Look captures the page you're on; tap the bird to open ROOK.
- **Saved chats, on this device only.** History never leaves the browser.
- Three modes: Auto, Private (never leaves the device) and Cloud.

## How we built it

- **Firebase AI Logic hybrid inference** (Firebase JS SDK, `firebase/ai`) with several models from one setup:
  - `PREFER_ON_DEVICE` for everyday answers, falling back to the cloud when Gemini Nano isn't available
  - `ONLY_ON_DEVICE` for Private mode, the self-check grader and the shield's name finder
  - `PREFER_IN_CLOUD` for long inputs and for improving answers the device wasn't sure about
  - the cloud model with Google Search grounding for research
- **Structured output on the device.** The self-check and the name finder use Gemini Nano with a JSON `responseConstraint`, so the device returns a reliable confidence score and lists of names.
- **`inferenceSource`** from the SDK tells us where each answer actually ran, so the badge is never a guess.
- **Firebase App Check** with reCAPTCHA Enterprise protects every call.
- React, TypeScript and Vite; hosted on GitHub Pages; tests with Node's test runner; GitHub Actions for checks and publishing.

## Challenges we ran into

- Deciding when a small model's answer is good enough. We made Gemini Nano grade itself with a strict rubric and a constrained JSON reply, and tuned the threshold so it escalates for fresh facts and expert topics but not for everyday writing.
- Keeping privacy intact during escalation: the device's draft answer also goes to the cloud for improvement, so the shield cleans it with the same placeholders as the question.
- Telling phone numbers apart from card numbers (we added a Luhn check).
- Handling the cloud failing gracefully: ROOK retries once, then keeps the on-device answer instead of showing an error.

## Accomplishments that we're proud of

- The "What the cloud saw" view: anyone can verify that their private details never left the device.
- An assistant that keeps working with no internet at all.
- Every answer is honest about where it ran and why.

## What we learned

Hybrid AI is not only "device or cloud". The most useful pattern is a conversation between them: the device drafts, judges itself, protects your data, and asks the cloud for help only when it's needed.

## What's next for ROOK

- Learning from you: when you press Improve, ROOK adjusts how confident the device needs to be.
- Shield for documents and images, not just text.
- Bringing the same device-first approach to the ROOK desktop app.

## Disclosure

Everything here was written for this hackathon, with the help of AI coding assistants, as the rules allow. Open-source libraries: React, Vite, TypeScript and the Firebase JS SDK. Licensed under Apache 2.0.

