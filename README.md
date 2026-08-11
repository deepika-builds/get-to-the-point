# Get to the f**ing point

A small response-style skill for Claude Code and Codex.

It makes AI replies easier to understand without removing the technical detail you need. It combines:

- ASD-STE100-inspired plain language: common words, one meaning per term, consistent terminology, short sentences, and active voice.
- A smaller set of scan-friendly ideas adapted from [`i-have-adhd`](https://github.com/ayghri/i-have-adhd): put the point first, suppress tangents, bound lists, and show one next action.

The central rule is simple:

> Translate before you compress. A short answer full of jargon still fails.

## Example

Before:

> Invalidate the server-side cache after the mutation.

After:

> After you save the change, remove the old stored result. This is called cache invalidation.
>
> Technical detail: In Next.js, run `revalidatePath()` after the save succeeds.

## Install in Claude Code

```bash
mkdir -p ~/.claude/skills/get-to-the-point
curl -L https://raw.githubusercontent.com/deepika-builds/get-to-the-point/main/claude/SKILL.md \
  -o ~/.claude/skills/get-to-the-point/SKILL.md
```

Invoke it:

```text
/get-to-the-point Explain this error and tell me what to do first.
```

The Claude version is manual-only. Claude will not invoke it automatically.

## Install in Codex

```bash
mkdir -p ~/.agents/skills/get-to-the-point/agents
curl -L https://raw.githubusercontent.com/deepika-builds/get-to-the-point/main/codex/SKILL.md \
  -o ~/.agents/skills/get-to-the-point/SKILL.md
curl -L https://raw.githubusercontent.com/deepika-builds/get-to-the-point/main/codex/agents/openai.yaml \
  -o ~/.agents/skills/get-to-the-point/agents/openai.yaml
```

Invoke it:

```text
$get-to-the-point Explain this error and tell me what to do first.
```

## Scope

This skill uses selected ASD-STE100 principles. It does not claim formal ASD-STE100 compliance. Formal compliance requires the official standard, its controlled dictionary, the applicable project glossary, and human technical review.

## Attribution

The response-structure ideas are adapted from Ayoub Ghriss's MIT-licensed [`i-have-adhd`](https://github.com/ayghri/i-have-adhd) skill. ASD-STE100 Simplified Technical English is owned by ASD. Refer to the [official ASD-STE100 website](https://www.asd-ste100.org/) for the standard.

## License

MIT. See [LICENSE](LICENSE).
