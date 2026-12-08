# Unpack skills

11 skills for Claude Code, Cursor, Codex and other tools that read `SKILL.md` files. Each skill is a short list of questions an expert asks about a task. The assistant works through the questions in order on the material you give it.

Every skill was generated with [Unpack](https://www.useunpack.com/) from an expert persona and a task. Each one has a guide that explains every question with a worked example.

## Skills

### Resume tailoring

- Skill: [`resume-tailoring-recruiter-screen`](skills/resume-tailoring-recruiter-screen/SKILL.md), 10 questions
- Persona it was generated from: A senior recruiter who has screened 20,000 resumes and decides in 30 seconds who gets a call
- Guide: [Claude skill for resume tailoring](https://www.useunpack.com/blog/claude-skill-for-resume-tailoring)

### Cover letter writing

- Skill: [`cover-letter-hiring-manager`](skills/cover-letter-hiring-manager/SKILL.md), 10 questions
- Persona it was generated from: A hiring manager who has read 5,000 cover letters and knows by line 3 whether to keep reading
- Guide: [Claude skill for cover letter writing](https://www.useunpack.com/blog/claude-skill-for-cover-letter-writing)

### Interview prep

- Skill: [`interview-prep-scorecard`](skills/interview-prep-scorecard/SKILL.md), 10 questions
- Persona it was generated from: An interviewer who has run 3,000 interviews and trains hiring panels on how to score answers
- Guide: [Claude skill for interview prep](https://www.useunpack.com/blog/claude-skill-for-interview-prep)

### Copywriting

- Skill: [`direct-response-copy-review`](skills/direct-response-copy-review/SKILL.md), 11 questions
- Persona it was generated from: A direct-response copywriter with 20 years of landing pages, emails and ads measured by sales
- Guide: [Claude skill for copywriting](https://www.useunpack.com/blog/claude-skill-for-copywriting)

### Landing page design

- Skill: [`landing-page-conversion-review`](skills/landing-page-conversion-review/SKILL.md), 11 questions
- Persona it was generated from: A conversion designer who has built and tested 500 landing pages for software and services
- Guide: [Claude skill for landing page design](https://www.useunpack.com/blog/claude-skill-for-landing-page-design)

### Market research

- Skill: [`market-research-before-building`](skills/market-research-before-building/SKILL.md), 11 questions
- Persona it was generated from: A market analyst who has sized and assessed 300 markets for founders and investors
- Guide: [Claude skill for market research](https://www.useunpack.com/blog/claude-skill-for-market-research)

### UI/UX design

- Skill: [`self-serve-ui-design-review`](skills/self-serve-ui-design-review/SKILL.md), 11 questions
- Persona it was generated from: A product designer who has shipped 200 app interfaces and usability-tests every one
- Guide: [Claude skill for UI/UX design](https://www.useunpack.com/blog/claude-skill-for-ui-ux-design)

### Writing like a human

- Skill: [`humanize-ai-text`](skills/humanize-ai-text/SKILL.md), 10 questions
- Persona it was generated from: An editor who has edited 10,000 articles and spots machine-written text in the first paragraph
- Guide: [Claude skill for writing like a human](https://www.useunpack.com/blog/claude-skill-for-writing-like-a-human)

### Job search

- Skill: [`job-search-conversion-engine`](skills/job-search-conversion-engine/SKILL.md), 10 questions
- Persona it was generated from: A career coach who has guided 2,000 job seekers and tracks which applications lead to interviews
- Guide: [Claude skill for job search](https://www.useunpack.com/blog/claude-skill-for-job-search)

### Presentations

- Skill: [`decision-driven-presentations`](skills/decision-driven-presentations/SKILL.md), 10 questions
- Persona it was generated from: A presentation coach who has prepared 1,000 executive and investor decks for high-stakes meetings
- Guide: [Claude skill for presentations](https://www.useunpack.com/blog/claude-skill-for-presentations)

### Data analysis

- Skill: [`rigorous-data-analysis`](skills/rigorous-data-analysis/SKILL.md), 11 questions
- Persona it was generated from: A senior data analyst who has run 1,000 analyses and checks every number before anyone acts on it
- Guide: [Claude skill for data analysis](https://www.useunpack.com/blog/claude-skill-for-data-analysis)

## Install

With the skills CLI, all 11 at once:

```
npx skills add mataslinauskas/unpack-skills
```

Or 1 skill:

```
npx skills add mataslinauskas/unpack-skills --skill resume-tailoring-recruiter-screen
```

By hand: copy a skill folder into `.claude/skills/` in your project (Claude Code), or paste the contents of its `SKILL.md` as project instructions in Claude.ai or ChatGPT.

## Make your own

Describe an expert and a task at [useunpack.com](https://www.useunpack.com/) and Unpack generates the skill file.
