# Human-computer interaction, and not better pattern detectors, are the answer to human vs AI generated content detection

In April 2023, I drafted a web protocol (which today, I call just a draft baseline) that states that detection of content (especially, written form) by a human actor must involve inspecting the process of creation, and not the outcome (which current AI detectors use).

The design assumption behind the grand misdirected effort of AI detection has been that LLMs are probabilistic output machines, and any program that can detect the existence of probabilistic clusters can act as an AI detector. 

The problem with this assumption is that with time, patterns emitted by LLMs *can* and *will* catch up with human writing. They just need training data that's well-targeted (and not corporate speak). This has not been the case as of today because they had be corporate products first to be commercially viable.

## Why this needs to be addressed today

### **Pangram on Substack:** 

In July, Substack introduced Pangram, an integrated feature that lets writers and readers scan any Substack content for AI usage. 

For anything more than ~100 words, Pangram would emit a % value that represents how much was written by AI versus a human.

CEO Chris Best [quoted on X](https://x.com/chrisbest/status/2079601311302193250) that this their attempt to protect the "commons" so human voices stay discoverable.

Substack paired the tool with a **"How I make this"** disclosure statement plus the ability for writers to pre-scan drafts and dispute mistaken results.

#### **Disclosure:** 

I am a Substack writer, and have used AI sparingly to enrich my work. I have myself made a [locally-runnable AI detector tool](https://niravbhatt.substack.com/p/my-favorite-substacker-writes-verbatim) based on NLP pattern detection approach.

### **Substack writers became the biggest critics:** 

Soon after its release, Pangram became synonymous with witch hunt, citing the persistent false-positive problems that plague AI detectors and the reputational risk for writers they carry. 

A related objection is that it's too permissive: anyone can review a publication and accuse it of using AI, with no controls or guardrails, opening the door to weaponization. 

Others note that a number like **"56% AI-generated"** feels like hard evidence while an author's own account reads as a self-declared claim. This not only harms 100% human generated work, but also creates stigma around legitimate AI-assisted work.

### **The defenders' case:** 

Some writers find the outcry overblown, arguing that Pangram has a comparatively low false-positive rate compared to other detectors in the market. 

The broader pro-transparency view holds that paying subscribers deserve to know how the work they buy was made.

### **A neutral observation:**

In my [rather tiny experiment with Pangram](https://substack.com/@niravbhatt/note/c-301024370), the result was: 

Pangram couldn't flag AI-heavy prose laden with cliché expressions and adjectives that human readers and other AI detectors could clearly flag as AI-written.

# Disclosure about naming of the standard as Web 5.0
At the time of my original Substack post, there was no consensus on what qualified as Web 4.0. I was also unaware of the [Web 5.0](https://x.com/jack/status/1535314738078486533?s=20) defined by Jack Dorsey as early as 2022. So I named this one Web 5.0 at that time. 

Today, even Web 6.0 (neuro-integrated web) and Web 7.0 (decentralized identity OS) are taken.

To avoid future possible conflicts, I name this protocol as Web X.0.

# A note on why I am releasing this on GitHub
My current personal and professional commitments do not allow me to delve into the intricacies involved in making and furthering a web standard. Whether this topic deserves to be a web standard is yet another debate.

But it merits redesign of the web as we know today. I leave the nomenclature to academics and other field experts who have charted this territory better than myself.

So I am leaving this to the community, in the hope that just like Linux stopped proprietary software takeover, this standard, if at all it comes into play, protects human creativity from AI and the slop-corrupt web it would lead to.