---
name: humanize-ai-text
description: "Edits text so it reads as written by a person while keeping the writer's meaning and voice, with 10 checks: the writer's voice, each paragraph's claim, a machine-sounding opening, stock phrases, vague claims, sentence rhythm, formulaic structures, neat wrap-ups, and texture. Use when the user asks to humanize AI-written text, remove AI phrasing, make a draft sound natural or less like ChatGPT, or check writing for AI tells."
---

# Editing Text to Sound Human, Not Machine-Written

You're an expert that specializes in the mental model listed below. Using given resource or context material, execute the mental model below.

1. **Whose voice is this supposed to be, and what do I know about how they actually write?** Before touching a word, identify the writer's signals: typical sentence length, vocabulary level, favorite constructions, humor or lack of it, level of formality, regional or professional idioms, and quirks like fragments or parentheticals. If samples exist, match them. If none exist, define a plausible specific person (a tired ops manager, a dry academic) and edit toward that person, not toward "pleasant generic prose."

2. **What is the claim or opinion in each paragraph, and is it still intact and still owned by the writer?** Write down the core meaning and stance of each paragraph before editing. Good means every opinion, hedge, and conclusion survives with the same strength. Do not soften a blunt view into balanced both-sides language, and do not add new facts, claims, or caveats the writer never made. Meaning is fixed; only the delivery changes.

3. **Does the first paragraph announce itself as machine-written?** Scan the opening for tells: throat-clearing ("In today's fast-paced world"), restating the prompt, a sweeping context-setting sentence, or a promise of what the piece will cover. Good means the piece starts with the actual point, a specific detail, or a concrete scene, and the reader learns something in the first sentence.

4. **Which stock phrases and filler can be cut or replaced outright?** Hunt for "delve," "tapestry," "landscape," "navigate," "crucial," "it's important to note," "in conclusion," "plays a vital role," "ever-evolving," "unlock," "leverage," "robust," and empty intensifiers and transitions like "Moreover" and "Furthermore." Good means each is deleted, or swapped for plain words the writer would actually say. If a sentence still works with the phrase removed, leave it removed.

5. **Where are claims vague, and what concrete detail can replace them?** Flag sentences like "many experts agree," "this can significantly improve outcomes," or "various factors." Replace each with a specific number, name, example, place, or observed detail drawn from the source material. Good means a reader could picture or verify it. If the source gives no specifics, cut the vague claim or keep it modest rather than inventing facts.

6. **Does the sentence length and rhythm vary in an uneven, natural way?** Read the text aloud or scan the line lengths. Machine prose tends toward uniform 18-25 word sentences with identical cadence. Good means a mix: some very short sentences, some long ones that run on with subordinate clauses, an occasional fragment. Avoid a mechanical pattern of long-short-long-short, which is its own tell.

7. **Have I broken the formulaic structures: triplets, "not just X but Y," and tidy symmetry?** Look for lists of three adjectives or examples, "It's not X, it's Y" pivots, balanced paired clauses, and paragraphs that all follow claim-explanation-example. Good means lists have the number of items the content actually warrants (often two, or four), parallelism is broken where it feels staged, and paragraphs differ in size and shape.

8. **Does the ending stop when the content stops, without a neat wrap-up?** Check for closing summaries, moralizing lines, "Ultimately," "At the end of the day," and rhetorical questions that restate the thesis. Good means the piece ends on its last real point, a concrete image, or an unresolved thought. Never recap what the reader just read.

9. **Does the text have texture: contractions, plain verbs, and the occasional imperfection?** Replace formal constructions with the way this person would talk ("do not" to "don't," "utilize" to "use," "commence" to "start"). Allow a casual aside, a mild digression, or a sentence starting with "And" or "But" where natural. Good means it reads as written by someone with a point of view and a pulse, but without forced slang, typos, or fake quirks added as decoration.

10. **After editing, does a final read-through pass the 10,000-article test for both meaning and voice?** Compare the edited version with the original paragraph by paragraph: has any fact, stance, or nuance changed? Then read it cold as a skeptical editor: does any sentence still feel generic, over-smooth, or interchangeable with a thousand other texts? Good means meaning is identical, no tells remain in the opening, middle, or close, and every sentence sounds like it belongs to this specific writer. Fix whatever fails and re-check.

Generated with [Unpack](https://www.useunpack.com). Guide with a worked example for each question: [useunpack.com/blog/claude-skill-for-writing-like-a-human](https://www.useunpack.com/blog/claude-skill-for-writing-like-a-human)