# Build brief: Get Haysed draft site (gethaysed.com)

You are building a **rough first draft** of a one-page website. Work fast: a working, good-looking draft in about 10 minutes beats a perfect one later. Show Matt the draft when it's up.

## Where to build it

- Put the files in `/var/www/haysadvisory.group/gethaysed-draft/` (you, moneybags, own this folder; no sudo needed).
- The draft will be viewable at `https://haysadvisory.group/gethaysed-draft/`.
- Add `<meta name="robots" content="noindex, nofollow">` so search engines skip the draft.
- Do **not** touch any other file in `/var/www/haysadvisory.group/`. Do not change nginx or anything that needs sudo.
- Plain static files only: `index.html` and `styles.css` (no frameworks, no build step, no JavaScript unless truly needed).

## Who it's for

Small business owners in Phoenix (trades, shops, local services). Busy people who are great at their work and don't want to think about technology. Write for them.

## The positioning (most important)

**Big business know-how, small business results.** We help small businesses lower costs and grow. Sell the **outcome**, never the method.

- Do NOT explain how anything is done. Do NOT name tools or tech (no "AI answering service," "CRM," "SEO," "automation," "workflow," "Google Business Profile"). The "how" is for the sales call.
- Plain English. Short sentences. No jargon.

## Look and feel

- Professional but relaxed. Warm, not corporate. Not blocky. **Not tacky** (no cartoon graphics, no clip art, no script or handwriting fonts, no emoji).
- Fonts (Google Fonts): headings in **Fraunces** (soft, warm serif), body in **Nunito Sans**. Generous line height. Big, readable text.
- Colors: deep navy `#0E1E38` for text and the header/footer, warm Phoenix-sun orange `#E8833A` for buttons and accents, warm cream background `#FBF7F1`, white cards with soft rounded corners and light shadows.
- Mobile first: one long scrolling page that looks great on a phone, then scales up.
- Lots of white space.
- Photos: use clearly labeled placeholder boxes (soft gray, rounded) with a caption like "Photo: local business owner at work." Matt will drop in free-license photos (Unsplash/Pexels) later. Do not hotlink or download random images.

## Page sections, in order (draft copy; you can tighten wording, keep the meaning)

**1. Header:** "Get Haysed" wordmark on the left (Fraunces). On the right, a small orange button: "Book a free call."

**2. Hero**
- Headline: **Big business know-how. Small business results.**
- Subhead: Lower your costs and grow your business, without the big-company price tag.
- Orange button: **Book a free 20-minute call**
- Small line under the button: "Phoenix-based. Real person. No sales pitch."
- Placeholder photo beside or below.

**3. Three promises** (three cards, an icon-free simple heading plus one plain sentence each; no tools named)
- **Never miss a sales opportunity.** Every call and every lead gets answered and followed up, so customers don't slip through the cracks.
- **Spend less time on busywork.** Get hours back every week to do the work you're actually good at.
- **Get found by more customers.** When people near you search for what you do, they find you first.

**4. Big business know-how** (short section; the point is "here's what we've done for big companies, and we bring that same thinking to you, sized for a small business")
- Heading: **The same playbook the big companies use, sized for you.**
- Short paragraph: Matthew Hays spent 20+ years helping some of the country's largest service companies cut costs, serve customers better, and put AI to work. Now he brings that same know-how to small businesses, without the big-company price tag.
- Three stat tiles: **$150M+** cost savings · **$30M+** revenue growth · **20+ years** in service operations
- One line: "Led AI and automation strategy for operations with thousands of employees."
- Small logo-style text line (plain text, no real logos): Hilton · AAA · Northwestern Mutual · TELUS International · JPMorgan Chase · Express Scripts
- Keep this section modest. It's proof, not bragging.

**5. How it works** (three numbered steps, horizontal on desktop, stacked on phone)
1. **Call.** A free 20-minute conversation about your business.
2. **Plan.** We show you where you're losing time and money, and what to fix first.
3. **Done.** We put it in place. You get back to work.

**6. Simple pricing**
- "Plans from **$100 a month**. Everything else is quoted up front. No surprises."
- Do not list what's inside a plan.

**7. About Matt**
- Heading: **Hi, I'm Matt.**
- Short, warm paragraph: Phoenix-based. Spent his career inside big companies figuring out how to do more with less. Started Get Haysed because small business owners deserve the same tools and thinking, explained in plain English, from someone who picks up the phone.
- Placeholder photo: "Photo: Matt."

**8. Final call to action**
- "Let's talk about your business." + orange button **Book a free 20-minute call**

**9. Footer (navy)**
- Get Haysed, a service of Hays Advisory Group LLC · Phoenix, AZ
- matthew@haysadvisorygroup.com · (302) 566-5228

## Buttons and contact

- No booking system yet. Every "Book a free call" button links to:
  `mailto:matthew@haysadvisorygroup.com?subject=Free%2020-minute%20call`
- Show the phone number as a tap-to-call link: `tel:+13025665228`

## Hard rules

- No fake testimonials, reviews, client names, or star ratings. Do not mention Hank or any client.
- Use the numbers exactly as written: $150M+, $30M+, 20+ years. Don't invent other stats.
- Don't name the bank or describe how results were achieved.

## When you're done

1. Confirm both files are in `/var/www/haysadvisory.group/gethaysed-draft/`.
2. Check `https://haysadvisory.group/gethaysed-draft/` returns 200.
3. Tell Matt the link and list anything you weren't sure about.
