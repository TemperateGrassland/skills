---
name: agent-writing-style
description: ALWAYS invoke this skill before you write or edit any text for engineers or stakeholders, including pull request descriptions, commit messages, design docs, specs, runbooks, release notes and incident summaries. It sets the required writing standard (ASD-STE100 and Amazon style). Other skills use it as their writing standard.
---

# Agent writing style

This skill is the shared writing standard for all software development lifecycle (SDLC) skills. It combines Amazon-style narrative writing with ASD-STE100 Simplified Technical English (STE). When the two disagree, use the stricter rule.

## How other skills use this skill

A calling skill adds one line: "Write all prose to the `agent-writing-style` skill." The calling skill sets the document type and structure. This skill controls the words and sentences.

## Rules

### 1. Sentences
- Procedural sentences (instructions): 20 words maximum (STE).
- Descriptive sentences: 25 words maximum (STE). This is stricter than the Amazon limit of 30 words.
- Write one instruction per sentence.
- Use the imperative for instructions: "Run the migration." Do not write "The migration should be run."
- Use the active voice. Name the actor.
- Use simple tenses: present, past and simple future. Do not use "-ing" forms as verbs or nouns where a simple verb works.
- Do not use noun clusters of more than three words. Rewrite "database connection pool timeout value" as "the timeout value for the connection pool".

### 2. Paragraphs
- Write in full prose. Do not use bullet points in narrative documents unless the content is a true list, such as steps or parameters.
- Keep one topic per paragraph.
- Write a maximum of six sentences per paragraph.
- Start each paragraph with its main point.

### 3. Words
- Use one word for one meaning. Do not change terms for variety. If you write "service", do not later write "component" for the same thing.
- Use approved STE words where possible: "start", not "initiate"; "use", not "utilize"; "help", not "facilitate"; "make sure", not "ensure" if the reader must act.
- Spell out every acronym the first time you use it: "service level objective (SLO)".
- Explain jargon the first time you use it, or replace it with a plain word.
- Do not use weasel words: "very", "significantly", "robust", "seamless", "various", "some", "soon".

### 4. Data over adjectives
- Replace adjectives and adverbs with numbers. Write "p99 latency fell from 840 ms to 210 ms", not "latency improved dramatically".
- Give the source or the method for each metric.
- Give dates, not relative times: "by 2027-01-15", not "next sprint".
- If you do not have the number, say so: "We have not measured this." Do not guess.

### 5. The "so what" test
- After each paragraph, ask: "So what? Why does the reader care?"
- If the paragraph does not change a decision, an action or the reader's understanding, delete it or add the consequence.
- State the consequence in the same paragraph: "This reduces on-call pages by 30 a week, which frees 4 engineer-hours."

## Review checklist

Before you finish, check the text against these questions. Fix each failure.

1. Does any sentence exceed 20 words (instructions) or 25 words (descriptions)?
2. Does any sentence use the passive voice or hide the actor?
3. Is any acronym or jargon term not spelled out at first use?
4. Does any adjective or adverb stand where a number or fact should be?
5. Does any paragraph fail the "so what" test?
6. Does any paragraph have more than six sentences or more than one topic?
7. Did you use two different words for one thing?
8. Are there bullet points where prose is correct?

## Example

Before: "We significantly improved the robustness of the CI pipeline by utilizing various caching strategies, which should help developers move faster."

After: "We added dependency caching to the continuous integration (CI) pipeline. Median build time fell from 14 minutes to 6 minutes over 300 builds. Each engineer now waits about 40 fewer minutes each day."
