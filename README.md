# Reading the Weather

A browser game for the Organization Theory session on organization and environment. Students act as Novo's executive team for four quarters. Each student reads a few signals privately on their phone and records their own reading of the environment; the team then discusses and records a joint reading and its moves on one shared device. Because the game knows the true environment, it measures how accurately students and teams perceive it.

Files:

- `index.html` is the game. Briefings, signals, moves, scoring and tests are at the top of its script, under "SETTINGS" and "CONTENT".
- `dashboard.html` is for you: session codes, unlock codes, the debrief and the research exports. It shows the true environment, so never link to it from the game.

No server is needed. The devices stay in step through codes, and submissions go to a Google Form.

## Put it online with GitHub Pages

1. On GitHub, click **New repository**. Name it `Weather`, make it **Public** (Pages needs this on a free account), and create it.
2. Click **Add file**, then **Upload files**. Drag in `index.html`, `dashboard.html` and `README.md`, and click **Commit changes**.
3. Go to **Settings**, then **Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and click **Save**.
4. After a minute or two the game is at `https://equalisandum-cloud.github.io/Weather/` and the dashboard at `https://equalisandum-cloud.github.io/Weather/dashboard.html`.

To change a setting later, open `index.html` on GitHub, click the pencil icon, edit, and commit. Pages updates within a minute or two.

## Collect the data with a Google Form

Without a form, every device keeps its own data and can download it ("Download this device's data" at the bottom of each screen). The dashboard reads those files. For a class, a form is far easier:

1. Create a new Google Form (separate from Nightcap's) with one question of the type **Paragraph**, for example "Submission". Turn off "Collect email addresses".
2. In the form's menu choose **Get pre-filled link**, type anything in the answer, and copy the link. It contains `entry.` followed by a number: that is the `entryId`.
3. The `action` is the form's address with `/viewform` replaced by `/formResponse`.
4. In `index.html`, put both in `googleForm` in the settings, for example `googleForm: { action: "https://docs.google.com/forms/d/e/XXXX/formResponse", entryId: "entry.123456789" }`.
5. In the form, under **Responses**, link it to a Google Sheet.

Getting the data into the dashboard, two ways:

- **Private (recommended for research data):** in the Sheet, choose File, Download, Comma-separated values, and load the file in the dashboard under "Files".
- **Quick, during class:** share the Sheet with "anyone with the link can view" and paste the link into the dashboard. Anyone with the link can then see the submissions. They contain no names, but turn the sharing off after class.

Optional: to see session, team, member, kind and consent as separate Sheet columns, add five short-answer questions to the form, find their entry IDs the same way, and put them in `googleFormColumns`.

Test the form with one full run before class (see below).

## Test it yourself

Open the game with `?test` at the end of the address. A bar at the bottom then shows the unlock codes, so you can play the team device and a phone in two browser windows without retyping. A full test:

1. In the dashboard, click **Make a new code**.
2. In one window open `.../Weather/?s=YOURCODE&test`, choose **Team device**, and pick 2 players.
3. In two more windows (or your phone), scan the QR code or open the join link, and choose member numbers 1 and 2.
4. Play one quarter, check the data arrives in the Sheet, and load it into the dashboard.

## Running a session (about 2 hours)

| Time | What happens |
| --- | --- |
| Before | Make a session code in the dashboard. Put the code and the game link on the projector. Remind students to bring charged phones. |
| 0:00–0:15 | One device per team opens the link and chooses **Team device**. Students join on their phones (QR code on the team device), answer the research question and the warm-up test. |
| 0:15–1:25 | Four quarters of about 17 minutes: briefing (2), individual reading on phones (4), team discussion and decision (8), reveal and phone feedback (3). |
| 1:25–1:35 | Final test and reflection on the phones. Team devices submit their result, and every device saves its record for the portfolio (see below). |
| 1:35–2:00 | Debrief from the dashboard (see below). |

Tell the class at the start: keep your phone to yourself until you have locked your reading, then read your signals aloud in the discussion. Walk through "How the score works" on the team device's start screen: students should know that slack has value and that unneeded moves cost something, but not which moves will pay off. Keep the theory behind those rules (organizational slack, the attention-based view) for the debrief.

If a team device crashes, open it again in the same browser: the game resumes. If that fails, the dashboard shows each team's unlock codes so the phones can continue.

Students playing alone choose **Play alone**. Everything runs on one device, and they skip the team discussion.

## The debrief

Load the data in the dashboard, choose the session, and click **Present**. This hides everything except the debrief, in large type for the projector. Seven steps, each with an explanation for the room, questions, and collapsed notes for you:

1. **Where you thought you were.** Every team's path against the true environment, and how far off each team was per quarter.
2. **The false alarm.** Every student's quarter-2 reading as a dot, coloured by the hand they were dealt, and which teams spent slack on lobbying.
3. **Did discussion help?** For each team, the average member's error, the best member's error and the team's error.
4. **Naming the uncertainty.** The designed type of uncertainty each quarter against what teams and students chose, and how many moves fitted it.
5. **Structure and slack.** Who committed to an integrator or acquisition, when, and what it did to their slack.
6. **Leaderboard.** Two rankings: best readers (closest to the true environment over the four quarters) and best final score (market position plus reading bonus plus slack bonus). A button switches between this session and every session and year loaded into the dashboard. Show it after the analysis, so the discussion is about reading the environment rather than points.
7. **Takeaways for your portfolio.** Four findings from this class, written out with the numbers, set against Daft, Milliken, Daft and Weick, and groups as information processors, and the portfolio prompt.

The tables further down the dashboard ("Analysis") are for you and the research rather than the room.

## Records for the portfolio

At the end, each device offers a record that students can print, save as a PDF (the print dialogue offers this on laptops and phones) or save as a file:

- **Team record** (team device): the team's reading against the true environment each quarter, the designed and chosen type of uncertainty, every move with its reason, contract partner and forecast, disagreements, what happened, the scoring, and which signals each member held and whether they were true.
- **Personal record** (each phone): the student's own readings against the true environment, how they judged each of their signals and what it turned out to be, their reflections, and their test scores. Solo players get both parts in one record.

Both end with a note that the record belongs in an appendix, which does not count toward the character limit, and with the suggested analysis in `portfolioPrompt` (in the settings of `index.html`; the dashboard's last debrief step shows the same text from `PORTFOLIO_PROMPT`, so change both together). Ask one student per team to share the team record with the others.

The personal record lets a student show in the individual exam paper where their own reading differed from the team's, which also supports the individual assessment.

If Assignment 2 is normally submitted before the environment session, move its deadline to after the game, or use the records in a later assignment and the final paper.

## How the game works

**Each quarter, on every phone.** The student sees the board's question and two signals (out of six that exist for that quarter). For each signal they judge the kind of claim (fact, interpretation or rumour) and the weight they give it. They then rate the environment's complexity and rate of change (1–6), name the main type of uncertainty (state, effect or response; Milliken, 1987), give their confidence (1–5) and lock the reading.

**Then, on the team device.** The team discusses, records a joint reading, and chooses up to two moves paid from slack (start 8, +2 per quarter). Each quarter's event then raises or lowers the team's market position, depending on whether its moves prepared it.

**Spending has consequences.** Buffering, contracts and lobbying cover the quarter they are bought and the next. If one is not needed in either quarter, it costs 1 market position (stock written off, minimum volumes paid, or public criticism of the lobbying). Structural moves cost 1 slack per quarter once in effect. Slack kept to the end is worth 1 point per 2 slack. Doing nothing therefore has real value, and buying moves indiscriminately does not pay: in simulations, doing nothing and spending everything on poorly aimed moves both end around 0 before the reading bonus, while careful play ends around 10. Structural moves (integrator, acquisition) work from the next quarter and cost 1 slack per quarter afterwards. A boundary spanner gives the team an Insider card from the next quarter. Forecasting answers one yes/no question about the next quarter. The team also records why, and whether it disagreed.

**Before the reveal.** The team device pauses while each student answers one question privately on their phone: whose view shaped the team's reading most this quarter (a member number, or "no one: it was shared"). Answering before the reveal keeps the answer free of the outcome.

**Reveal.** The team device shows what happened, the score, which signals each member held and whether they were true, and a four-character code. Typing the code on a phone shows that student the truth of their own signals and opens the next quarter. The true environment itself is only shown at the end.

**End.** The team sees its readings against the true environment, its market position, a reading bonus (+1 for each quarter within 2 points), a slack bonus (+1 per 2 slack kept), the final score (the sum of the three), and answers a team consent question. Each student takes the final test, writes three short reflections and rates the game.

## Randomization

Nothing is assigned by hand. Everything follows from the session code, the team code (made at random by the team device) and the member number:

- **Which signals each student gets.** Over the four quarters, every student receives one clean hand (two true signals), two mixed hands (one true, one partly true or noise) and one noisy hand (no true signal), in a random order. Information quality therefore varies within each person and is balanced across quarters, independent of team size.
- **Which test form comes when.** The three parallel test forms (A, B, C) are given in a random order across warm-up, final test and follow-up, so form difficulty is not confounded with time.

This works for any team size from 1 to 8. Larger teams simply hold more of the six signals between them.

## Individual follow-up later in the course

Open `.../Weather/?retest` in a later session. Each student answers on their own phone. If they use the phone they played on, the codes are filled in and they get the third form of their own order. Otherwise they get form C.

## Research design

### Question and contribution

When student teams read an organization's environment, whose reading wins: the best-informed member's, or the most confident member's? And do teams learn, over repeated rounds with feedback, to weight information by its quality?

Whether groups correct or amplify individual distortions is not a useful question on its own: the literature's answer is that it depends (Kerr, MacCoun & Kramer, 1996; Becker, Brackbill & Centola, 2017). The design's distinctive feature is that the quality of each member's information is randomized, so it varies independently of their confidence and persuasiveness. In real teams the two are usually confounded. That makes it possible to test competing predictions: groups adopt correct answers when they can be demonstrated (Laughlin & Ellis, 1986), but reading an unfolding environment has low demonstrability; groups follow confident members (Price & Stone, 2004), which helps only when confidence tracks competence (Bahrami et al., 2010); and information held by one member is often lost in discussion (Stasser & Titus, 1985; Lu, Yuan & McLeod, 2012).

The link to management education: business schools rely heavily on team-based case analysis, and teach environmental analysis as if the environment could simply be read. If student teams follow loud signals or confident members rather than the best information, that bears on how both are taught. Feedback adds a learning question: because hands are random, a member who was right last quarter is no more likely to be right now, so a team that learns to trust a track record learns the wrong lesson. The theoretical frame is organizations as interpretation systems (Daft & Weick, 1984) and perceived environmental uncertainty (Milliken, 1987; Sund, 2015). AMLE asks for theory-driven studies with business students as the sample; the course meets the sample criterion.

### Design

Individual-then-team judgment, repeated over four quarters, with information quality randomized within each person.

| Level | Observations per year (≈25 students, ≈6 teams) |
| --- | --- |
| Student × quarter | ≈100 individual readings, each with two judged signals |
| Team × quarter | ≈24 team readings and decisions |
| Student | Warm-up, final test, follow-up, reflections, ratings |

### Hypotheses (to pre-register)

- **H1.** Students' perceptual error is larger when their hand contains fewer true signals. In quarter 2, noisy hands produce overestimation of change (the false alarm).
- **H2.** The team's reading lies closer to the reading of the member holding the most true signals than to the reading of the most confident member, and members nominate the best-informed member as most influential. (The competing prediction, from the confidence heuristic and low demonstrability, is the reverse.)
- **H2b.** The team's gain over its average member is larger when the best-informed member is also the most confident, which the random hands make happen by chance in some quarters and not in others.
- **H3.** Teams that identify the designed type of uncertainty choose moves that fit it more often.
- **H4.** Students' ability to classify claims and to weight true signals over noise improves across quarters, and their test scores improve from warm-up to final test and hold at the follow-up.

H1 is close to built into the game and serves mainly as a manipulation check. The contribution lies in H2 to H4.

### Measures (all recorded automatically)

- **Perceptual error:** the distance between a reading and the true environment, summed over complexity and change. Signed errors per dimension are also exported.
- **Diagnosis of uncertainty type:** whether the type matches the designed type for the quarter.
- **Source judgment:** whether each signal's kind of claim was classified as designed, and the weight given to true signals minus the weight given to others.
- **Group gain:** the average member's error minus the team's error, and the best member's error minus the team's error.
- **Influence, two ways:** each student's private nomination of whose view shaped the team's reading most, and, behaviourally, which member's individual reading the team's reading ended up closest to. Both are linked to that member's hand and confidence.
- **Fit of moves:** the share of moves that match the designed type of uncertainty, and the team's own diagnosis.
- **Tests:** three parallel 8-point forms (claims, uncertainty types, environment quadrant), each about a different firm, so they measure transfer beyond the game.
- **Controls:** team size, solo play, previous play, how closely the student follows Novo news, optional Belbin role, time taken.
- **Qualitative:** team justifications, disagreement notes and student reflections, exported under random codes for blind coding.

### Analysis plan

- H1 and H4 (learning across quarters): mixed-effects models with readings nested in students and teams, for example `error ~ hand + quarter + (1 | student) + (1 | team)`. Because the hand is randomized within each student and balanced across quarters, its coefficient is a causal estimate.
- H2: for each member and team-quarter, the distance between the member's reading and the team's reading, modelled on the member's number of true signals and confidence (both within the same model, with team-quarter effects). A negative coefficient on true signals that is larger than the one on confidence supports H2. Nominations give a second, perceptual measure of the same thing. H2b: group gain modelled on whether the best-informed member was also the most confident.
- H3: team-quarter models of move fit on correct diagnosis.
- Tests: paired change from warm-up to final test, with form fixed effects (the random form order lets you estimate form difficulty), and the delayed follow-up.

### Size and power, honestly

One class gives a solid within-person test of H1 and descriptive evidence for the rest. Team-level analyses (H2, H3) need more teams than one class provides. Plan for three cohorts (about 300 individual and 70 team readings) and treat the first year as a pilot: report it as such, and pre-register the hypotheses and analysis on OSF before the first confirmatory year. A second site would help both power and the single-instructor problem; the game is open, so a colleague elsewhere can run it with their own form and session codes.

### Threats to validity, and what addresses them

- **The true environment, the signal truth and the designed uncertainty types are the designer's keys.** Before the first confirmatory year, have two or three colleagues independently rate the briefings and signals, and report their agreement with the keys.
- **Feedback after each quarter** means students learn within the game. This is intended (H4), but it also means later quarters are not independent of earlier ones; quarter effects absorb part of it.
- **Teacher as researcher.** Research consent is separate from the game and the exam, answered individually, with no default. Analyse portfolio texts only with consent and blind second coding.
- **Contamination between teams** in the same room. Different random hands limit it; session is recorded.
- **Students reading the page source** could find the true values. Ask them not to, and treat it like reading ahead in a case.
- **Prior knowledge of Novo** could help accuracy. It is measured and can be controlled.

### Ethics and data protection checklist

- Ask RUC's data protection officer whether a Google Form is acceptable for this research data, or whether an approved tool (for example SurveyXact) should receive the submissions instead. Only `sendForm` in `index.html` would need to change.
- Give students a short written information sheet before the session: purpose, what is recorded, that names are never collected, that participation in the research is voluntary and has no effect on grades, how to withdraw, and how long data is kept.
- Replace `researchContact` in the settings with the name or email students should use to withdraw.
- Codes link a student's rows without names. Do not keep a list connecting codes to students.
- The research exports include only students who said yes, and teams whose final team answer was yes. Group-level measures in the team export use consenting members only.

## Data dictionary

Every submission is one JSON object with `game: "weather"`, `kind`, `cohort`, `contentVersion`, `session`, `team`, `member` (phones only), `role` and `ts`.

| kind | Sent by | Main fields |
| --- | --- | --- |
| `teamstart` | Team device, or solo | `n` players, `solo` |
| `pre` | Phone, after the warm-up | `consent`, `played`, `news` (0–2), `belbin`, `formOrder`, `hands` per quarter, `form`, `answers`, `score` (of 8), `sec` |
| `ind` | Phone, each quarter | `q`, `hand`, `cards` (id, truth, designed kind, label, weight), `cx`, `ch`, `type`, `conf`, `sec`, `consent` |
| `team` | Team device, each quarter | `q`, `cx`, `ch`, `type`, `conf`, `moves`, `cjTarget`, `fq`, `why`, `disagree`, `disNote`, `insider`, `slackStart`, `cost`, `slackEnd`, `delta`, `notes`, `position`, `secDecide` |
| `teamfinal` | Team device at the end | `consent`, `path`, `bonus`, `positionMoves`, `final`, `bought`, `cj` |
| `influence` | Phone, each quarter, before the reveal | `q`, `nominee` (member number, 0 for "shared"), `self`, `consent` |
| `post` | Phone, after quarter 4 | `form`, `answers`, `score`, `reflection` (three texts), `ratings` (learn, real, team; 1–5) |
| `retest` | Phone, later | `form`, `answers`, `score`, `consent` |

The dashboard's exports turn these into three tables: one row per student and quarter, one row per team and quarter (with the group-gain measures), and one row per student. The column names describe themselves.

## Changing the content

- Briefings, signals, events and Insider cards are in `QUARTERS`; moves in `MOVES`; scoring in `scoreQuarter`; tests in `FORMS`.
- Each quarter needs exactly six signals, three of them marked `T`, so every hand type can be dealt.
- If you change the true environment or the designed types, change `TRUTH` in `dashboard.html` too.
- Change `contentVersion` whenever you change content, and `cohort` every year. Both are stored with every row. Content version 2 introduced the slack bonus and the cost of unneeded moves; do not pool final scores or move measures with version 1 data.

## Troubleshooting

- **The dashboard says no team decisions have arrived, but the phones' readings have.** The team device's rows never reached the form. Most often the team device had loaded an older copy of the page, from before the form settings were committed: GitHub Pages takes a few minutes to update, and browsers keep old copies. The bottom of every screen shows the version and whether the page is connected to a form ("Answers are sent to your lecturer's form" or "Not connected to a form"). To recover the data, click "Download this device's data" on the team device and load the file in the dashboard. Before class, reload the team devices once and check that line.
- **Testing on one computer.** Each browser tab keeps its own game, so you can run the team device and several phones as tabs of one browser. A phone that closes its tab and opens the join link again is offered "Continue as member N".

## Known limits

- The team device cannot see whether the phones have locked; the team (or you) decides when to move on.
- Phones need the team device's code to continue. If someone's phone dies mid-game, they can rejoin with the same member number on another phone, but their earlier readings stay on the first phone (and in the Sheet, if it was sent).
- `no-cors` submission to Google Forms cannot confirm delivery. Each device keeps a copy, which can be downloaded at any time.
