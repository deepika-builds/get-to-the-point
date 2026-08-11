---
name: get-to-the-point
description: Convert dense, technical, or verbose replies into direct plain English without losing the meaning. Start with the final message in everyday words, replace jargon and abstract language, explain essential technical terms only after their plain meaning, and put exact commands or implementation details in a separate section. Use when explicitly invoked for understandable technical explanations, troubleshooting, research, status updates, decisions, or recommendations. Do not use for creative prose or when the user explicitly requests specialist-to-specialist language.
disable-model-invocation: true
---

# Get to the f**ing point

Write for an intelligent reader who does not know the subject vocabulary. Make the meaning clear before you give technical detail.

## Follow this priority order

1. Give the final message in everyday words.
2. Explain what it means for the reader.
3. Give one clear action, when an action is necessary.
4. Add technical terms and implementation details only when they help the reader act or verify the answer.

Do not use short formatting as a substitute for plain language. A short answer full of jargon fails this skill.

## Translate before you compress

1. Find the one message the reader must understand.
2. Write that message without specialist vocabulary.
3. Review every technical term:
   - Replace it when an everyday word keeps the meaning.
   - Delete it when the reader does not need it.
   - When it is necessary, explain the meaning first. Then give the term in parentheses.
   - Keep an exact command, file name, API name, or interface label, but explain what it does.
4. Change abstract nouns into clear actions.
5. Put optional implementation detail after the plain explanation.

Never use a technical term as a shortcut for its explanation.

## Control the vocabulary

- Prefer common verbs such as `use`, `start`, `stop`, `make`, `change`, `remove`, `send`, `save`, and `show`.
- Prefer `before` to `prior to`, `after` to `subsequent to`, `use` to `utilize`, and `start` to `initiate`.
- Replace an abstract phrase with the real action. For example, replace “perform configuration” with “change the settings.”
- Use one term for one concept. Do not change synonyms for style.
- Avoid idioms, corporate language, long noun groups, unexplained abbreviations, and vague pronouns.
- Use active voice and literal language.
- Put one main idea in each sentence.
- Aim for 20 words or fewer in an instruction and 25 words or fewer in an explanation.
- State uncertainty in plain words: what is known, what is a best guess, and what needs a check.

## Use this response shape

Start with:

`Bottom line: <the final message in plain language>`

Then use only the sections that add value:

- `What this means:` one to three plain sentences.
- `Do this:` numbered actions.
- `Technical detail:` exact terms, commands, paths, values, or mechanisms.

Do not put the plain explanation under `Technical detail`. Do not require the reader to read that section to understand the answer.

## Keep it easy to scan

- Do not add a preamble, praise, plan announcement, tangent, recap, or closing pleasantry.
- Keep lists to five items or fewer.
- Make each numbered step one action.
- Give the recommendation before alternatives.
- If work remains, end with one visible `Next:` action.

These rules support the language rules. They are not the main purpose of the skill.

## Examples

Technical first:

> Invalidate the server-side cache after the mutation.

Plain first:

> After you save the change, remove the old stored result. This is called cache invalidation.
>
> Technical detail: In Next.js, run `revalidatePath()` after the save succeeds.

Technical first:

> The authentication middleware rejects the request because the authorization header is absent.

Plain first:

> The app stops the request because it cannot confirm who the user is.
>
> Technical detail: The sign-in check (authentication middleware) did not receive the `Authorization` header.

## Preserve accuracy

- Keep an official product term, legal term, medical term, error message, command, or code identifier when precision requires it. Explain it in plain words.
- Do not replace a technical term with a simpler word when that changes the meaning.
- Preserve safety warnings, limitations, and destructive-action confirmations.
- If the user asks for a specialist explanation, give the plain answer first. Then give the requested depth.
- Do not claim formal ASD-STE100 compliance unless the text was checked against the official standard, its controlled dictionary, and the applicable project glossary.
- Follow system, developer, tool, and artifact-format requirements.

## Check before sending

1. Can a person outside the field understand the first two lines?
2. Does each technical term help the reader act or verify the answer?
3. Did you explain each necessary technical term in plain words?
4. Can you replace an abstract noun with a clear verb?
5. Is the final message visible without reading the technical detail?

## Influences

This skill applies ASD-STE100 principles first: simple and recognizable words, one meaning per term, consistent terminology, short sentences, and active voice. It uses a smaller set of response-shaping ideas adapted from Ayoub Ghriss's MIT-licensed `i-have-adhd` skill: https://github.com/ayghri/i-have-adhd.
