# Framed Cases

**Voice card:** casual, honest, warm, humble, confident, curious.

---

## Case 1 — Workflow Drill

**The problem**

I built a settings form by just typing one lazy sentence into Cursor, "add a settings form to this app," and let it do whatever it wanted. So I took a look at the email field, and saw that it flashed a little warning if you typed something wrong, so I thought validation's handled.

But it turned out that warning was just the browser doing its own thing, it wasn't something I asked AI to do. You could type anything into that field and it would save it like a real email. I only caught it because I sat there typing nonsense into my own form, which is a slightly embarrassing way to find a bug.

**What I did**

I rebuilt it, but this time I actually told the AI what I meant instead of assuming it would guess right. I listed out every field. I said exactly which library to use for validation, not whatever the AI felt like reaching for. I specified which fields were required, what should count as a valid email, and what should happen if you left something blank and hit submit.

This came down to something I'd been learning about, the idea that AI isn't going to get it right just because it's capable of getting it right. It needs direction, and it needs someone checking its work.

**What came of it**

The validation actually worked this time, and I didn't just trust that it worked, I had it write tests and run them. Empty submissions got blocked, bad emails got rejected, everything I'd asked for was actually there.

But there was another problem. The AI never added a way to actually get to the settings page from the home screen. That problem reminded me that even a careful, detailed prompt doesn't cover everything. You still have to be patient, keep checking, and fill in the gaps yourself.

---

## Case 2 — AppointerApp

**The problem**

I wanted my first real portfolio project, so I chose to make a scheduling app. Small business owners and freelancers using calendars, texting customers by hand to remind them about appointments felt like something worth automating.

**What I did**

I built AppointerApp with React and Next.js. Businesses can customize the site to match their style, add their customers, and set what the reminder email actually says. I originally wanted it to send SMS reminders too, not just email, but that needed paid infrastructure, so I cut it for now. It's not gone for good, the app is built so I can add it back later, just not something I had to solve on day one.

**What came of it**

It's live and usable right now. The email reminder system was the hardest part to get working, delivery just wasn't happening, and I couldn't figure out why. Turned out to be a typo and a wrong API key, buried in the code. AI helped me track it down fast, without it, that bug probably would've taken a lot more of my time.

---

## Before / After

**Generic AI version:**
"This experience taught me the importance of providing clear, detailed instructions to AI tools to ensure optimal, high-quality results."

**My edited version:**
"That problem reminded me that even a careful, detailed prompt doesn't cover everything. You still have to be patient, keep checking, and fill in the gaps yourself."

---

## Bio

I'm a front-end developer learning to work with AI tools the right way, not by trusting them blindly, and not by avoiding them either, but by figuring out where they're actually useful and where I still need to be the one paying attention.

## Contact

Curious how I work or want to talk about a project? [pedrohgr751@gmail.com]
