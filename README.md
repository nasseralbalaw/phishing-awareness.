# Cybersecurity Lab — Interactive Experiments
A single-file training website (`index.html`) for the workshop **"Cybersecurity and Data Protection"**, part of the Digital Readiness Project for the Non-Profit Sector. Participants use it on their phones. It needs no server, and once the page has loaded it needs no internet connection. The fonts and the QR code library are built into the file.
## Two languages
## Publishing on GitHub Pages
1. Go to github.com and click **New repository**. Name it, for example, `cyber-lab`, set it to **Public**, then click **Create repository**.
2. Click **uploading an existing file**, drag in `index.html`, `README.md` and `README.ar.md`, then click **Commit changes**.
3. Open **Settings → Pages**. Under **Source** choose **Deploy from a branch**, select branch `main` and folder `/ (root)`, then click **Save**.
4. After a minute or two the site is live at `https://your-username.github.io/cyber-lab/`

## On workshop day

- Open the link on the projector and tap **«رمز الدخول»** (access code) at the top of the page. A large QR code appears, and participants scan it to open the lab on their phones.
- The ten experiments:

| # | Experiment | Theme | Fits in the agenda |
|---|---|---|---|
| 1 | Suspicious Inbox | Risks & threats | After the "Spot the Phishing" activity |
| 2 | Anatomy of a Phishing Email | Risks & threats | With the "How to spot a phishing message" slide |
| 3 | Link Detective | Risks & threats | Theme 1 |
| 4 | Inside a Phishing Page | Accounts & platforms | Theme 3 |
| 5 | A Call from "Tech Support" | Social engineering | Theme 1 |
| 6 | A Message from "the Director" | Social engineering | Theme 1 / "Athar" case study |
| 7 | Classify Your Organization's Data | Data protection | After the "Classify Your Data" activity |
| 8 | The First Minutes After a Breach | Incident response | With the "Athar" case study |
| 9 | A Day in Sara's Life (story scenario) | All themes | Closing exercise, or with the practical application |
| 10 | Dare to Click | Risks & threats | Theme 1, a strong opener for the phishing section |

- Each participant's score is saved only on their own phone. When they finish all ten experiments, they see their overall level.

## The story scenario: "A Day in Sara's Life"

Participants follow Sara, the volunteer coordinator at the "Athar" charity, through one working day. They face eight everyday situations: public Wi-Fi at a café, a USB stick found in the car park, a stranger at the door, a password request from a colleague, an unlocked screen, a QR code poster, taking sensitive files home, and posting a team photo. Each decision changes the organization's security meter, and the day ends one of three ways depending on their choices.

## "Dare to Click" and the trainer's trap link

In experiment 10, participants scroll through everyday messages and links. Opening a trap link triggers a dramatic "your device has been hacked" screen with a flash, an alarm sound, vibration and a fake terminal that shows their real device type, browser, language and time. A few seconds later a panel explains that it was a drill, what the real link would have done, and the clues they missed.

**Trainer's trap link:** add `#certificate` to the end of the site address, for example:

`https://your-username.github.io/cyber-lab/#certificate`

Share it in the workshop WhatsApp group before the session as "attendance certificate link". Anyone who opens it gets the same takeover screen, then lands in the lab. `#photos`, `#gift` and `#trap` also work. Tell participants at the start of the session that it was a drill: nothing is collected, and the device details are read only on their own phone.

## Notes

- Every organization, phone number and link in the experiments is fictional. The phishing page does not accept typing and sends no data anywhere.
- To edit any text, open `index.html` on GitHub, click the pencil icon ✏️, find the text, change it, then click **Commit changes**.
