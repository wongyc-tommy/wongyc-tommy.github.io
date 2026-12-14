<!--
  =====================================================================
  THIS ONE FILE HOLDS ALL THE CONTENT OF THE WEBSITE.

  After editing, run this in the site folder to rebuild the pages:

      python3 build.py

  How it works:
  - Every "# Heading" (a single #) becomes a TAB in the navigation,
    and gets its own real page: "# Research" -> /research/.
    The FIRST tab becomes the homepage at /.
  - A line like "<!-- description: ... -->" just under a "# Heading"
    sets that page's one-line summary in Google results. Optional;
    without it the first paragraph is used.
  - EXCEPT "# Profile", which is special: it fills the sidebar shown
    on every tab (photo, name, tagline, contact links). In it, links
    get an icon based on where they point (mailto → envelope,
    scholar/orcid/github recognised by URL, files/ → download).
  - "## Heading" is a section heading inside a tab.
  - "### Heading" is a smaller sub-heading (project titles, years).
  - "# Parent / Child" makes a sub-page at /parent/child/ that is not
    in the navigation, e.g. "# Projects / Orb" -> /projects/orb/.
  - Quote blocks (lines starting with ">") render as bordered cards —
    use them for publications and talks.
  - Any link pointing into files/ renders as a download button.
  - Standard Markdown works everywhere: **bold**, *italic*,
    [link](url), bullet lists, and inline HTML if you need it.
  - This comment block is invisible on the site.
  =====================================================================
-->

# Profile

<img class="portrait" src="images/profile.jpg" alt="Portrait of Tommy YC Wong">

**Tommy YC WONG**
**黃昱翔**

- [wongyc.tommy@gmail.com](mailto:wongyc.tommy@gmail.com)
- [ORCID](https://orcid.org/0009-0008-2769-3536)
- [Research Gate](https://www.researchgate.net/profile/Tommy-Wong-18?ev=hdr_xprf)
- [Download CV](files/wong-cv.pdf)
# About

<!-- description: Tommy YC Wong (黃昱翔) is a PhD student in linguistics at Hong Kong Baptist University, working on the variability of moral judgments, moral cognition, eye-tracking, prosody, and orthography. -->

Welcome to my site! 

I study what kind of cognitive system allows people to make moral judgments the way we do. Currently, I am doing a PhD in linguistics, supervised by [Prof. Lian-Hee WEE](https://eng.hkbu.edu.hk/en/people/academic-staff/wee-lian-hee.html) at Hong Kong Baptist University. My dissertation project, *Optimized Ethical Grammar: Ranked Constraints and Moral Variability*, explores whether grammatical frameworks adequately explain how people make moral judgments and why those judgments vary. My wider interests include moral cognition, eye-tracking, prosody, and orthography.

I completed an M.A. in Philosophy at the Chinese University of Hong Kong (2022). I edit a student-led journal [*FLaP FIRST: Journal for Formal Linguistics and Philosophy*](https://flapfirstjournal.wordpress.com/) (ISSN: 3105-6415). I am an Associate Fellow of AdvanceHE (AFHEA). I also build things for fun (AI tools, data pipelines, research software); see [Projects](projects/).

## News

- **Dec 2026** — Launched a [Projects](projects/) page, starting with Orb, an on-screen AI portal inspired by Microsoft Office's paper clip.
- **Sep 2026** — Presented *Principled Variations in Lyrics Segmentation* in General Session A: Prosody at [EACL-13](https://eacl-13.sciencesconf.org/) in Paris on 2 September 2026 — [Abstract](files/eacl-abstract.pdf) [Slides](files/wong-2026-lyrics-slides.pdf)
- **May 2026** — Published *FLaP FIRST* Vol. 2 (editor-in-chief) — [read online](https://flapfirstjournal.wordpress.com/issues/)
- **Mar 2026** — Achieved the status of Associate Fellow at [AdvanceHE](https://advance-he.ac.uk/)
- **Feb 2026** — Completed qualifying exam. Manuscript: *Ocular Signature of Harm-related Moral Judgments*  — [PDF](files/crp-20260114.pdf)
- **May 2025** — Published *FLaP FIRST*  Vol. 1 — [read online](https://flapfirstjournal.wordpress.com/issues/)

# Research

<!-- description: Research projects on optimized ethical grammar and moral variability, eye movements in moral judgment, and lyric segmentation in Cantonese music video subtitling. -->

### Optimized Ethical Grammar: Ranked Constraints and Moral Variability

*Moral variability · Ranked constraints · Moral cognition*

My PhD research asks how people who share the same moral values still reach different moral judgments. I propose that people share a universal set of constraints on which actions are morally acceptable but rank them differently: when constraints conflict, as in moral dilemmas, the higher-ranked constraint decides. This Optimized Ethical Grammar (OEG) predicts that people prefer different actions in the same situation, that some actions are accepted more often than others in a systematic order, and that some actions are rejected by everyone. Applied to cross-cultural trolley-dilemma data (Bago et al. 2022; 19,340 people in 42 countries), it predicts the observed order of acceptance across four dilemmas. Unlike models that weigh competing factors, OEG rules out patterns of judgment that never occur. I will test its predictions in a within-subject experiment; the model also offers a traceable decision procedure for AI agents facing moral conflicts and a way to forecast how populations respond to new policies.

### Ocular Signature of Moral Judgments

*Eye-tracking · Moral cognition*

An eye-tracking experiment (*N* = 30) shows that harm-related moral judgments carry a distinctive ocular signature — increased pupil diameter and faster orienting towards the self-avatar — emerging within seconds of deliberation. See the manuscript *Ocular Signature of Harm-related Moral Judgments* [pdf](files/crp-20260114.pdf). I am currently designing stimuli for a follow-up study comparing eye movement patterns of moral and grammatical judgments.

### The Grammatical System of Lyric Segmentation in Music Video Subtitling

*Prosody · Syntax–music interface · Cantonese*

In music video subtitling, spatial breaks segment Chinese lyric lines at preferred positions. This project uncovers the grammatical principles governing the interface between visual presentation, syntax, and musical prosody in Cantonese songs — promising insight into Cantonese prosody where evidence from tone sandhi is lacking. Presented at EACL-13 (Paris, 2 September 2026) — [Abstract](files/eacl-abstract.pdf) [Slides](files/wong-2026-lyrics-slides.pdf).

# Projects

<h1>Projects</h1>

<!-- description: Software Tommy YC Wong has built with LLMs. -->

Software I have built with LLMs.

> **Orb** <span class="badge">Beta</span>
> An on-screen AI portal, inspired by Microsoft Office's paper clip: chat with LLMs, and drop the orb on a window to add what's in it as context.
> *Swift · LLMs · agent sandboxing · voice*
> [Read more →](projects/orb/)

> **A corpus of moral judgment** <span class="badge">In progress</span>
> How far can human societies disagree over which actions are right and which are wrong? I identified recurring patterns of moral judgment using this corpus.
> *Python · local LLMs · evaluation · corpus*

> **vsub** <span class="badge">In progress</span>
> A bot to insert intuitive spaces into lyrics subtitles, based on data from syntax and prosody.
> *Python · speech-to-text · CLI*

> **Ocular signatures of moral judgments: analysis pipeline** <span class="badge">In progress</span>
> My eye-tracking analysis pipeline, run on synthetic data.
> *Python · statistics · eye-tracking*

# Projects / Orb

<!-- description: Orb, an on-screen AI portal inspired by Microsoft Office's paper clip: chat with LLMs, and drop the orb on a window to add what's in it as context. -->

[← All projects](projects/)

<h1>Orb — an on-screen AI portal inspired by Microsoft Office's paper clip</h1>

**macOS (Swift) · Windows ([STACK]) · multi-provider LLMs · agent sandboxing · voice input** <!-- TODO: Windows tech stack -->
Beta, 2026 · ~30 invited testers · Code [LINK] <!-- TODO: link the code or delete "Code" -->

<iframe class="demo" src="projects/orb/demo.html" loading="lazy" title="Animated demo, 20 seconds: the orb is dragged onto a PDF, a web page and a Word draft; asked to back up a claim, it shows the exact sentence to add, and after Confirm the sentence appears in the Word draft."></iframe>

<p class="small muted">The paper, article and essay in the demo are made-up examples.</p>

## The problem

Asking an AI about something on your screen usually means copying text, switching apps and pasting it into a chat window. Orb removes that step: you drop the orb on a document, web page or email and ask about it, typed or spoken.

## What it does

- **Drop and ask.** Drop the orb on a window and ask about what is in it. Orb reads the content through macOS accessibility and app automation (Word, Chrome, Mail and others).
- **Talk to it.** Hold Right ⌥ (or press and hold the orb) and speak. Speech is recognised on the device.
- **Bring your own AI.** Works with OpenAI (API key or ChatGPT plan), Claude (API key or Claude Code login) and DeepSeek. Optional web search through Tavily, Brave, Exa or Serper.
- **Act, with permission.** Orb can do things such as adding a calendar event, but only after the user clicks **Confirm**.

## How it works

```
 macOS app (Swift)                 Agent host (Node.js)              AI provider
 ┌───────────────────┐   local    ┌──────────────────────────┐      ┌─────────────┐
 │ orb UI, voice,    │ ─────────▶ │ agent session            │ ───▶ │ OpenAI /    │
 │ screen + app      │  protocol  │ permission bridge        │      │ Claude /    │
 │ reading, Keychain │ ◀───────── │ sandboxed shell          │ ◀─── │ DeepSeek    │
 └───────────────────┘            └──────────────────────────┘      └─────────────┘
          ▲                                   │
          └──── Confirm / Deny prompts ◀──────┘
```

[One or two sentences on how the Windows version differs.] <!-- TODO: how the Windows version differs -->

## Safety by design

An assistant that can read your screen and act on your behalf has to be predictable. Orb's agent runs under four rules:

1. **Nothing changes without a click.** Every write, edit or calendar change is sent to the user as a Confirm/Deny prompt. Cancelling a request withdraws every approval still pending.
2. **The agent only sees what it is given.** File access is limited to the folder or documents the user hands over. The rest of the home folder, external drives and system temp folders are blocked, and some paths are protected outright.
3. **No network by default.** The agent's shell starts with an empty network allow-list. Any connection has to be approved.
4. **Your data stays yours.** API keys are kept in the macOS Keychain. Questions go only to the AI provider the user chose, under their own account, and nothing is sent to me.

The permission and sandbox logic is covered by 24 automated tests.

## Results

- Shipped as an invite-only beta to about 30 testers on macOS and Windows.
- [One concrete outcome, such as "testers used it N times a week" or a short quote from a tester, used with their permission.] <!-- TODO: one concrete outcome -->
- [One thing you changed because of tester feedback.] <!-- TODO: one change made from tester feedback -->

## What I learned

- [Example: designing permission prompts that are safe without becoming annoying.] <!-- TODO: lesson 1 -->
- [Example: the differences between provider APIs and authentication flows.] <!-- TODO: lesson 2 -->
- [Example: shipping and supporting software that is not signed with an Apple Developer ID.] <!-- TODO: lesson 3 -->

# Publications

<!-- description: Articles, manuscripts, edited journal issues and reviews by Tommy YC Wong, including work on moral judgment, eye-tracking, and Chinese orthography. -->

## Articles & Manuscripts

> **Ocular Signature of Harm-related Moral Judgments**
> **Wong, Tommy Y.C.** (2026)
> Manuscript in preparation
> [PDF](files/crp-20260114.pdf)

> **Creative Adaptations of Chinese Orthography**
> Wee, Lian-Hee & **Wong, Tommy Y.C.** (2025)
> *ThinkChina*
> [Read online](https://www.thinkchina.sg/culture/creative-adaptations-chinese-orthography)

## Edited Journal Issues

> ***FLaP FIRST: Journal for Formal Linguistics and Philosophy*, volume 2**
> **Wong, Tommy Y.C.**, Zhixing Mei, Yoyo P.Y. Tsang, & Nuo Xu (eds.) (2026)
> [read online](https://flapfirstjournal.wordpress.com/issues/) [DOI](https://doi.org/10.5281/zenodo.20130405)

> ***FLaP FIRST: Journal for Formal Linguistics and Philosophy*, volume 1**
> Zhao, Kaixin, Yoyo P.Y. Tsang, & **Wong, Tommy Y.C.** (eds.) (2025)
> [read online](https://flapfirstjournal.wordpress.com/issues/) [DOI](https://doi.org/10.5281/zenodo.15461747)

## Reviews & Reflections

> **Review of N. Otre Le Vant's *On Progress in Physics and Subjectivity Theory: An Amateur's Meanderings as Inspiration for Actual Physicists***
> **Wong, Tommy Y.C.** (2025)
> *FLaP FIRST*, vol. 1: 109–111
> [Full issue PDF](files/flap-first-vol1.pdf)

> **Seminar Reflection on "Individual Differences are Revealing, Relevant and Not Random in Multilingual Language Acquisition/Processing and Related Adaptations in Neurocognition"**
> **Wong, Tommy Y.C.** (2026)
> *HKBU English Agora*
> [Read online](https://buhk.me/2026/05/13/seminar-reflection-on-individual-differences-are-revealing-relevant-and-not-random-in-multilingual-language-acquisition-processing-and-related-adaptations-in-neurocognition/)

# Talks

<!-- description: Conference presentations, guest lectures and seminar talks by Tommy YC Wong on linguistics, moral cognition, and philosophy. -->

## Recent

> **Principled Variations in Lyrics Segmentation**
> General Session A: Prosody, 13th Conference of the European Association for Chinese Linguistics (EACL-13), Campus Condorcet, Paris-Aubervilliers, France · 2 September 2026
> [Abstract](files/eacl-abstract.pdf) [Slides](files/wong-2026-lyrics-slides.pdf)

> **Using Eye-tracking in Research**
> Guest lecture, LANG7110 Research Methodology (M.A. course), Hong Kong Baptist University · 13 November 2025

## Earlier

> **Against Biological Essentialism**
> Formal Language and Philosophy (FLaP), Hong Kong Baptist University · 2021

> **Agamben's Anthropological Machine and Derrida's Cat** (with Jacky W.W. Wong)
> Philosophy, Ethics, and Religious Studies (PERS), Hong Kong Baptist University · 2019

# CV

<!-- description: Curriculum vitae of Tommy YC Wong: education, awards, teaching, academic service, and research experience. -->

A brief overview — the full CV is available as a PDF.

[Download CV (PDF)](files/wong-cv.pdf)

## Education

- **Ph.D. in Linguistics (in progress)** — Hong Kong Baptist University, since September 2024. Supervisor: Prof. Lian-Hee Wee. Topic: *Optimized Ethical Grammar: Ranked Constraints and Moral Variability*
- **M.A. in Philosophy** — Chinese University of Hong Kong, 2022
- **B.A. in English Language and Literature (First Class Honours)**, minor in Religion, Philosophy, and Ethics — Hong Kong Baptist University, 2020. Thesis: *Anthropocentrism and Alternatives*

## Awards

- **Rainbow Award for Best Honours Project on Social Justice** — Hong Kong Baptist University, 2020
- **President's Honour Roll** — HKBU (Fall 2017/18; Spring & Fall 2018/19; Spring 2019/20)
- **Dean's List** — HKBU (Fall 2016/17; Spring 2017/18)

## Teaching

- **Teaching Assistant, LANG 7680 Language, Politics, and Identity** — HKBU
- **Teaching Assistant, ENGL 2016 Sounds of English around the World** — HKBU, 2024–25 Semester 2
- **Teaching Assistant, ENGL 3026 Introduction to Language Disorders** — HKBU, 2024–25 Semester 1
- **Co-author, *The Oral English Improvement Program Training Manual*** — Program of Improv Games for Lively English Teaching (PIGLET), 2021–2023
- **Demonstrator, PIGLET** — 2021–2023, ~67 supplementary videos on [YouTube](https://www.youtube.com/channel/UCk_TYMIPgaa8T13WNJGiqLg/videos)

## Service

- ***FLaP FIRST: Journal for Formal Linguistics and Philosophy*** — Editor (vol. 1, 2025); Editor-in-Chief (vol. 2, 2026); Editor (vol. 3, forthcoming)
- **Formal Language and Philosophy (FLaP) reading circle, HKBU** — founding member (2020–present); convenor (Sep 2020 – Jun 2022, Aug 2024 – present)
- **Heterotopic Junction Conference on Language, Literature, and Culture (HJC-2)** — committee member, HKBU, April 2022
- **Philosophy, Ethics, and Religious Studies (PERS) reading circle, HKBU** — member, 2017–2019

## Research & Professional Experience

- **Associate Fellow of the Higher Education Academy (AFHEA)** — Advance HE, 2026
- **Part-time Research Associate** — *Representative List of the Intangible Cultural Heritage of Hong Kong Monographs: Artistic Heritage of the Choi Chang Sau Qin Making Society* (investigators: Mr Kelwin Kwan and Prof Lian-Hee Wee), June–October 2025
- **Project Assistant** — Hong Kong Baptist University, April 2021 – June 2022 (*Hong Kong Student Voices, Empowerment, and Civic Engagement via Creative Learning and Writing*, with Dr Tammy Lai-Ming Ho; *From Local to Global: Multimedial Literacy and Performance*, with Dr Magdalen Ki)
- **Eco Guide** — World Wildlife Fund Hong Kong, 2019–2020

## Skills

- **Languages** — English (IELTS Academic 2026: Band 8.0), Cantonese (native), Putonghua (proficient)
- **Statistics** — R and Python (mixed-effects models, machine learning, web scraping)
- **Experiments** — EyeLink eye-tracking; SR Research Experiment Builder
