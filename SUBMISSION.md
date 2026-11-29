# Scaler × Flow submission guide — KhataVoice

The visible build requirements specify a working prototype (not a full product), a public GitHub repository, Docker Compose, a published port showing the app, no mandatory API keys or `.env` file, and approximately 300+ lines of your own code written during the hackathon. The screenshot also shows the heading “Demo video on YouTube.” It says a live link is optional and the submission is one-time, by November 30 at 11:59 pm. The detailed video rules and third required item are below the visible crop; read them in the official submission interface before submitting.

## 1. Judge startup checklist

- [ ] Install and start Docker Desktop (or Docker Engine with Compose).
- [ ] Extract the ZIP and open the **inner `KhataVoice` folder** containing `docker-compose.yml`.
- [ ] Ensure there is no `.env` file and no required API key.
- [ ] Run `docker compose config` to check resolved configuration.
- [ ] Run `docker compose up --build -d`.
- [ ] Run `docker compose ps` and check the service is running/healthy.
- [ ] Open `http://localhost:3000` in Chrome or Edge. Verify the actual KhataVoice home screen appears.
- [ ] Open the Demo phrases panel. Select Hindi, choose the ₹200 Ramesh credit example and use the labelled simulated spoken yes. Verify Ramesh's balance increases from ₹1,250 to ₹1,450 on a fresh ledger.
- [ ] Check Telugu and Tamil examples, daily totals, manual entry, and the synthetic UPI risk warning.
- [ ] Check actual microphone, spoken replies and offline/reconnect behavior on the presentation device. Browser speech support varies; the labelled demo and touch entry work without a cloud key.
- [ ] Run `npm test` (requires Node 22.16 or later) for the automated checks.
- [ ] Stop with `docker compose down`.

## 2. GitHub repository

Create a public, empty repository called `KhataVoice` in your own GitHub account. From the extracted project folder, run:

```bash
git init
git add .
git commit -m "Build KhataVoice hackathon prototype"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/KhataVoice.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username. Sign in when prompted. Verify in a private browser window that the repository is public and the root contains `Dockerfile`, `docker-compose.yml`, `.env.example`, `README.md`, and the application files. Never commit API keys, `.env`, SQLite databases or real customer data. The repository is not created or published by this package.

**Original-code requirement:** This package is AI-assisted starter/reference implementation, not evidence that you personally wrote code during the event. It contains more than 300 first-party JS lines, excluding bundled libraries, but line count alone does not establish authorship or compliance. Review the event's AI-assistance rules, personally implement and test substantive changes during the hackathon, and accurately disclose assistance if required. Do not misrepresent generated code as your own work. Keep an honest Git history.

## 3. Suggested demo video outline (approximately 2 minutes; follow actual rules)

- 0:00–0:15: Show the problem: busy kirana owners need hands-free bookkeeping in familiar languages.
- 0:15–0:45: Show actual application. Speak or clearly label a simulated Hindi transaction, review the ₹200 confirmation card, save, show the updated customer balance.
- 0:45–1:05: Switch to Telugu or Tamil; show voice query and daily summary.
- 1:05–1:25: Show the suspicious UPI synthetic example; explain that a screenshot cannot establish settlement.
- 1:25–1:45: Show offline touch entry and sync after reconnection, if tested successfully.
- 1:45–2:00: Show the Docker quick start, state that no key is needed for core demo, and explain the proposed pilot and limitations.

Upload the real screen recording to YouTube with visibility allowed by the actual rules and verify that judges can open it. Do not claim simulated speech, screenshot metadata or proposed pilot targets are actual live recognition, fraud detection or field results. No video has been recorded or uploaded by this package.

## 4. Before final one-time submission

Use the real public GitHub URL, real YouTube video URL, and the remaining item required in the complete submission form. A live app link is optional according to the visible screenshot. Double-check the full requirements and deadline before clicking Submit. No public deployment is necessary for Docker evaluation; this prototype has no authentication and should not handle real data on a public host.

## Verification status

The direct Node entrypoint, key-free startup, static files and SQLite persistence are covered by automated tests. Compose syntax was parsed; Docker itself was not available in the build environment. Local browser navigation was blocked by the environment. Run the manual judge checklist above before submitting.
