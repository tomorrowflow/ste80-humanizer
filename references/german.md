# German mode

Read this file when the text is German. It changes some rules of SKILL.md and adds German tells. Where this file and SKILL.md disagree, this file wins for German text. Read "Technical terms stay English" and "Register" before every German rewrite. Sources and open questions are in `german-research.md`.

ASD-STE100 is an English standard. For German, Pass 2 follows the same goals, but it takes its German rules from the tekom guideline "Regelbasiertes Schreiben" (2013) and DIN 8581-1:2024 (Einfache Sprache), as far as their public tables of contents show them.

## What to keep

These features are normal German. Do not remove or "fix" them.

| Keep | Why |
|---|---|
| Subordinate clauses with weil, wenn, dass, damit, obwohl, sodass, der/die/das | They carry the logic. Splitting them makes German sound like a children's book. |
| Perfekt and Präteritum as the writer uses them | Perfekt is normal for results that still hold and in speech. Präteritum is normal in written reports and for sein, haben and modal verbs. Never convert in either direction. |
| Separable verbs (einrichten, anlegen, ausschalten, anfangen) | They are the plain German words. The stiff ones are Fremdwörter like implementieren, initialisieren, evaluieren. |
| Modal particles (doch, ja, eben, halt, mal, schon, wohl) in emails, chats, posts and personal text | They carry the attitude of the writer. "Schick mir mal die Datei" is a request, "Schick mir die Datei" is an order. Cut them only in procedures and reference text. |
| im, am, zum, zur, beim, vom, ins | Standard forms, not contractions. Expanding them can change the meaning. |
| du or Sie, and the gender-fair forms of the source | Keep the register and the writer's system. Do not add, remove or switch gender forms. Use one form per text. |
| Konjunktiv I in reported speech | It marks that someone else said it. |
| German quotation marks „…“ and ‚…‘ | Standard in German prose. Straight quotes only in code, Markdown syntax and UI strings. |
| The Gedankenstrich (en dash with spaces) used now and then, the bis-Strich (9–17 Uhr), the Streckenstrich (Berlin–Hamburg), the Ergänzungsstrich (Ein- und Ausgang) | Correct German typography. |
| Hyphenated compounds (E-Mail-Adresse, 40-Stunden-Woche) | Required by the spelling rules. |
| Spaced abbreviations (z. B., d. h., u. a.) | Correct German form. |
| ß and ss as the source writes them | Do not change the spelling standard. |

## Technical terms stay English

German software and project teams use English terms in German text. A translation sounds odd to them, and it can change the meaning: a "Gate" is a defined check point in a process, a "Tor" is not. Keep these terms as the source writes them. Do not translate them, and do not swap them for a plain German word.

| Keep | Do not translate to |
|---|---|
| Gate, Quality Gate, Stage Gate | Tor, Qualitätstor, Phasentor |
| Pipeline, Build, Release, Deployment, Rollout, Go-live | Bereitstellung, Veröffentlichung, Auslieferung (for Deployment or Release) |
| Branch, Merge, Commit, Pull Request, Merge Request | Zweig, Zusammenführung, Pull-Anfrage |
| Review, Code Review | Überprüfung, Codeprüfung (when the team says Review) |
| Backlog, Sprint, Ticket, Story, Epic | Rückstand, Arbeitsrückstand |
| Feature, Bug, Fix, Hotfix, Workaround | Merkmal, Fehlerbehebung (when the team says Fix) |
| Repository, Framework, Cache, Endpoint, Stakeholder, Roadmap, Use Case, Business Case | Ablage, Zwischenspeicher, Interessengruppe |

The list shows examples, not a limit. A term is a word that names a thing or a step in the team's process, tools or code. If the source uses the English word, keep it. If the source uses the German word, keep that. If in doubt, keep the source word.

- Keep the article and the spelling of the source: "das Gate", "der Branch", "das Deployment", "Quality Gate" or "Quality-Gate".
- Keep anglicized verbs (deployen, mergen, committen, releasen) when the source uses them. Do not replace them with "bereitstellen" or "zusammenführen".
- A Fremdwort that is a term stays too: implementieren (code), generieren (code, reports), validieren, konfigurieren, migrieren. Swap it only where it is stiff general language ("einen Plan implementieren" → "einen Plan umsetzen").
- Never translate a term in a heading or a slide title either.

## Register: plain, not colloquial

Plain German for professional text is written standard German (Schriftsprache), not spoken German. Keep the register of the source. "Plain" means the short, exact word of the same register.

- **Add no spoken forms** to business text, docs, reports or mails to customers, partners and management: kriegen (→ bekommen), gucken (→ ansehen), klappen (→ funktionieren), kapieren, checken (→ prüfen, verstehen), Sache or Ding for a named thing, gibt's, geht's, so'n. Keep them only when the source uses them or the user asks for "locker".
- **Add no modal particles** (mal, halt, eben, ja). Keep the ones the source has.
- **Keep courtesy.** "Bitte", "danke", a greeting and a Konjunktiv II request ("Könntest du …", "Ich würde vorschlagen, …", "Wäre es möglich, …") are politeness. They are not hedges (§9) and not chatbot residue (§22). Do not turn them into commands ("Schick mir …").
- **Keep the writer's stance.** One "aus meiner Sicht", "eher" or "ich schlage vor" marks an opinion as an opinion. Keep it, so that the rewrite does not sound like a verdict.
- **No telegram style.** Prose keeps articles, verbs and full sentences. Fragments belong in tables, labels and slide bullets.
- **Sie stays Sie.** Do not switch to du, and do not use "Hi" or "Hallo" where the source has "Guten Tag" or "Sehr geehrte".

> Source: „Wir würden das voraussichtlich bis Freitag umsetzen können. Könntest du mir bitte die Zahlen schicken?“
> Too casual: „Wir kriegen das bis Freitag hin. Schick mir mal die Zahlen.“
> Right: „Wir können das voraussichtlich bis Freitag umsetzen. Könntest du mir bitte die Zahlen schicken?“

## Sentence rhythm

German prose lives on connected sentences: a main clause, a comma, a subordinate clause. Write that way. One sentence may hold a main clause and one or two subordinate clauses when they belong to one thought.

The German problem is not the number of clauses. It is the distance between the two parts of the verb (the Satzklammer). Keep that distance short. If a long block of information sits between "hat" and "behoben", or between "richten" and "ein", move the block behind the verb or into a new sentence.

> Richten Sie, bevor Sie den Server zum ersten Mal mit dem Netzwerk verbinden und die Benutzerkonten anlegen, die Firewall ein.
> → Richten Sie zuerst die Firewall ein, bevor Sie den Server mit dem Netzwerk verbinden und die Benutzerkonten anlegen.

> Beim Export gibt es gerade ein Problem. Sobald es mehr als 10 000 Zeilen sind, schlägt er fehl.
> → Der Export schlägt gerade fehl, sobald es mehr als 10 000 Zeilen sind.

Prose paragraphs average 15 to 20 words per sentence, as in English. Split a sentence when it holds a chain of three or more subordinate clauses, or a clause inside a clause inside a clause. In German, a comma may join two main clauses ("Der Server startet neu, danach ist die Seite wieder erreichbar."). In English, it may not.

## Pass 1 changes

| § | German rule |
|---|---|
| 1 | "nicht nur …, sondern auch" is correct German, but German Wikipedia lists it as an AI tell. Act when it repeats or when the contrast is staged. One real contrast stays. Also watch "Es geht nicht um X. Es geht um Y." and the half form "Das ist nicht nur ärgerlich." without a "sondern": it still stages a contrast, so state the point ("Das ist ärgerlich und …"). The same goes for "X statt Y", "kein X, sondern Y" and "Das heißt nicht, dass …". German Wikipedia names the "nicht … sondern" contrast as a tell. |
| 6 | Pairs count too. "Je Zeile entscheidet das Produktteam, ob es die Antwort hält und belegt oder korrigiert" spells out both outcomes of a decision. "Entscheiden" and "prüfen" already say that the result can go either way. Name the action: "Das Produktteam prüft jede Antwort und belegt oder korrigiert sie." Keep both outcomes only if each needs its own next step. Also watch "ob … oder nicht", "mit oder ohne", "unabhängig davon, ob". Do not touch "bzw." or "jeweils" for this reason alone: people use them often. |
| 7 | Watch sentences that start with "Darüber hinaus", "Des Weiteren", "Zusätzlich", "Außerdem", "Ferner", "Allerdings". ChatGPT starts German sentences with them much more often than people do. More than one per paragraph is a tell. |
| 8 | Do not ban the Gedankenstrich. Act on density: more than about one pause dash per paragraph is a tell. Replace an em dash (—) with a German en dash or a comma. Never touch ranges, routes, list dashes or hyphens. Do not remove every dash: dash-free text is a newer AI tell. |
| 9 | A Konjunktiv II request ("könntest du", "würde ich vorschlagen", "wäre es möglich") is politeness, not a hedge. Keep it. |
| 10 | Drop the English hyphen rule. Instead, fix open compounds from English style: "Software Entwicklung" → "Softwareentwicklung". |
| 14 | "und" between two claims where the source gives a cause. "Die Service Description schweigt zu diesen Punkten und ohne Auskunft bleibt ein Viertel der Liste ohne Preisgrundlage" hides the "daher". Write the link: "Die Service Description regelt diese 12 Leistungen nicht. Daher fehlt für sie eine Preisgrundlage." |
| 15 | German form of the rider: a Partizip I after a comma ("…, die Bedeutung unterstreichend") or ", was … unterstreicht". |
| 18 | A document that acts like a person: "die Service Description schweigt zu", "der Vertrag verrät", "die Zahlen erzählen", "die Liste bleibt stumm". Duden gives "schweigen" for a text only as a figure of speech. In German law a party keeps silent, not a document. Write what the document contains: "regelt nicht", "enthält keine Regelung zu", "nennt keinen Preis für". Keep the plain verbs of contracts and statutes: "der Vertrag sieht vor", "bestimmt", "regelt", "enthält". Also watch "X bleibt ohne Y" for "X hat kein Y" ("ein Viertel der Liste bleibt ohne Preisgrundlage" → "für 12 Leistungen fehlt die Preisgrundlage"). "Das bleibt ohne Folgen" is normal German. |
| 20 | German has no title case. Nouns keep their capital, adjectives and verbs in headings do not ("Die Neuen Funktionen" → "Die neuen Funktionen"). |
| 21 | Turn English quotes in German text (“…”, "…" in prose) into „…“. Keep the source's system if it is consistent. |
| 22 | Keep the courtesy of a real mail: greeting, "bitte", "danke", "Viele Grüße". Remove only the chatbot phrases in the list below. |
| 25 | Structure the reader never saw: "je Zeile", "pro Spalte", "der Eintrag", "diese Punkte", "ein Viertel der Liste". The writer worked from a table or a list, and the reader gets only the mail. Name the thing the row stands for and give the count: "je Zeile entscheidet" → "für jede Antwort entscheidet"; "ein Viertel der Liste" → "12 der 48 Leistungen". If the table is in the mail or attached, "je Zeile" is fine. |

All other tells (§2 to §5, §11 to §13, §16, §17, §19, §23, §24, §26) apply as in SKILL.md. Use the German word lists below.

## German tells

| § | Watch for |
|---|---|
| 2 | Die Zahlen sprechen für sich, Die Daten sprechen eine klare Sprache |
| 3 | im Kern, letztlich geht es um, am Ende des Tages |
| 4 | Tauchen wir ein, Lass uns eintauchen, Hier ist, was du wissen musst, "Kernpunkt:", "Kurz gesagt:", "Unterm Strich:", der springende Punkt ist |
| 6 | entscheidet / prüft, ob … oder …; ob … oder nicht; mit oder ohne; unabhängig davon, ob (weak alone) |
| 9 | könnte möglicherweise, kann unter Umständen eventuell, potenziell möglicherweise |
| 12 | nahtlos, maßgeschneidert, ganzheitlich, essenziell, vielfältig, umfassend, innovativ (weak alone) |
| 13 | spielt eine wichtige / zentrale / entscheidende Rolle, Meilenstein, Wendepunkt, Schlüsselmoment, unterstreicht die Bedeutung, tief verwurzelt, ein Zeugnis für |
| 16 | atemberaubend, im Herzen von, eingebettet in, reiches kulturelles Erbe, unbedingt besuchen |
| 17 | Experten sind sich einig, Branchenberichte, Beobachter, Einige Kritiker argumentieren |
| 18 | dient als, fungiert als, stellt … dar, verfügt über, bietet (where "ist" or "hat" fits); das Dokument schweigt / verrät / erzählt / bleibt vage; X bleibt ohne Y |
| 22 | Natürlich!, Sicherlich!, Gerne!, Gute Frage!, Ich hoffe, das hilft, Lass mich wissen, Möchtest du, dass ich …, Ich hoffe, diese Nachricht erreicht Sie wohlauf |
| 23 | Bis zu meinem letzten Update, Stand meines letzten Wissensupdates, basierend auf verfügbaren Informationen, Obwohl spezifische Details begrenzt sind |
| 25 | je Zeile, pro Spalte, der Eintrag, diese Punkte, ein Viertel der Liste; In diesem Artikel werden wir …, Die folgende Tabelle zeigt …, a closing "Fazit" or "Herausforderungen" section, Zusammenfassend lässt sich sagen, Abschließend |
| new | English calques: "macht Sinn" (→ ist sinnvoll, ergibt Sinn), "am Ende des Tages" (→ letztlich), "der Elefant im Raum", "realisieren" for "merken", "in 2024" (→ 2024, im Jahr 2024) |
| new | False ranges: "von Start-ups bis zu Konzernen" for members of a set |
| new | Uniform text: steady sentence length, few commas, the same connectors |

## Pass 2 changes

| S | German rule |
|---|---|
| 1 | Keep a subordinate clause that carries the reason, condition or result. Split chains of subordinate clauses and nested clauses. |
| 2 | Same limits. A Paarform ("Nutzerinnen und Nutzer"), a number with its unit and "z. B." count as one word. A compound counts as one word. |
| 6 | Name the actor when it matters: "Die Daten werden vom Server geprüft" → "Der Server prüft die Daten". "man", the Zustandspassiv ("Die Datei ist gespeichert") and a passive with an unknown actor are fine. Avoid "ist zu prüfen" and "Es wird empfohlen, …" when the reader is the actor. |
| 7 | Allowed: Präsens, Präteritum, Perfekt, Futur I. Avoid Plusquamperfekt chains and Futur II. Präsens in instructions. |
| 8 | German Nominalstil: "Die Durchführung der Migration erfolgt am Freitag" → "Wir migrieren die Daten am Freitag". Replace empty Funktionsverbgefüge: zur Anwendung kommen, zum Einsatz kommen, Verwendung finden, Berücksichtigung finden, eine Entscheidung treffen, in Erwägung ziehen. Keep the ones with their own meaning: in Kraft treten, zur Verfügung stellen, in Betrieb nehmen. |
| 9 | Keep the source's modal verb. "muss nicht" means "not required", "darf nicht" means "forbidden". Never swap one for the other. "werden" can mean future, passive or a guess ("Sie wird jetzt zu Hause sein"). Keep "sollte" for advice. |
| 10 | Prefer the German word only for general language with no technical meaning: verwenden (not utilisieren), absagen (not canceln). Keep established business and technical terms in English (see "Technical terms stay English"): Gate, Deployment, Review, Meeting, Workshop, Feedback. Prefer the written word to the spoken one (see "Register"). Drop the phrasal-verb rule. |
| 11 | One term per thing. Also one gender-fair form and one order of a Paarform per text. |
| 12 | Replace the noun-stack rule. At most two genitives in a row ("die Prüfung der Einhaltung der Vorgaben des Datenschutzes" → "prüfen, ob die Datenschutzvorgaben eingehalten werden"). Give a long compound a hyphen for clarity (Datenbank-Verbindungsfehler). Do not split compounds into word groups. |
| 15 | Semicolons: avoid, as in English. Strict mode: no spoken forms with an apostrophe (gibt's, geht's) and "zum Beispiel" for "z. B.". Never expand im, zum, beim. |
| 16 | Neuter "das" is the normal German pronoun for the statement right before ("Das heißt, …"). Keep it there, one per paragraph at most. Name the thing when "das" or "dies" opens a paragraph, sums up several sentences or follows a second "Das …" sentence: "Das zeigt, dass …" → "Der Testlauf zeigt, dass …", "Dies führt dazu, dass …" → "Das Speicherlimit führt dazu, dass …". "der" and "die" as pronouns ("Die Datei ist groß. Die lässt sich nicht öffnen.") point to the less prominent noun and sound spoken. In written text, use "er", "sie", "es" or the noun. Keep them in chats and casual mail. |
| 17 | A statement heading (Folientitel, Kapitel einer Entscheidungsvorlage) is one Hauptsatz with the verb in second position. No Nebensatz with "dass", "ob", "weil", "wenn", "damit" or "sodass". No passive ("wird validiert") and no Nominalstil ("Validierung des Markteintritts"): both turn the claim into a label. A label heading ("Kosten", "Nächste Schritte") stays a noun phrase. Keep the certainty of the text: "klärt, ob" or "testet" stays open, "validiert" or "belegt" announces a result. "Szenario 1 klärt mit begrenztem Einsatz, ob powergrids im Markt funktioniert" → "Szenario 1 testet powergrids mit kleinem Budget im Markt". |

S3 to S5, S11, S13 and S14 apply as in SKILL.md. Strict mode: "can, must, will" become "können, müssen, werden", but check the negation and the meaning of "werden" every time.

## Examples

> Wir behoben den Fehler im Login. Er tritt nicht mehr auf.
> → Wir haben den Fehler im Login behoben, er tritt nicht mehr auf.

> Implementieren Sie die Konfiguration gemäß der Dokumentation.
> → Richten Sie die Konfiguration so ein, wie es die Dokumentation beschreibt.

> Darüber hinaus spielt das Quality Gate eine zentrale Rolle, bevor ein Release aus dem Branch in Produktion geht.
> → Bevor ein Release aus dem Branch in Produktion geht, läuft es durch das Quality Gate.
> Wrong: „Bevor eine Veröffentlichung aus dem Zweig in Produktion geht, läuft sie durch das Qualitätstor.“

> Darüber hinaus unterstützt das Tool CSV-Dateien. Zusätzlich bietet es eine API. Des Weiteren ist es nicht nur schnell, sondern auch sicher.
> → Das Tool liest CSV-Dateien und hat eine API, mit der Sie die Daten auch automatisch abrufen können.

(The last example drops "schnell" and "sicher" only because the source gives no facts for them. Keep both if the source gives facts.)

> Der Export schlägt bei Dateien über 2 GB fehl. Das liegt am Speicherlimit. Das bedeutet, dass wir einen größeren Server brauchen.
> → Der Export schlägt bei Dateien über 2 GB wegen des Speicherlimits fehl, daher brauchen wir einen größeren Server.

> Kannst du mir mal kurz die Datei schicken?
> → Keep as is in a chat or an email.

## Checker

`python scripts/ste_check.py --lang de FILE` uses German word counting, German abbreviations, the German tells above and German typography. `--lang auto` (the default) picks German when German function words dominate.
