# Build brief v3: haysgroup.ai, Matt's dedicated AI website

You are building a **rough first draft** of Matt's dedicated AI site. It has two parts: a **home page**, and an **Insights** section where Matt publishes AI best practices, lessons learned and opinions, and readers send him questions. Work fast: a working, good-looking draft beats a perfect one later. Show Matt the link when it's up.

## Where to build it

- Put the files in `/var/www/haysadvisory.group/ai-draft/` (you, moneybags, own this folder; no sudo needed).
- The draft will be viewable at `https://haysadvisory.group/ai-draft/`. It moves to **haysgroup.ai** later, so use **relative links only**. Never hard-code the domain in internal links.
- Add `<meta name="robots" content="noindex, nofollow">` to every page while it's a draft.
- Do **not** touch any other file in `/var/www/haysadvisory.group/`. Do not change nginx or anything that needs sudo.
- Plain static files: HTML and one shared `styles.css`. No frameworks, no build step, and JavaScript only if truly needed.

## File layout

```
ai-draft/
  index.html                 home page
  styles.css                 shared styles
  insights/
    index.html               Insights home: list of posts, newest first
    _template.html           blank post template Matt reuses
    ask.html                 "Ask Matt a question" page
    posts/                   one HTML file per post
  feed.xml                   RSS feed of posts
  PUBLISHING.md              how Matt publishes (see below)
```

## Who it's for (most important; make this obvious within 5 seconds)

**Owners, CEOs and COOs of growing companies with roughly 50 to 1,000 employees.**
- They know AI matters, but nobody in the company owns it, and they don't have an in-house AI team.
- They're willing to bring in outside know-how and try something new.
- They are NOT big enterprises with their own AI departments, and NOT tiny owner-run shops. (Tiny shops go to Get Haysed.)

Typical pains, in their words:
- "We know we should be using AI, but we don't know where to start."
- "We bought a tool, and nobody really uses it."
- "Our people are buried in manual, repetitive work."
- "Leads and customers slip through the cracks."
- "We can't afford a big consulting firm, and we don't trust the hype."

## The big idea

**Your company doesn't need an AI department. It needs someone who's done this before.**
Supporting idea: AI is the newest member of your team. Run it like one. Give it a plan, a job, a manager and results to hit. That discipline comes from Matt's 20+ years running large frontline operations.

## Look and feel

- A sibling of haysadvisory.group, so it clearly belongs to the same firm.
- **Logo:** the white serif "H" inside a thin circle (same as haysadvisory.group; reuse its `.brand-mark` style: Georgia serif, thin circular border).
- **Fonts:** Georgia for headings, matching the parent site. Clean system sans-serif for body. Do not add any other font.
- **Colors:**
  - Navy `#172C3D` for the header, footer and text.
  - Cream `#F4F3ED` for the background.
  - One accent, electric blue `#2F80ED`, for buttons and highlights.
- Modern, calm and confident. No robot images, glowing brains, circuit-board graphics or "futuristic" clichés. Lots of white space. Phone first.
- Photos: soft gray rounded placeholder boxes with captions. Don't download or hotlink images.

## Home page sections, in order

**1. Header (same on every page):** logo plus wordmark "Hays Advisory Group" with a small "AI" tag. Nav links: Home · Insights · Ask Matt. Button on the right: "Book a conversation."

**2. Hero**
- Headline: **Your company doesn't need an AI department. It needs someone who's done this before.**
- Subhead: For owners, CEOs and COOs of growing companies ready to put AI to work, with real savings and without the big-firm price tag.
- Button: **Book a 30-minute conversation**

**3. Sound familiar?** Five short cards using the pains listed above.

**4. Who we work with**
- "You're a fit if…" checklist:
  - You have roughly 50 to 1,000 employees.
  - Nobody on your team owns AI yet.
  - You want results you can measure, not experiments.
  - You're open to doing things differently.
- Small line under it: "Smaller, owner-run business? Get Haysed is built for you." Link to https://gethaysed.com
- One line: "Not a fit: companies looking for someone to code or build AI software."

**5. How we work: run AI like part of your team.** Five plain steps:
1. **Find it.** Where AI saves the most time and money in your business.
2. **Plan it.** What it does, what your people do, and who owns it.
3. **Put it to work.** Start small, prove it, then grow.
4. **Measure it.** Real numbers: hours saved, costs cut, customers served.
5. **Keep improving.** AI gets managed like any member of your team.

Keep this at the results level. **Do not describe any method, tool, product or system in detail.**

**6. Proof: big-company results, brought to growing companies**
- Featured line, exactly: "At one of the world's largest banks, the learning automation I deployed helped frontline employees close 67% of their performance gap, saving an estimated $100 million-plus."
- Three stat tiles: **$150M+** cost savings · **$30M+** revenue growth · **20+ years** in service operations
- One line: "Led AI and automation strategy for operations with thousands of employees."
- Plain-text line: Hilton · AAA · Northwestern Mutual · TELUS International · JPMorgan Chase · Express Scripts

**7. Ways to work together** (three cards; no prices; "Scoped after a conversation")
- **AI Readiness Check:** A short, fixed-scope look at where AI fits in your business and what it's worth.
- **AI Roadmap and Quick Wins:** A clear plan and the first wins in place, so your team sees results fast.
- **Fractional AI Leader:** Matt acts as your part-time head of AI, owning the plan and results without a full-time hire.

**8. Latest insights:** heading "Insights" plus the three newest post cards from the Insights section, and a link: "Read all insights →"

**9. About Matt:** Short paragraph:
- Matthew Hays spent 20+ years inside large service companies, running frontline operations and leading AI and automation strategy.
- Now he helps growing companies get the same results without building an AI department.
- He writes and speaks on putting AI to work in real operations, and is available for advisory councils, panels and industry groups.
- Phoenix-based.
- Placeholder photo: "Photo: Matt."

**10. Final call to action:** "Let's talk about where AI fits in your business." Button: **Book a 30-minute conversation**

**11. Footer (navy)**
- "An AI practice of Hays Advisory Group LLC · Phoenix, AZ"
- matthew@haysadvisorygroup.com · (302) 566-5228
- Links: haysadvisory.group · gethaysed.com

## Insights section (Matt's publishing home)

**Purpose:** build Matt's name as a go-to voice on running AI in real operations, the kind of person national AI councils and panels invite. It should read like a respected practitioner's journal, not a marketing blog.

**Insights home (`insights/index.html`)**
- Heading: **Insights** with the subhead: "Practical lessons on putting AI to work, from 20+ years running real operations."
- Category filter links:
  - **Best Practices**
  - **Lessons Learned**
  - **Perspective** (his opinions)
  - **Reader Questions** (his answers to questions people send)
- A post list, newest first: title, category, date, reading time and a one-line summary.
- A box at the bottom: "Have a question about AI in your business? Ask Matt." It links to `ask.html`.
- An RSS link to `feed.xml`.

**Each post page**
- Title, category, date, reading time, and the byline "By Matthew Hays."
- Comfortable reading layout: narrow column, large text, good line spacing.
- At the end:
  - A short author box: photo placeholder, one line about Matt, and a "Book a conversation" button.
  - "Have a question about this? Ask Matt." linking to `ask.html`.
  - Previous and next post links.

**Ask Matt (`insights/ask.html`)**
- Heading: **Ask Matt.**
- Text: "Send me your question about AI in your business. I answer the best ones in Reader Questions (no names or company details unless you say it's OK)."
- No server-side form yet. A button opens an email: `mailto:matthew@haysadvisorygroup.com?subject=Question%20for%20Insights`
- No public comments for now. Do not add Disqus or any other third-party comment widget or tracker.

**Starter posts:** create **two placeholder posts** so the layout can be seen. Each one gets:
- Its title and category.
- The label "Draft: placeholder text" at the top.
- 2–3 short paragraphs of neutral placeholder text that clearly isn't Matt's opinion.

The two posts:
- "Why most AI tools never stick" (Lessons Learned)
- "AI is your newest employee. Manage it like one." (Perspective)

Do **not** write opinions, claims or advice in Matt's name.

**`_template.html`:** a blank post page with clearly marked spots for title, category, date, summary and body.

**`PUBLISHING.md`:** plain-English steps for the publishing routine. Matt writes a post (text or Markdown) and tells Claude Code "publish this as a [category] post." Claude Code then:
1. Copies `_template.html` into `insights/posts/` with a short web-friendly filename.
2. Fills in the post.
3. Adds the post to the top of `insights/index.html`, to the home page's latest-three, and to `feed.xml`.
4. Updates the previous and next links on the neighboring posts.
5. Checks the new page loads, and reports the link.

## Buttons and contact

- Every "Book" button links to: `mailto:matthew@haysadvisorygroup.com?subject=AI%20conversation`
- Phone as a tap-to-call link: `tel:+13025665228`

## Hard rules

- Use the numbers and the 67% line exactly as written. Don't invent stats, clients, testimonials or logos.
- Never name the bank or say "top-3 bank."
- Never mention or describe an orchestration engine, a proprietary platform, a patent or "patent pending."
- Don't use the words "staffing," "talent" or "recruiting."
- Don't name AI vendors or tools.

## When you're done

1. Confirm all the files above are in `/var/www/haysadvisory.group/ai-draft/`.
2. Check that the home page, the Insights home, both posts and the Ask page each return 200.
3. Tell Matt the link and list anything you weren't sure about.
