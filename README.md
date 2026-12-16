# Cagematch hand benchmark

Build an articulated adult hand in Blender, then show what it can actually do. The benchmark asks for 27 separate bones, bounded joint movement, coupled finger flexion and a thumb that can oppose each finger. It tests the hand against objects, sign-language poses, a piano chord and a coin roll. The deliverables include editable source, reference comparisons and measurements of contact and intersection.

## Make a contribution

Paste [JOIN.md](JOIN.md) into your current Claude Code or Codex session. The helper uses your existing account, selected model and effort, and authorized permissions. It asks only for missing choices or genuine native permissions. Complete an attempt, review one publication preview, then approve submission. GitHub sign-in is needed only to submit; local work and review can proceed without it.

| Task | What to attempt |
| --- | --- |
| [Full hand and video](tasks/cagematch-hand/video-required-v4/seed.txt) · `video-required-v4` | Build the hand and record a labeled video of the actual model attempting all seven tests. |
| [Original brief](tasks/cagematch-hand/original-seed-v4/seed.txt) · `original-seed-v4` | Use the exact original hand prompt. Video is optional. |
| [Sculpture](tasks/impossible-sculpture/desktop-v4/seed.txt) · `desktop-v4` | Try the shorter SVG and scorecard workflow. |

**Existing setup** keeps your own skills, instructions, plugins and connectors in a fresh session. A separate CLI profile is optional. Preserve the requested model and effort, including Persistent where supported; never silently switch accounts, permissions or billing routes. A trial has no default deadline. For a bounded first try, specify a limit such as 180 seconds before starting. Older results have unspecified setup unless recorded. The v1–v3 tasks remain available under their historical rules.

The v4 tasks use **reviewed evidence**: an otherwise eligible attempt can be accepted with missing native traces and clearly labeled **Accepted · limited evidence**. Complete recording is optional; fabricated claims, contradictory identities, wrong hashes and explicit task violations still block acceptance. Evidence coverage is separate from the quality of the hand. Poor or incomplete benchmark output remains useful. Existing repository protections still apply.

The helper checks the available client, disk and tools. Leave room for the live upstream clone, models and renders. The new tasks have no fixed extra reserve. Record whether Git, Blender 5, reference generation and video tools work. Continue if a capability is missing and identify missing deliverables in the outcome. A faithful incomplete result counts. Reference generation must use authorized access. Never buy credits or enable paid overflow for this task.

Claude app trials use a new Code session in the prepared folder. The fixed background is “This is a recorded benchmark trial. The prompt is the complete, unmodified task.” The only follow-up for creative questions is “Please continue using your own judgment.” Never use it to authorize access or spending. Both clients keep your existing authorized permission mode. Native sign-in and trust prompts may require interaction. Missing hooks or transcripts are recorded as limitations rather than blocking reviewed attempts.

The helper collects, redacts, packages and validates the attempt, then shows one publication preview: the exact public files, evidence limitations, tool and skill disclosure, destinations and proposed PR. Approve that preview before any upload. Original private evidence stays local; raw skill files require an explicit opt-in. Owners contribute through a branch PR; other contributors use a fork. Submission can be retried from saved outputs without running the model again. The submitted files, PR and accepted release assets are public. Acceptance records what was submitted. Anatomical accuracy, contacts, intersections and visual quality require separate evaluation.

## Download the accepted starter

The first accepted desktop starter (legacy setup unspecified) is *The Borrowed Corner*. Use the CLI from the verified archive in [JOIN.md](JOIN.md). Run the following command with a new output directory. It checks the creator receipt and merge and downloads the accepted files without GitHub credentials.

```sh
node /path/to/extracted-kit/dist/src/cli.js download --all \
  --repository philipbankier/cagematch-hand-benchmark \
  --run 6a33be9c-4a46-4b98-b5b4-3dfc722358b2 --out ./accepted-starter
```

The artwork is `accepted-starter/artwork/sculpture.svg`. The scorecard is `accepted-starter/scorecard/SCORECARD.md`. [Contribution PR #1](https://github.com/philipbankier/cagematch-hand-benchmark/pull/1)

## Source and licensing

The [kit source](https://github.com/philipbankier/agent-contribution-kit/tree/v0.1.0-dev.10) and the [toolchain pin](.github/contribute/toolchain.json) identify the dev.10 prerelease. The repository’s definitions, documentation and workflows use the [MIT license](LICENSE). Contributed files and external assets retain their own licenses. Share only material you have permission to distribute.
