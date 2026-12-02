# Team Sri Lanka - Culture and Business (Reichman GMBA, 25231)

Our team site for the course. We take one Israeli company into the Sri Lankan market and plan the first face-to-face meeting with a client. **Our company is TIPA**, the Israeli compostable-packaging company: garment polybags for Sri Lankan apparel exporters first, tea packaging next.

**Live site:** https://ilanagutman.github.io/gmba-sri-lanka/ · **The pitch:** https://ilanagutman.github.io/gmba-sri-lanka/pitch/

## What is here

| Page | File | Grade part |
|---|---|---|
| Team home | `index.html` | - |
| The pitch: TIPA × Sri Lanka | `pitch/index.html` | Assignment 1, Part 2: mentor pitch, Fri 4 Dec 2026, 08:30 |
| The company | `company/index.html` | Assignment 1 (30%) |
| The culture | `culture/index.html` | Assignment 1 (30%) |
| The client and the roadmap | `client/index.html` | Assignment 2 (40%) |
| The meeting | `meeting/index.html` | Assignment 3 (30%) |

Each page has yellow **"To add"** boxes. A box says who fills it and what to write. When the text is in, the box becomes normal page text.

`brief.md` is the brief the pitch was built from (content, sources and style rules).

## The pitch

Thirteen screens, 3–5 minutes, one screen at a time, in the format of the course kit's sample decks. Move with the arrow buttons, the arrow keys or a swipe on a phone. A counter and a progress bar show where you are. `pitch/#5` opens screen 5.

Style rules: very little text per screen, detail hidden behind "tap for more" cards, no source numbers on the screens (every source is on screen 13), no speaker names or script.

| # | Screen | Status |
|---|---|---|
| 1 | Wraps like plastic. Returns to the soil. | Done |
| 2 | Meet TIPA Sri Lanka | Done; photos to add |
| 3 | Why TIPA | Done |
| 4 | Made in Sri Lanka. Shipped in plastic. | Done |
| 5 | The switch | Done |
| 6 | Then tea | Done |
| 7 | One partner, every export | Done |
| 8 | Why now | Done |
| 9 | Reading the room | Done |
| 10 | Two cultures, one table | Done |
| 11 | How we'd win the meeting | Done |
| 12 | Sri Lanka in 60 seconds | Placeholder until the video is uploaded |
| 13 | Sources & AI use | Done |

**To add a team photo:** save it as `pitch/team/firstname-lastname.jpg` (for example `pitch/team/mika-levron.jpg`). It replaces the initials circle on its own.

**To add the culture video:** save the TIPA culture clip (Google Flow) as `pitch/sri-lanka-culture-clip.mp4`. Screen 12 shows it with an "AI-generated" label; until then it shows a placeholder.

## The design

A Sri Lankan flag theme: the flag's maroon as the background, saffron as the main colour, orange and green for details, and serif headings. In comparisons, Israel is shown in blue and Sri Lanka in saffron. The pages share the theme in `assets/team.css`. The pitch is a self-contained deck: its colours are variables at the top of `pitch/index.html` (`--maroon #8D153A`, `--saffron #F6B13A`, `--orange #EB7400`, `--green #00534E`, and `--leaf` for TIPA).

## How to add your part (no code needed)

**A. Send text.** Go to *Issues* > *New issue* > *Add content*. Paste your text and say which page and which box. A teammate or an AI agent puts it on the page.

**B. Edit on GitHub.** Open the page file, click the pencil, change the text, then choose *Create a new branch for this commit and start a pull request*.

**C. Use your AI agent** (Claude Code, Codex, Cursor or another). Give it this brief:

> Work in https://github.com/IlanaGutman/gmba-sri-lanka. Read README.md first. Fill the "To add" box "[BOX]" on the page [PAGE] with the text below. Keep the design system in `assets/`. Every claim gets a numbered source marker and a line with a URL in the Sources section of that page. Write tendencies, not verdicts about a whole nation. Work on a new branch, open a pull request, and stop there. Add one line to AI-USE.md that says what you did.
>
> [YOUR TEXT OR YOUR REQUEST]

## Rules (from the course kit)

1. **A source for every claim.** A number on the page, a link in the Sources list.
2. **Tendencies, not verdicts.** "Meetings often start with tea" plus a source. Never "Sri Lankans are...".
3. **Invented dialogue gets the label "illustrative scenario".**
4. **AI use is written down** in [AI-USE.md](AI-USE.md). The syllabus requires it in every hand-in.
5. **A person reads every pull request** before it is merged.
6. **This repo is public.** No private notes, no phone numbers, no names of real contacts without their consent.

## For the agent that edits this site

- Plain HTML, CSS and JS. No build step, no framework. A page must open from disk.
- `assets/style.css` and `assets/engine.js` come from the course kit. Do not change them. Put team additions in `assets/team.css`.
- Building blocks: `.fact` cards in `.twocol`, `.flip` cards, `.timeline` with `.tstep`, `.scenario`, `.vs` strips, `.check` lists, `.notice`, `.todo`. The pitch (`pitch/index.html`) is its own deck in the course kit's slide format: `.slide` screens, `.rcard` tap cards, `.stat` numbers, `.tick` badges, `.lbar` timeline bars, `.tri` columns that become tabs on a phone, and a `.dd` do/don't panel. Keep its rules: little text, detail in tap cards, sources only on the last screen.
- Theme colours are variables at the top of `assets/team.css` (`--flag-maroon`, `--flag-gold`, `--flag-saffron`, `--flag-green`). Change colours there, not in each page.
- When you fill a `.todo` box, replace it with a normal block (`.fact` is the default). Do not leave the yellow box around finished text.
- After any change, update this README, the status chips on `index.html`, the issue form and AI-USE.md in the same pull request.
- When a page has no open boxes, change its status chip on `index.html` from `open` or `draft` to `done`.
- Check every page at 1280px and at 390px wide before you open the pull request.

## Credit

The design system and the first draft of the culture page come from the course kit, [SoundGuyAI/RuniLectures](https://github.com/SoundGuyAI/RuniLectures), which invites students to copy it.

## Turn on the live site (repo owner, one time)

*Settings* > *Pages* > *Source: Deploy from a branch* > *Branch: main, folder: / (root)* > *Save*. The site is live after about one minute.
