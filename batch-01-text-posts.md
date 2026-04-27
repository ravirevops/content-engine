# LinkedIn Content Batch 01 — Text Posts
# Source projects: Signal Intelligence, LinkedIn Comment Scraper
# Ready to copy-paste into LinkedIn

---

## POST 1 — Hot Take
**Best time:** Tuesday or Thursday morning

Your SDR spends 3 hours a day "researching" prospects.

Mine spends 47 seconds.

I built a pipeline that:

→ scans the open web for buying signals (blog posts, podcasts, Reddit threads, job listings)
→ scores each signal for intent using AI
→ finds the decision-maker's email
→ writes a personalised first line based on what they actually said or did

200 signals go in. 60 qualified leads come out. Each one with a reason to reach out that isn't "I saw your company is growing."

The era of "spray and pray" outreach is ending. The people who win will be the ones who know WHY someone is ready to buy — before they even start looking.

I'm building these tools for myself first. Happy to share what I'm learning along the way.

What's the most tedious part of your prospecting workflow right now?

---

## POST 2 — Insight / Framework
**Best time:** Monday or Wednesday morning

The best cold email I ever wrote started with a podcast the prospect recorded 2 weeks ago.

Not their job title. Not their company funding round. Not a generic "congrats on the growth."

They talked for 40 minutes about the exact problem my service solves. In their own words.

That's not a cold email. That's a warm one disguised as cold.

Here's what I've learned building signal-based prospecting tools:

The 3 signals that actually predict buying intent:

1. They wrote about the problem publicly (blog, podcast, Reddit)
2. Their company just posted a job listing for the role that solves it
3. They're engaging with content about the solution (likes, comments)

Everything else is noise.

Most tools start with a list and try to make it relevant.
I start with a signal and work backwards to the person.

Completely different game.

---

## POST 3 — Build Diary
**Best time:** Any day, afternoon slot

Week update on what I'm building:

I have 2 prospecting tools running in parallel now.

Tool 1 → scans the open web for intent signals. Someone writes a blog post about struggling with outbound? Someone appears on a podcast discussing their sales challenges? That's a buying signal. My pipeline catches it, scores it, finds the person, and drafts outreach.

Tool 2 → watches LinkedIn engagement. Someone likes or comments on a post about sales automation? They've just raised their hand. My scraper pulls everyone who engaged, filters for founders and C-suite, enriches with email, and generates a personalised message.

Two different entry points. Same destination: a qualified conversation.

The insight that changed everything: the best prospects aren't in databases. They're leaving breadcrumbs all over the internet. You just need a system that picks them up.

Building both of these with Claude Code. Shipping fast, iterating faster.

What tools are you building right now?

---

## POST 4 — Hot Take / Contrarian
**Best time:** Tuesday or Thursday morning

Hot take: the most underrated buying signal in B2B is a job listing.

Think about it.

A company posts a job for "Head of Demand Gen" →
- They have budget (they're hiring)
- They have a problem (they don't have one yet)
- They have urgency (job listings cost money, they want it filled)
- They're in growth mode (expanding the team)

That's 4 buying signals in one public data point.

And yet almost nobody uses job listings as prospecting triggers. Everyone's still filtering by company size and industry in a database.

I built this into my signal intelligence pipeline. It searches job boards, scores the listings for relevance to what I sell, and finds the hiring manager's contact info.

One client's ICP was "B2B SaaS companies scaling outbound." The job listings alone surfaced 30+ qualified accounts in a week. Every single one had active budget.

Stop starting with lists. Start with signals.

---

## POST 5 — Lesson Learned / Story
**Best time:** Wednesday or Friday morning

I made a mistake tuning my prospecting tool that taught me something important.

My first version was surfacing "thought leaders" instead of buyers.

I'd search for signals about cold email challenges and get back:
→ Marketing influencers writing guides about cold email
→ SaaS bloggers reviewing outbound tools
→ Consultants sharing frameworks

Great content. Completely wrong audience.

None of them were going to hire me. They were competing with me.

The fix was subtle but powerful: I tuned the AI to look for people *experiencing* the problem, not people *teaching about* the problem.

"Agency owner writing about their own outbound struggles" vs. "Expert writing about cold email best practices."

The first one is a buyer. The second one is a competitor.

Once I made that shift, signal quality went through the roof. The prospects coming through were founders actually struggling with lead gen — not people who already had it figured out.

Lesson: in signal-based prospecting, the difference between a lead and noise is often just one word in the query.

---

## POST 6 — Data / Proof
**Best time:** Any day, morning slot

Quick numbers from my prospecting pipeline this week:

Signals scanned: 200+
Qualified after AI scoring: 60
Had verified email: 45
Personalised with specific context: 45
Time to run the full pipeline: under 2 minutes
Cost per qualified lead: ~$0.03

Every prospect came with a reason to reach out:
→ a blog post they wrote
→ a podcast they appeared on
→ a Reddit thread they commented in
→ a job listing their company posted

Not a single "I noticed your company is in the SaaS space" opener.

This is what prospecting looks like when you start with signals instead of lists.

I'm building this as a productised service. If you want early access or want me to run it for your ICP, drop a comment or DM me.

---

## POST 7 — How It Works (Educational)
**Best time:** Monday or Thursday morning

How I find prospects who are actually ready to buy — a breakdown:

Step 1: Define what a "buying signal" looks like for my ICP
→ Blog post about outbound challenges
→ Podcast appearance discussing sales pain
→ Reddit post asking for tool recommendations  
→ Job listing for roles I can replace or support

Step 2: AI generates targeted search queries
→ Not generic. Specific to the signal type and the ICP.

Step 3: Search the open web
→ Not LinkedIn. Not a database. The actual internet — where people share real opinions in their own words.

Step 4: AI scores every signal
→ Is this person experiencing the problem? (not writing about it as an expert)
→ How recent is the signal? (3 days ago > 30 days ago)
→ How strong is the intent? (1-10 score, threshold at 6+)

Step 5: Find the person and their email
→ Extract who wrote/said it
→ Enrich with verified contact data

Step 6: Write a first line that references what they actually said
→ "I saw your podcast with [host] where you mentioned struggling with reply rates"
→ Not "I noticed your company is growing"

The whole thing runs in under 2 minutes.

I'm not selling a tool. I'm building this for my own prospecting and sharing the process.

What part of this would be most useful for your outbound?

---

## POST 8 — LinkedIn Scraper Angle
**Best time:** Tuesday or Friday afternoon

Everyone talks about creating content on LinkedIn.

Almost nobody talks about what happens AFTER someone engages with your content.

Think about it: someone likes your post about sales automation. They're a founder. They run a B2B agency.

That's a hand-raise.

But if you're like most people, those likes just... sit there. Maybe you check a few profiles manually. Maybe you forget.

I built a tool that changes this:

→ Drop in a LinkedIn post URL
→ It scrapes everyone who liked and commented
→ Filters for founders, CEOs, decision-makers
→ Removes recruiters, students, investors (noise)
→ Finds their verified email
→ Generates a personalised message referencing the post they engaged with

"Hey [name], saw you liked my post about [topic]. Thought you might find this useful..."

That's not cold outreach. That's a warm follow-up triggered by their own behaviour.

The people engaging with your content are telling you they're interested. Most people ignore that signal. Don't be most people.

---

## POST 9 — Two Tools Together
**Best time:** Wednesday morning

I run 2 prospecting systems simultaneously. Here's why:

System 1: Open Web Signals
→ Finds people showing buying intent on the open web
→ Blog posts, podcasts, Reddit, job listings
→ They don't know me yet. But I know they have the problem.

System 2: LinkedIn Engagement
→ Finds people engaging with relevant content on LinkedIn
→ Post likes, comments on industry topics
→ They've already shown interest. Now I need to follow up.

System 1 = cold but precise.
System 2 = warm but limited to LinkedIn activity.

Together? They cover both sides.

The person who wrote a blog post about outbound challenges AND liked a LinkedIn post about AI prospecting? That's a top-tier lead.

Most people pick one channel. I layer signals from multiple sources and let the overlap tell me who's most likely to convert.

Signal stacking > single-channel prospecting.

---

## POST 10 — Personal / Founder
**Best time:** Saturday or Sunday

I used to do lead gen the old way.

Open LinkedIn. Search for people. Click through profiles one by one. Copy-paste into a spreadsheet. Try to write something relevant based on a 10-second scan of their headline.

2-3 hours/day minimum. Maybe 30-40 leads. Most of them mediocre.

Now I've built my own tools:

→ One scans the entire open web for buying signals
→ One scrapes LinkedIn engagement for warm leads
→ Both score, filter, enrich, and personalise automatically

Same number of leads in under 5 minutes. Better quality. Every one comes with context.

I'm not sharing this to flex. I'm sharing it because this is what happens when you combine domain knowledge (years in sales/growth) with the ability to build your own tools (Claude Code + APIs).

The biggest competitive advantage in 2026 isn't access to data. Everyone has data.

It's the ability to build custom systems that turn data into action.

What manual process in your workflow would you automate first if you could?
