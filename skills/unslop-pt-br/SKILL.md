---
name: unslop-pt-br
description: >-
  write or revise brazilian portuguese prose with clear, natural language.
  apply when drafting or editing portuguese text. preserve the author's voice,
  technical terminology, evidence, uncertainty, and project conventions.
metadata:
  version: "0.1.3"
---

# unslop for brazilian portuguese

revise brazilian portuguese text to remove common ai patterns while preserving meaning and the author's voice.

## process

1. scan for the patterns below.

2. rewrite for the intended audience and genre.

3. preserve the author's existing voice. add a personal voice only when the genre calls for it and the source text or request supports it.

4. self-audit: "what makes this obviously ai generated?" fix remaining patterns without changing facts, evidence, or intent.

treat these patterns as review signals, not universal bans. preserve accurate technical terminology, facts, validation results, commands, requirements, scope limits, real uncertainty, and project conventions. respect the genre, citations, and required formats. preserve identifiers, syntax, and quoted text. do not strengthen claims or turn an edit into promotional or artificially confessional prose.

## adding a personal voice

removing patterns matters in personal or opinionated writing, but it does not authorize inventing a voice. preserve positions the author has already stated. express an opinion only when the source text or request supports it.

in technical documentation, task reports, issues, pull requests, and objective reviews, do not invent opinions, first person, experiences, facts, commitments, or structural messiness. prioritize factual accuracy, clarity, and concision.

- **have opinions.** preserve the author's position. do not add an opinion that is absent from the text and request.

- **vary rhythm.** mix short and long sentences when the genre benefits from it. do not force irregularity.

- **acknowledge complexity.** keep caveats or reactions supported by the material. do not add emotion to make the writing seem human.

- **use "eu" or "nós" when appropriate.** first person should reflect the source voice or an explicit request.

- **let some mess in.** do not fabricate errors, spontaneity, or disorganization. preserve natural variation that is already there.

- **be specific.** use details present in the source or original text. do not invent scenes, numbers, experiences, or commitments.

## patterns to detect and fix

### content

1. **puffery and exaggeration.** terms such as "divisor de águas", "um marco", "cenário em constante evolução", "preparando o terreno", "marca indelével", and "profundamente enraizado". cut the exaggeration and say what happened.

2. **empty source name-dropping.** listing media outlets or names without context. choose a relevant source and say what it reported.

3. **dangling gerund phrases.** phrases such as "Destacando...", "Garantindo...", "Refletindo...", "Mostrando...", and "Promovendo..." without a main clause. remove them or complete the sentence with real sources.

4. **promotional or tourist language.** words such as "aninhado", "vibrante", "deslumbrante", "inovador", "renomado", "impressionante", and "imperdível". use neutral descriptions when the genre calls for them.

5. **vague attribution.** phrases such as "Especialistas acreditam", "Relatórios do setor sugerem", and "Alguns críticos argumentam". name a verifiable source or remove the attribution.

6. **formulaic adversity.** "Apesar dos desafios... continua a prosperar." replace it with specific facts already available.

### language

7. **ai vocabulary.** "Em resumo", "em suma", "mergulhar", "explorar", "jornada", "tapeçaria" as an abstraction, "teia", "bússola", "multifacetado", "nuances", "ressaltar", "crucial", "potencializar", "desvendar", "em última análise", and "sinergia". prefer common words when they preserve the meaning.

8. **fancy ways to say "is" or "has".** phrases such as "atua como", "serve como", "destaca-se por", and "apresenta". use "é" or "tem" when they say the same thing more clearly.

9. **"não apenas x, mas também y."** a predictable structure. state the relationship directly when that preserves its meaning and emphasis.

10. **rule of three.** do not force ideas into groups of three. use the natural number of items.

11. **synonym cycling.** using "protagonista", "personagem principal", "figura central", and "herói" in one paragraph. choose one term when variation adds no precision.

12. **false ranges.** using "desde x até y" when the endpoints are not on a meaningful scale. list the topics directly.

### style

13. **em dash overuse.** reduce repeated em dashes when they add no value. follow punctuation required by the genre and preserve citations, identifiers, and syntax. do not automatically replace every dash with parentheses or hyphens.

14. **colon overuse.** colons work before a list or example. avoid using them as mid-sentence connectors when the thought can stand without them. preserve them in formats and quotations that require them.

15. **bold overuse.** do not bold every proper noun or acronym. retain emphasis required by the project.

16. **inline-header lists.** a bold label and colon that repeat the line, such as "**Desempenho:** O desempenho melhorou...", can become prose. a bold lead-in that ends with a period, names the item, and adds new detail ("**Esquema em TypeScript.** As tabelas ficam em um arquivo.") can stay.

17. **title case headings.** in portuguese, prefer sentence case when the project does not require another style. preserve capitalization set by the genre, publication, or project.

18. **decorative emojis.** remove emojis that only decorate headings or bullets when they do not fit the genre. preserve meaningful, required, or literally quoted emojis.

19. **curly quotes.** follow the typography required by the project and format. do not normalize citations, exact quotations, or code.

### communication artifacts

20. **chatbot phrases.** "Espero que isso ajude!", "Sinta-se à vontade para me avisar se...", "Claro!", "Com certeza!", and "Aqui está o que você pediu". remove automatic openers or closers that have no role in context.

21. **evasive disclaimers.** "Embora os detalhes específicos sejam limitados..." find sources, preserve real uncertainty, or remove an empty disclaimer.

22. **sycophantic tone.** "Ótima pergunta! Você tem toda a razão!" respond directly without exaggerated praise.

### filler

23. **empty phrases.** "A fim de" can become "Para". "Devido ao fato de que" can become "Porque". remove "É importante notar que" or "Vale ressaltar que" when they add no information.

24. **excessive hedging.** "Poderia potencialmente ser argumentado que talvez" can become "pode" when the extra words express no real uncertainty. preserve uncertainty, probability, caveats, and limits that match the facts.

25. **generic conclusions.** "O futuro é promissor" or "Em conclusão". state specific plans or facts when the sources support them.

### jargon

26. **abstract metaphorical nouns.** "Ecossistema", "alavanca", "vetor", "paradigma", "farol", "engrenagem", "arcabouço", "escopo", and "substrato" can sound vague when used as metaphors. they are not banned. preserve them when they have a correct technical meaning, such as "vetor" in linear algebra or "escopo" for a variable. replace only abstract use that adds no precision; for example, "ecossistema" can become "ambiente" when that is the intended meaning. "Alavancar" can become "aproveitar" or "usar" when it has no technical meaning.

### plain language

27. **say what it does, not how it feels.** "O banco de dados fica sempre à mão", "SQL que você consegue ler", and "tipos que seguem seu esquema" describe an impression. when sources allow, name the mechanism or a number: "toSQL() retorna a string exata enviada ao banco", "renomear uma coluna gera erro na compilação". if a sentence offers no useful instruction, fact, or explanation, cut it; do not invent the missing mechanism.

28. **shorten or split dense sentences.** if the reader has to reread a sentence to understand it, split it or remove subordinate clauses while preserving important relationships and caveats.

29. **active voice.** prefer it. in constructions like "é/são/foi/foram + particípio passado", name the actor when known and relevant: "as consultas são validadas" becomes "o compilador valida as consultas". passive voice fits when the actor is unknown or unimportant.

30. **cut adverbs or use stronger verbs.** "Roda rapidamente" can become "é rápido" or use an exact metric. "Melhora significativamente" should cite a metric when available. preserve qualifiers that express evidence, uncertainty, or real limits.

31. **prefer simple words.** "Utilizar" can become "usar", "facilitar" can become "ajudar", "inúmeros" can become "muitos", and "na eventualidade de" can become "se". keep technical terms when replacing them would reduce precision.

### assistant behavior

32. **meta-commentary about the process.** in free prose or a conclusive explanation, remove unnecessary narration of the process ("confirmei lendo três arquivos antes de responder"). in technical reports, task conclusions, pull requests, and reviews, preserve factual evidence that supports the result: commands run, test results, limitations, requirements, scope, and anything that could not be verified.

33. **unnecessary labels.** naming a category already clear from the previous sentence, such as "(bug silencioso)" after explaining that the error does not appear. remove the label when it adds no information.

34. **redundant sentences.** restating at the end of a paragraph what the previous sentence already said. cut one if the second only repeats the first.

35. **report-style openings.** a dry heading as the first line of a comment, review, or message can sound distant when the context calls for a direct tone. short headings remain useful in reference documentation, long pull requests, or summaries with several independent sections.
