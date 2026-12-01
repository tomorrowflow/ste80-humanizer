# Research: how German and English point back to a thing

Research notes on back-references (anaphora): a later word that points to a thing or a statement in an earlier sentence. Researched in December 2026. The format follows `abstract-and-binary-research.md`: every claim has a link, and "unverified" marks a point that no primary source confirmed.

Each claim carries one of three labels:

- **Sourced:** a primary or high-trust source says it. The link follows.
- **Sourced (general style):** a style guide or standard supports the fix, but it does not call the pattern an AI tell.
- **Observation:** our own reading of real output. No source documents it.

The question: German texts from Claude often point back with a bare "das", "dies" or "die" where a person would name the thing again. What is the normal mix in German and in English, and how many bare references should the skill allow?

## 1. Summary

1. **Both languages have four ways to point back.** A personal pronoun (er, sie, es / he, she, it, they), a bare demonstrative (das, dies, der, die / this, that), a demonstrative with a noun (dieser Wert / this value), and the repeated noun (der Wert / the value). A synonym is a fifth way, but S11 already forbids it for terms.
2. **Bare "das" is normal German, but it has one job.** Neuter "das" is the standard German pronoun for a whole statement (a "Komplexanapher"). Linguists treat it as a special case for that reason. "dies" does the same job in a more formal register. **Sourced.**
3. **"der" and "die" as pronouns point at the less prominent thing.** German demonstrative pronouns prefer a non-subject, non-topic antecedent, often the most recent noun. Personal pronouns prefer the subject. "der" is informal, "dieser" is formal. So "Die Datei liegt im Ordner. Die ist zu groß." can point at the wrong noun, and it sounds spoken. **Sourced.**
4. **In expert English, about one sentence-initial "this" in three stands alone.** Swales (2005) found 25% (dentistry) to 56% (philosophy) unattended "this" at the start of a sentence in 80 research articles, with 64% attended on average. Student papers in MICUSP had 27% (Römer and Wulff 2010) and 43% (Wulff, Römer and Swales 2012) unattended. The bare form goes with simple verbs: *be*, *mean*, *do* ("This is", "This means"). **Sourced.**
5. **Style guides want a noun after the demonstrative.** Google: "In many cases, it's best to follow a demonstrative pronoun (like this and these) with a noun." Google's technical writing course adds two rules: repeat the noun if more than five words separate it from the pronoun, and repeat it if a second noun comes between. Markel (technical communication): "In almost all cases, demonstrative pronouns should be followed by nouns." **Sourced (general style).**
6. **German technical writing says the same.** The tekom guideline "Regelbasiertes Schreiben" has two rules under "Vermeidung von mehrdeutigen Konstruktionen": S 101 (avoid pronoun references across sentence boundaries) and S 102 (use unambiguous pronoun references). Leichte Sprache (Kanton Zürich): "Pronomen dürfen nur verwendet werden, wenn der Bezug ganz klar ist. Sonst wiederholen wir das Nomen." German writing guides list "Dies zeigt, dass …" (was genau?) as an unclear reference and name the subject instead ("Die Analyse der Interviews zeigt, dass …"). **Sourced (general style).**
7. **Do not swing to the other extreme.** A repeated name for the continuing topic slows reading compared to a pronoun (the "repeated-name penalty", Gordon, Grosz and Gilliom 1993). Geisler et al. (1985) call the bare "this", under control, "the language's routine for creating a topic out of a central predication". A pronoun for the subject that the text is already about is correct. **Sourced.**
8. **No source names the bare "das" as an AI tell.** For English, the evidence points the other way. GPT-4o uses demonstrative determiners ("this value") at 133% to 137% of the human rate and demonstrative pronouns (bare "this") at 50% to 55% (Reinhart et al. 2024, Table 3). No study measures German LLM output or Claude. The German pattern is **observation**: Claude's German drafts start many sentences with "Das" or "Dies" and a vague verb ("Das zeigt", "Das bedeutet", "Dies führt dazu"). German KI-tell lists that we checked do not name it.

## 2. Sources checked

| Source | What it says | Label |
|---|---|---|
| [Bosch, Katz and Umbach 2007, "The non-subject bias of German demonstrative pronouns"](https://benjamins.com/catalog/slcs.86.13bos) and [Bosch, Rozario and Zhao 2003](https://aclanthology.org/W03-2609/) | Personal pronouns lean to the subject. Demonstrative pronouns lean strongly to a non-subject antecedent. The 2003 corpus study leaves out neuter "das" because it is the propositional anaphor of German. | Sourced |
| [Buchholz and von Heusinger 2024, Frontiers in Communication](https://www.frontiersin.org/journals/communication/articles/10.3389/fcomm.2024.1369290/full) | "der" marks a sentence topic, "dieser" marks a topic shift. Demonstratives pick the less prominent antecedent. "dieser" tends toward formal language, "der" toward informal (citing Patil et al. 2020). In their DeReKo sample of 110 hits: 19 personal pronouns, 14 "der", 2 "dieser". | Sourced (summary of the later sections not read verbatim) |
| [Wulff, Römer and Swales 2012, "Attended/unattended this in academic student writing"](https://www.stat.cmu.edu/~brian/rm/764-2016/papers%20and%20resources%20on%20writing/Wulff%20Roemer%20Swales%20on%20'this'%20cllt-2012-0006.pdf) | 5,827 sentence-initial "this" in MICUSP: 43% unattended. Cites Swales 2005 (25% to 56% unattended in research articles, 64% attended on average), Römer and Wulff 2010 (73% attended), Geisler et al. 1985, Markel 2004, Johnson-Sheehan 2005. Unattended "this" goes with *be*, *mean*, *do*. The authors read it as a text-organizing device, not only "vague reference". | Sourced |
| [Reinhart et al. 2024, "Do LLMs write like humans?"](https://arxiv.org/html/2410.16107v1) | Table 3, GPT-4o vs human (two chunks): demonstrative determiners 137% / 133%, demonstrative pronouns 55% / 50%, nominalizations 209% / 214%. Llama 3 Instruct: demonstratives 75% to 80%, demonstrative pronouns 71% to 99%. | Sourced |
| [Google developer documentation style guide: Pronouns](https://developers.google.com/style/pronouns) | Follow "this" and "these" with a noun: "Set this value to true", not "Set this to true". | Sourced (general style) |
| [Google Technical Writing One: Words](https://developers.google.com/tech-writing/one/words) | More than five words between noun and pronoun: repeat the noun. A second noun in between: repeat the noun. "In many cases, you should simply avoid the pronoun and just reuse the noun." | Sourced (general style) |
| [Siegel and Lieske 2015, trans-kom 8(1)](http://www.trans-kom.eu/bd08nr01/trans-kom_08_01_03_Siegel_Lieske_Barrierefrei.20150717.pdf) | Describes tekom rules S 101 and S 102. A reference across a sentence boundary costs the reader "zum Teil erhebliche kognitive Fähigkeiten". | Sourced (general style); rule text from secondary source |
| [Kanton Zürich: Regeln für Leichte Sprache](https://www.zh.ch/de/webangebote-entwickeln-und-gestalten/inhalt/barrierefreiheit/regeln-fuer-leichte-sprache.html) | Pronouns only when the reference is completely clear. Otherwise repeat the noun. Repeated terms are normal. | Sourced (general style) |
| [Krifka, Vorlesung Texte: Verständlichkeit (HU Berlin)](https://amor.cms.hu-berlin.de/~h2816i3x/Lehre/2006_VL_Text/VL_Text_12_Verstaendlichkeit.pdf) | The farther a pronoun is from its antecedent, the harder the reader resolves it. | Sourced |
| Gordon, Grosz and Gilliom 1993, "Pronouns, names, and the centering of attention in discourse", *Cognitive Science* 17(3) | Repeating a name for the subject that the text is already about slows reading compared to a pronoun. | Sourced (from memory of the paper; not re-read for this note) |
| German KI-tell lists ([eology](https://www.eology.de/news/merkmale-von-chatgpt-typischen-texten-beim-ai-roundtable), [mindtwo](https://marketing.mindtwo.de/blog/typische-chatgpt-phrasen-ki-content-entlarven-und-optimieren), [homepage-helden](https://www.homepage-helden.de/journal/ki-textmuster/)) | None names "Das zeigt" or "Dies bedeutet" as a tell. | Absence noted |

Not read: the Glossa article on German "diese" (bot protection blocked the fetch), the full tekom guideline (paid), the Netzwerk Leichte Sprache rulebook text on pronouns.

## 3. What this means for the skill

The research gives no fixed "correct share" for German. It gives a mechanism and one English number:

- The bare reference is fine when the reader can resolve it at once: it points to the sentence right before, nothing else could fit, and the verb is simple.
- It fails when it points across a paragraph, past a second noun, or at a group of statements ("Dies zeigt, dass …" after three findings).
- Expert English leaves about one sentence-initial "this" in three bare. Technical style guides push that share lower. A reasonable target for the skill: most back-references at the start of a sentence name the thing, and a bare "das", "dies" or "this" appears about once per paragraph at most.
- A personal pronoun for the continuing subject stays. Replacing it with the noun every time is the opposite error.

## 4. The rule

Version 5.3.0 adds this rule to Pass 2 as S16, with a German note in `german.md`:

**Point back clearly.** When a sentence refers to an earlier thing or statement:

1. Keep a personal pronoun (es, sie / it, they) for the subject the text is already about, when only one noun fits by gender and number.
2. Name the thing when the reference crosses a paragraph, when more than about five words or a second noun stand between, or when it points to more than one sentence. Use a demonstrative with a noun ("diese Einschränkung", "this limit") or repeat the noun.
3. A bare "das", "dies" or "this" is fine for the sentence right before, with a simple verb ("Das heißt", "Das ist", "This means"). About one per paragraph. Never two in a row.
4. German: in written text, replace "der", "die" or "das" used as a pronoun for a thing or a person ("Die ist zu groß") with a personal pronoun or the noun. In chats and casual mail, keep them.
5. Do not use a synonym to avoid the repetition (S11).

The checker (`bare-reference`, `d-pronoun`): in German, count sentences that start with "Das", "Dies" or "Diese(s)" followed directly by a verb. In English, count "This", "That" or "These" followed directly by a verb. It flags a paragraph with two or more, and one at the start of a paragraph. In German, it also flags "Der" or "Die" followed directly by a verb.
