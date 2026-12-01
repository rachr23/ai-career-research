# Portfolio Plan — IS117

**Student:** Rachell Rivera (`rachr23`)  
**Research record:** https://rachr23.github.io/ai-career-research/  
**Portfolio:** https://rachr23.github.io/ai-career-research/portfolio/index.html

## Reader and goal

**Persona hypothesis, not an interview:** A busy recruiter or hiring manager wants to understand my interest in data analytics, finance, and business and quickly inspect evidence of my work. My [career direction](direction.md), [job research](job-descriptions.md), and [comparison](comparison.md) inform this plan.

## Two design approaches: Modernist vs. Postmodernist

| Design element | Modernist | Postmodernist |
| --- | --- | --- |
| Overall style | Clean, minimal, functional | Bold, experimental, expressive |
| Typography | Consistent, readable, clear hierarchy | Oversized or unconventional typography |
| Layout | Organized grids, spacing, and predictable navigation | Asymmetry, unexpected arrangements, and visual contrast |
| Reader experience | Helps recruiters scan qualifications and projects quickly | Can communicate personality but may make information harder to find |
| Fit for this portfolio | Strong match for data analytics, finance, and business audiences | Better suited to a more experimental creative identity |

**Decision: Modernist.** I chose a modernist direction because my target audience includes recruiters and hiring managers who need to find my education, projects, skills, and résumé quickly. A clean layout, readable type, and consistent navigation prioritize the evidence behind my work rather than visual distractions. I can still use a distinctive accent color and strong headings without sacrificing usability.

**How this guides the site:** Keep the existing single-page structure with clear sections, simple project cards, and direct professional links. Modernist versus postmodernist is the **visual-design comparison**; single-page versus multi-page is a separate information-architecture choice, not the two design approaches being evaluated here.

## User stories, essential features, and observable checks

A **user story** describes what a visitor wants to do on my portfolio and why, from the visitor's point of view rather than the designer's. The format is: **“As a [type of user], I want to [action], so that I can [goal].”** The following stories are planning hypotheses about visitor needs, not claims from interviews.

| User story | Essential feature | Planned observable check |
| --- | --- | --- |
| **1.** As a recruiter, I want to learn about the candidate's background so that I can determine whether they may be a good fit. | Clear introduction and About Me section describing education and career interests | Open on desktop and phone; confirm the name, education, and career interests are readable and easy to find |
| **2.** As a hiring manager, I want to view the candidate's projects so that I can evaluate their skills and supporting evidence. | Projects section with descriptions and direct links to all three project repositories | Click each project and repository link on a phone; confirm each leads to the correct work |
| **3.** As a recruiter, I want to access the candidate's LinkedIn and GitHub so that I can learn more about their professional background. | Clearly labeled LinkedIn and GitHub links | Open both links and verify that they lead to the candidate's own profiles |
| **4.** As a hiring manager, I want to open the candidate's résumé so that I can review qualifications and experience. | Prominent résumé link to a readable document | Open the résumé on phone and desktop; confirm it loads and is readable without signing in |
| **5.** As a visitor, I want to navigate the portfolio easily so that I can find relevant information quickly. | Simple section navigation and mobile-responsive layout | Navigate to About, Projects, and Contact on desktop and phone; confirm links work and text is not cut off |

**Observable checks** are specific actions that show whether the feature works. For example, a résumé link is not verified merely because it appears on the page: someone must open it and confirm the document is readable. **These checks are planned, not completed test results.**

## Professional destinations

- GitHub: https://github.com/rachr23
- LinkedIn: www.linkedin.com/in/rachell-rivera-36892626b
- Project repository 1 (career research and portfolio): https://github.com/rachr23/ai-career-research
- Project repository 2 (UNFORM): https://github.com/rachr23/is117-brand-studio
- Project repository 3 (Still Coffee group project, in development): https://github.com/rachr23/still-coffee
- Résumé: https://rachr23.github.io/ai-career-research/Rachell%20Rivera%20Resume.pdf (PDF uploaded; portfolio button added, pending live-site verification) 

## Visual choices and honest persuasion

Keep the current clean, modern, approachable portfolio design with strong headings, simple navigation, generous spacing, and project cards. It should feel professional and distinct from the darker UNFORM streetwear branding. Describe actual coursework, research, and interests accurately; do not invent accomplishments, interviews, or results.

## Technology decision

Keep plain HTML/CSS for the portfolio page and VitePress for the existing research documentation. A complex JavaScript framework is unnecessary for this checkpoint.

## Peer review and decisions

- Peer feedback issue: **awaiting link**
- Response/decision (implement, investigate, defer, decline): **pending actual feedback**
- Linked commit/PR referencing issue number: **pending**
- Verification result: **not yet observed**
- Reviewer retry: **pending**
- Open work: confirm professional links, get peer feedback, record changes and real test results.

## Change and open-issue note

**Changed:** Added this portfolio plan comparing two approaches and defining five user stories, essential features, and observable checks.  
**Open:** Group project contributions are in progress and peer-review evidence needs completion; verify the résumé and LinkedIn links on the published site.

**AI assistance:** AI helped draft and structure this plan. I will review the claims, verify links, and record actual feedback and tests before submitting.

## Additional layout and build-tool comparison

**Layout A — single-page portfolio (chosen):** An introduction, About, Projects, and Contact in one scrolling page. A recruiter can quickly scan my qualifications without opening many pages.

**Layout B — multi-page portfolio:** Separate About, Projects, and Résumé pages allow more detailed write-ups, but add clicks and more navigation work. I chose Layout A for now because it is simpler for busy readers. A separate project-details page can be added later if a project needs deeper explanation.

**Tools considered:** Plain HTML/CSS with VitePress for my research site versus React with a framework such as Next.js. React supports reusable interactive components and state, while my existing mostly static portfolio can be maintained with HTML/CSS and hosted on GitHub Pages without a new application framework. If I later add interactive dashboards, I could evaluate React and Next.js again. GitHub Pages is a static host, so any future framework would need a compatible static export or different hosting. I checked that these decisions match my repository structure, but I have not yet implemented a React version.

**First build priority:** Correct, visible links to the résumé, professional profiles, and all three project repositories. **Later:** Interactive analytics case studies once I have real work to present.

## React documentary connection

One React concept relevant to my site is a **component**, a reusable interface element. If I rebuilt my portfolio in React, each project card could be a `ProjectCard` component with a title, short description, and repository link. This would keep the presentation consistent as I add projects. **State** would be useful if I later added a filter that switches between business, data, and web projects: the selected filter is information that changes when a visitor clicks. My current HTML/CSS page does not require React state. This is my application of the course's React concepts; it is not a claim about a specific scene or quote from the documentary. I still need to watch the assigned video and adjust this section to reflect a point I actually learned from it.

## Accessibility, mobile use, privacy, and recovery plan

- **Keyboard:** Press Tab from the top of the page and confirm that every navigation, project, résumé, GitHub, and LinkedIn link can be focused and activated with Enter. Verify that focus is visible.
- **Phone:** Open the published page at a narrow screen width and tap the project links and résumé. Check for horizontal scrolling, clipped text, unreadable cards, and difficult-to-tap links.
- **Privacy:** Publish only contact details and documents I have chosen to make public. Keep private career reflection and class-only discussion in Canvas. Avoid analytics that gather unnecessary personal information; use no public form requiring visitor contact details.
- **Mistake and recovery:** If a reader follows a wrong or broken project link, ensure the card has a clear project name, a working repository destination, and a simple route back to the portfolio.
- **Accessibility details:** Check text/background contrast, meaningful link labels, alternative text for any informative images, and permission to use photographs and fonts.

## Discovery and measurement plan

- **Search title:** Rachell Rivera | Business & Information Systems Portfolio
- **Description:** NJIT Business & Information Systems student exploring data analytics, financial analysis, and business, with research and selected projects.
- **Sharing channel:** LinkedIn, with a short introduction to my portfolio and an invitation to review my projects.
- **Suggested link preview:** Site title, a short projects-oriented description, and a simple original branded image.
- **What to measure:** Whether a new visitor can find and open a project repository on a phone without help. I can ask three classmates to attempt that task and record the number who succeed and where they get stuck in a simple spreadsheet. Optional later tool: privacy-conscious web analytics, after checking consent and data-collection requirements. **No results are claimed yet.**

## AI review and decisions

I asked AI to examine the existing plan, identify missing assignment requirements, and review one major choice at a time:

1. **Layout decision — accept:** Keep a simple single-page, modernist portfolio because readers need fast access to evidence. I checked the actual HTML structure in the repository.
2. **Framework suggestion — defer:** Do not rebuild the static portfolio in React just to use a framework. Its reusable components would be useful for more interactive work later. I checked the current site uses HTML/CSS and VitePress.
3. **Privacy decision — accept:** Keep personal career reflection in Canvas instead of putting it on the public site; audit existing content for personal reflections.
4. **Links decision — improve:** Connect each project card to its real source repository rather than linking only to general research sections. This is a planned content improvement, not a completed website change.

I read and revised these suggestions against my goals rather than automatically accepting every AI proposal. These decisions are planning work, not a claim that all page changes or tests have been completed.

## Actual GitHub peer feedback — Issue #1

A classmate opened [Issue #1: Make the research sections in the README clickable](https://github.com/rachr23/ai-career-research/issues/1). They observed that the README lists sections as plain text and suggested direct links. **Decision: implemented in commit [`cf11fdc`](https://github.com/rachr23/ai-career-research/commit/cf11fdc86ea48babcdfe2dedb10488c250156f75)**, because this makes it easier for recruiters and classmates to inspect evidence quickly. The README change references `#1` in the commit. The reviewer has been asked to retry the navigation before the issue is closed.

**The Still Coffee group project now has its own repository:** [still-coffee](https://github.com/rachr23/still-coffee). The shop is a prototype; team contributions and review are still in progress.

**Separate classmate story test still needed:** Ask a classmate to paraphrase Story 2 (finding a group project's code on a phone) and try its links; record their exact observation and the change I make. Do not report this as complete until the classmate actually tests it.

## Remaining verification log

| Item | Status |
| --- | --- |
| Portfolio plan and draft decisions | Documented |
| Issue #1 README improvement | Implemented, linked to commit; reviewer retry pending |
| Actual React documentary viewing | Student to complete |
| Keyboard and phone checks | Planned; results not yet recorded |
| Real LinkedIn, résumé, and project links on the portfolio page | Need live verification and any corrections |
| Group project repository link | Added: Still Coffee; prototype under development |
| Classmate user-story test and reviewer retry | Requested/pending; no outcome claimed |
