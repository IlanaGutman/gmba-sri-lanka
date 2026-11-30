# BRIEF: Team Sri Lanka mentor pitch website (Kornit Digital × Sri Lanka)

Reichman University, Global MBA, Culture and Business course. Assignment 1, Part 2 (20% of the grade). Presented in class on **Friday 4 December 2026 at 08:30**. The pitch runs 3–5 minutes.

This file holds everything needed to build the website: the requirements, the look, the content and script for every section, and all sources.

---

## 1. What the assignment requires

Prepare and present a 3–5 minute company pitch for our mentor, built with AI workflows. It must cover:

1. **Selected company and roles**
   - Team: names, pictures, company roles (simulated)
   - Why we chose this Israeli company
   - The proposed good (product and/or service)
2. **Business-culture tips for our target market (Sri Lanka)**, based on:
   - Our takeaways from the guest diplomat (Tool #1, "reading between the lines")
   - Our "Thank you" ceremony (Tool #2)
   - Prof. Hashai's lecture
   - A literature review including the CIA World Factbook and GLOBE
3. **AI disclosure:** disclose and reference our use of AI tools.

## 2. The look

Copy the design, slide format and interactions of the course kit: https://github.com/SoundGuyAI/RuniLectures (the **gh-pages** branch). Use `sri-lanka/index.html` and `farlandia/index.html` as the model:

- One slide at a time, with next/back buttons, arrow keys and swipe on mobile, a slide counter and a progress bar
- Tap-to-reveal cards, three-column comparison tabs (which become tabs on a phone) and a do/don't panel
- Numbered `[n]` source markers on the slides and a full sources slide at the end
- Dark background; use the **Sri Lankan flag colours**: maroon `#8D153A`, saffron `#F6B13A`, orange `#EB7400`, green `#00534E`
- Plain HTML/CSS/JS, no build step, so it works on GitHub Pages
- Test on desktop and on a phone (390 px wide)

## 3. Our argument in one sentence

**Kornit Digital should sell its on-demand, low-water textile printers to Sri Lanka's apparel exporters, and our team knows how to win that deal the Sri Lankan way.**

Kornit doesn't compete with Sri Lankan factories; it sells to them. Sri Lanka makes clothes, not the machines that print on them.

## 4. The team (simulated roles at "Kornit South Asia, Colombo desk")

| Name | Title | Owns in the pitch | Why it matters in Sri Lanka |
|---|---|---|---|
| Goldie Robins | General Manager, Kornit South Asia (Sri Lanka) | Opens and closes; leads first meetings | The diplomat said to focus on the senior person in the room |
| Mika Levron | VP Business Development, Apparel Manufacturers | Target customers and why they'd buy | Knows legacy (hierarchical) vs. modern (flat) firms |
| Ilana Gutman | Head of Sustainability & Impact | Water and energy savings; buyer proof | Sustainability is the Sri Lankan apparel industry's selling point |
| David Akrish | Director, AIC Commercial Programs (pay-per-print) | Pricing model | After the 2022 crisis, avoiding big upfront costs in hard currency matters |
| David Brystowski | Head of Customer Success & Technical Services | Installation, training, local service partner | Foreign firms in Sri Lanka usually need a local partner |
| Dani Sofer | Head of Partnerships & Cultural Liaison | Introductions and the culture tips | The diplomat said "use your connections" |

Photos are in `materials/` (file names match the names, e.g. `goldie-robins.jpg`). If a photo is missing, show initials in a circle.

## 5. Website sections: what's on screen and what we say

Keep on-screen text short. Put the spoken script in a separate file, `SCRIPT.md`, not on the slides. Timing is about 4 minutes, plus 1 minute if the clip is played.

### Slide 1: Ayubowan (opening). Speaker: Goldie, 0:15
- **On screen:** "Printed in Colombo. On demand." · Kornit Digital × Sri Lanka · *Ayubowan: "May you live long"* · a flag-colour band
- **Say:** "Ayubowan. It means 'may you live long'. The Embassy told us it's the best way to open a meeting in Sri Lanka. We're Kornit Digital's South Asia team, and today we'll show why Kornit belongs in Sri Lanka's apparel industry, and how we'd win the deal the Sri Lankan way." [1]

### Slide 2: Our team. Speaker: Goldie, 0:15
- **On screen:** six photos with names and titles (see section 4)
- **Say:** "I lead the Sri Lanka business as General Manager. Mika runs business development with apparel makers, Ilana leads sustainability, David Akrish runs our pay-per-print programs, David Brystowski leads customer success, and Dani handles partnerships and culture, because in Sri Lanka introductions open doors."
- Note on the slide: "Roles are simulated for the assignment."

### Slide 3: Why Kornit. Speaker: Mika, 0:25
- **On screen:** tap-to-reveal cards for the six course criteria:
  - Exciting solution: replaces screen printing with print-on-demand at mass-production scale [9]
  - Revenue and clients: $208.2M revenue in 2025 [7]; Q3 2026 revenue $58.3M, about +10% year on year [8]
  - Access to management: a South Asia GM covers India, Sri Lanka and Bangladesh [11] (marked as partial: "[add our contact]")
  - Website and materials: public product pages, brochures, impact data and investor reports [7][9]
  - Self-explanatory: "Send a design file, print a shirt. No screens, no minimum order."
  - Sales cycle under a year: the buyer is a private factory owner (equipment or a per-print contract), not a government tender
- **Say:** "Kornit, from Rosh Ha'Ayin, makes printers that print designs straight onto garments, with no screens and no minimum order. It passes all six of the course's tests: an exciting product, real revenue, public materials, a one-sentence pitch, a sales cycle under a year, and a South Asia general manager who already covers Sri Lanka."

### Slide 4: Why Sri Lanka. Speaker: Mika, 0:25
- **On screen (big numbers):**
  - **$5.31bn**: textile and garment exports in 2025, Sri Lanka's #1 merchandise export (tea is second at $1.51bn) [1]
  - **$144.5M**: two-way Israel–Sri Lanka goods trade in 2025 (61% diamonds) [1]
  - **0%**: UK tariff on Sri Lankan apparel since 1 January 2026 [12]
  - **~50%**: share of global container traffic passing Sri Lanka on the East–West route [1]
  - Quote: "As the embassy, we are trying to pitch the textile sector to Israeli brands." [1]
- **Say:** "Most people think of tea, but Sri Lanka's biggest export is clothing: $5.3 billion, made for Western brands. Trade with Israel is still small, so there's room. And the Embassy told our class it's actively pitching the textile sector to Israeli companies. We're offering what Sri Lanka is already looking for. Kornit doesn't compete with Sri Lankan factories; it sells to them."

### Slide 5: The product and our offer. Speakers: Ilana, then David A., 0:40
- **On screen (three columns):**
  - THE PRODUCT: Kornit Apollo prints full-colour designs straight onto garments, one-offs to medium runs, no screens, no minimum order, up to 400 impressions an hour [9]
  - THE PROOF: "Up to 93% less water" and 66% less energy than screen printing a comparable T-shirt, from Kornit's 2021 life-cycle study (company-reported) [10]
  - THE PRICE: All-Inclusive Click (AIC), where the plant pays per print instead of buying the machine; AIC recurring revenue was $39.4M in Q3 2026 [8]
  - Offer line: **one pilot line at one export factory, with a local service partner** [2]
- **Ilana says:** "UK and EU buyers want proof of sustainability, small batches and speed. Kornit's own life-cycle study reports up to 93% less water than screen printing, and the Apollo prints with no minimum order."
- **David A. says:** "After the 2022 crisis, few factories want to spend hard currency on a big machine. With All-Inclusive Click, they pay per print. Our offer is one pilot line at one export factory, with a local service partner."

### Slide 6: What the Embassy taught us (Tool #1). Speaker: Dani, 0:30
The guest speaker was the Deputy Chief of Mission, Embassy of Sri Lanka in Israel, presenting "Doing Business in Sri Lanka" over Zoom. **Refer to him by title only** (the repo is public). All cards cite [1].
- **On screen:** tap-to-reveal cards, one per "reading between the lines" aspect:
  - **Dress code:** on Zoom in an open-collar shirt while travelling, yet he advised that overdressing beats underdressing: a suit without a tie, or at least a jacket; a saree counts as equally formal.
  - **Focus areas:** location first (the East–West sea route), then the economy, trade with Israel and six cooperation sectors (logistics, BPO/IT, gemstones, herbal medicine, apparel, value-added food). Culture came last, split into before, during and after the meeting.
  - **History vs. business:** little history (one photo of a 2,000-year-old stupa and a scenic opening video); roughly a third on economy and trade, the rest on business culture. His pitch: come for business, stay for nature.
  - **Slide style and colours:** 13 clean white slides with banners in the flag's maroon, saffron, orange and green, and big headline numbers. A full slide for one word, *Ayubowan*, in Sinhala script.
  - **Lecturing style:** he apologised for not attending in person, thanked the university, and gave 30 seconds on his background (private sector, logistics, an MBA). Warm and modest; he called *Ayubowan* a "cheat code".
  - **Speaking to Israelis:** "Unlike in Israel…" very direct questions can seem rude, and Israelis will "have to unlearn" habits. The point often comes at the end of a long explanation.
  - **Handling Q&A:** no live Q&A. He shared his contacts through the course coordinators and invited questions in person at our final session, so questions go through the relationship.
  - **Mingling and delegation:** he joined near 1 a.m. Sri Lanka time while travelling, and relied on the lecturer to confirm the screen share and pass on his contacts. An intermediary opened the door, just as he advised.
  - **The detail that matters for us:** "As the embassy, we are trying to pitch the textile sector to Israeli brands."
- **Say:** "We watched how the Deputy Chief of Mission presented, not just what he said. He joined near 1 a.m. Sri Lankan time while travelling, opened by thanking the university, kept history to one photo and a short video, and spent most of the talk on business. His slides used the flag's colours and gave one full slide to a single word: Ayubowan. There was no live Q&A: he asked us to send questions through the coordinators and meet him in person. Even the questions go through the relationship."

### Slide 7: Our habits vs. theirs (Hashai + literature). Speaker: Dani, 0:25
- **On screen (three columns: ISRAEL | SRI LANKA | OUR MOVE):**
  - ISRAEL: "You may be the CEO, but we are just the same." Low power distance and informality (chutzpah): disrespect for hierarchy and rules, plus openness and directness. A startup engine at home, but it "may lead to intercultural misunderstandings." [3]
  - SRI LANKA: power distance estimated at ~80 [13]. Sri Lanka isn't in GLOBE's sample; its Southern Asia cluster scores high on power distance, in-group collectivism and humane orientation [4]. About 70% Buddhist, 13% Hindu, 10% Muslim (CIA, 2012 est.) [5], so plan around Poya (full-moon) holidays.
  - OUR MOVE: keep Israeli speed for the homework, not the room. Prepare fast and arrive with data, then slow down: titles, tea, softened questions, and timelines raised early and explained. These are tendencies, not rules.
- **Say:** "Professor Hashai described Israeli informality: flat hierarchy, directness, chutzpah. Sri Lanka sits at the other end. Power distance is estimated at around 80. Sri Lanka isn't in the GLOBE study; its Southern Asia cluster is hierarchical, group-oriented and humane. It's about 70% Buddhist, so we plan around Poya full-moon holidays. Our move: keep Israeli speed for the homework, and slow down in the room."

### Slide 8: Our first meeting in Colombo. Speaker: David B., 0:25
- **On screen:** a timeline of colour bars
  - BEFORE BOOKING: check Poya days and about 20 public holidays; hours are 8:30–17:00, GMT+5:30 [2]
  - INTRODUCTION: use a mutual contact (the Embassy, a chamber or the apparel industry body); they may even join the meeting [1]
  - FIRST MEETING: suit, no tie. In legacy and family firms, focus on the senior person. Tea and business cards (both hands) first; a late start isn't disrespect [1][2]
  - DINNER: accept lunch or dinner, ask about family, and give the gift there, outside the office [1]
  - PILOT: one line, pay-per-print, local service partner; ask "what is realistic?" (a week, not two days) [1][2][8]
- **Say:** "Before: we'd use a connection to get introduced; the Embassy said they may even join the meeting. We'd dress up rather than down: a suit without a tie. And we'd check whether it's a legacy family firm, which will be hierarchical, or a younger, flatter company. In the room: we'd focus on the most senior person, avoid blunt questions, and listen for the point at the end. A late start isn't disrespect, and 'we will try' is a maybe. If a deadline matters, we'd explain why and ask what's realistic; it may be a week, not two days. After: we'd accept dinner, ask about family, and give a thoughtful gift there, outside the office."

### Slide 9: Do and don't (quick reference). Speaker: David B., 0:10
- DO: open with "Ayubowan" [1] · greet the most senior person first [2] · take business cards with both hands and read them [2] · arrive on time and flag a hard stop in advance [1] · hear "we will try" as a maybe and follow up gently [2]
- DON'T: ask blunt, direct questions in front of others [1] · give, receive or eat with the left hand [2] · raise your voice or criticise anyone publicly [2] · touch anyone's head or point your feet at people or religious images [2] · read a late start or a longer deadline as disrespect [1]
- Note: tendencies, not rules. Colombo's corporate culture isn't the same as Kandy's, Jaffna's or the Hill Country's. [2]

### Slide 10: Our thank-you ceremony (Tool #2). Speaker: David B., 0:15
- **On screen:** tap-to-reveal steps, plus a ceremony photo if we have one
  1. What we gave: [PLACEHOLDER: the gift, and how it links a Sri Lankan symbol (tea, the lotus, the flag's colours) to Israeli heritage]
  2. How we gave it: both hands, short and personal (2–3 minutes) [14] [PLACEHOLDER: what we said, and the personal detail about our guest we mentioned]
  3. When and what to avoid: the Embassy prefers gifts given over a meal, outside the office [1]. Mixed-faith offices commonly avoid alcohol, pork and beef in shared gifts; leather can offend Hindu hosts; a Poya day isn't a gift occasion [2]
  4. What we learned: [PLACEHOLDER: how it was received, and one lesson for a real meeting]
- If the ceremony happens after Friday, title the slide "Our ceremony plan".

### Slide 11: Our 60-second culture clip
- **On screen:** the embedded video from `materials/` (`<video controls>`), labelled "AI-generated", with the line: "Five habits: get introduced, Ayubowan, senior person first, listen for the soft answer, time is flexible, relationship before terms."
- **Say (if not playing it):** "Our one-minute AI clip sums up these habits; it's on the site."

### Slide 12: Thank you, sources and AI use. Speaker: Goldie, 0:15
- **On screen:** "Thank you · Stuthiyi · Toda", then the numbered sources (section 6) and the AI disclosure (section 7)
- **Say:** "Every claim on our site has a source, led by the Embassy's own presentation. We used AI for research, drafting, the site and the video, and we checked every figure ourselves. These are tendencies, not rules: ask, check, adapt. Thank you, stuthiyi."

---

## 6. Sources (use these numbers for the [n] markers)

1. Embassy of Sri Lanka in Israel, Deputy Chief of Mission (2026). "Doing Business in Sri Lanka: Understanding Sri Lankan business culture." Guest lecture to the course (slides and recording).
2. Sharon, O. (2026). RuniLectures Sri Lanka briefing, course kit: https://soundguyai.github.io/RuniLectures/sri-lanka/ (it cites the U.S. International Trade Administration's Sri Lanka Country Commercial Guide, Commisceo Global, Cultural Atlas (SBS) and Erin Meyer/INSEAD).
3. Hashai, N. (2026). Business and Culture: Theoretical Pillars. Course lecture.
4. GLOBE Project, Southern Asia cluster: https://globeproject.com/results/clusters/southern-asia%3Fmenu=list.html ; Gupta, Surie, Javidan & Chhokar (2002), Journal of World Business 37(1).
5. CIA World Factbook, archived Sri Lanka profile: https://thefactbook.org/sri-lanka (the official Factbook has sunset).
6. Dotan, D. (2026). Introducing Foreign Target Markets, Class 1. Course materials.
7. Kornit Digital, Q4 and full-year 2025 results: https://ir.kornit.com/news-releases/news-release-details/kornit-digital-reports-fourth-quarter-and-full-year-2025-results
8. Kornit Digital, Q3 2026 results: https://finviz.com/news/424506/kornit-digital-reports-third-quarter-2026-results
9. Kornit Apollo product page: https://kornit.com/lp2/hq/kornit-apollo-printer/
10. Textile Network (2021), Kornit life-cycle assessment figures (company-reported): https://textile-network.de/de/Business/Kornit-Digital-commits-to-saving-4.3-Trillion-Liters-of-Water-by-2026
11. Indian Textile Magazine, GM appointed for Kornit South Asia: https://www.indiantextilemagazine.in/amit-bisht-appointed-general-manager-for-kornit-south-asia/
12. Just Style (Jan 2026), Sri Lanka apparel and data-driven sustainability: https://www.just-style.com/newsletters/colombo-forum-apparel-sustainability
13. SLAAS / NSF Sri Lanka, power distance in agro-based SMEs, Sabaragamuwa (an estimate of 80; not from Hofstede's official site): https://viduketha.nsf.gov.lk/handle/123456789/19664
14. Bolless, Y. & Dotan, D. (2025–26). Toolbox for Business Culture Management (Tools #1, #2, #5); Assignment 1; Selecting Your Israeli Company. Course materials.
15. Knitting Industry (Oct 2025), Sri Lanka's apparel industry redefines sustainability: https://www.knittingindustry.com/sri-lankas-apparel-industry-redefines-sustainability

## 7. AI disclosure (last slide)

> Research, copy and code were drafted with AI (Claude by Anthropic; the site built with Claude Code) and reviewed by the team, which checked every figure against its source. The culture clip is AI-generated [tool used]. The diplomat and ceremony observations are our own. Scenarios marked "illustrative" are invented to make a point. We describe tendencies, not individuals; Colombo isn't all of Sri Lanka. Ask, check, adapt.

## 8. Rules for the build

- Every factual claim gets a `[n]` marker matching section 6.
- No absolute statements about a whole nation ("Sri Lankans are…"); write tendencies.
- Label invented dialogue "Illustrative scenario".
- Keep `[PLACEHOLDER: …]` text visible where content is still missing.
- Don't add the diplomat's name, contact details or the Zoom recording to the repo.
- Build slides 1–2 first and show screenshots (desktop and phone) for approval, then build the rest.
- Work on a branch, open a pull request, and explain how to turn on GitHub Pages.
