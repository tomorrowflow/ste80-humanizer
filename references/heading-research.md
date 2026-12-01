# Research: headings that state a point

Research notes for S17. Researched in December 2026. The format follows `reference-research.md`: every claim has a link, and each claim carries one of three labels:

- **Sourced:** a primary or high-trust source says it. The link follows.
- **Sourced (practice):** consulting or training material says it. These sources agree with each other, but most are blogs and handouts, not studies.
- **Observation:** our own reading of real output. No source documents it.

The question: a user rewrote a slide title with the skill. "Szenario 1 klärt mit begrenztem Einsatz, ob powergrids im Markt funktioniert" became "Szenario 1 validiert den Markteintritt von powergrids". Can the skill define how to write headings, in German and in English, for texts in a company setting?

## 1. Summary

1. **Consulting writes slide titles as full sentences.** An "action title" states the takeaway of the slide as a short, complete sentence, not the topic. The method goes back to Barbara Minto's Pyramid Principle at McKinsey. **Sourced (practice):** [slideworks](https://slideworks.io/resources/how-to-write-action-titles-like-mckinsey), [think-cell](https://www.think-cell.com/en/resources/content-hub/using-the-pyramid-principle-to-build-better-powerpoint-presentations), [Umbrex](https://umbrex.com/resources/the-consulting-career-guide/building-strong-consulting-slides/), [Piktochart](https://piktochart.com/blog/mckinsey-style-presentation/).
2. **Active voice.** slideworks: "Use an active voice". Its example changes "The structure and timeline of the project is determined by the Steering Group" to "Steering Group determines project structure and timeline". **Sourced (practice).**
3. **One or two lines, about 15 words.** slideworks: "fit within one or max two lines, up to 15 words". If the message does not fit, the slide carries more than one message and should be split. A German university handout says the same for a two-line "Aussageüberschrift" ([HS Neubrandenburg](https://www.hs-nb.de/storages/hs-neubrandenburg/Hochschule/Digitalisierung/DigitalLehrenUndLernen/LehreWerkstatt_Foliengestaltung_27012022_Handout2.pdf)). **Sourced (practice).**
4. **Two tests.** Does the title have a verb, and could a stakeholder disagree with it? If not, it is a label ([slidescience](https://slidescience.co/?p=3605), [stratrix](https://www.stratrix.com/craft/rewrite-the-slide-title)). Read only the titles in a row: they must tell the story (the "titles test" or "Blättertest", [deckary](https://deckary.com/blog/pyramid-principle-consulting), [Leanpub, consulting slides](https://leanpub.com/sitcompsol)). **Sourced (practice).**
5. **Assertion-evidence.** Michael Alley's research model puts a sentence assertion in the headline and visual evidence in the body ([IEEE ProComm](https://procomm.ieee.org/slide-titles-scratch-that-use-sentence-headers-for-clarity-and-focus-in-slide-design/), [Cornell](https://chec.engineering.cornell.edu/presentation-slides-use-sentence-headers/)). A CMU handout claims up to 32% better retention. We could not verify that figure. **Sourced**, figure unverified.
6. **Technical documentation uses labels.** The Microsoft Writing Style Guide asks for sentence-style capitals and one grammatical form per heading level, with infinitive or verb phrases for tasks ([Microsoft](https://learn.microsoft.com/style-guide/scannable-content/headings)). It does not ask for full sentences. **Sourced.**
7. **ASD-STE100 has no heading rule** that we found. **Unverified.**
8. **German sources are thin.** The FernUni Hagen asks for headings that name the content, with a verb in its example ([FernUni Hagen](https://www.fernuni-hagen.de/zli/blog/mit-system-schreiben-warum-jede-ueberschrift-zaehlt/)). One textbook sample (Hueber) prefers a shortened statement to a full sentence. German consulting decks use the English term "Action Title" or "Folientitel". **Sourced (practice).**
9. **No subordinate clause.** No source states this rule directly. It follows from the 15-word limit, from "one message per slide" and from the consulting examples, which are all single main clauses. **Observation.**
10. **Rewrites shift certainty.** "klärt, ob" left the result open. "validiert" sounds like a result, and the rewrite dropped "mit begrenztem Einsatz". That breaks the fidelity rules, not only a heading rule. **Observation.**

## 2. What the skill does with it

- S17 covers statement headings: slide titles and chapters in decision papers, reports and management texts.
- Label headings in manuals, READMEs and specifications keep the old rules (§20, S4).
- `ste_check.py` flags a Markdown heading of five words or more that has a subordinate clause, a passive verb or more than 15 words (`heading`).
