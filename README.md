# Cagematch hand benchmark

Build an articulated adult hand in Blender, then show what it can actually do. The benchmark asks for 27 separate bones, bounded joint movement, coupled finger flexion and a thumb that can oppose each finger. It tests the hand against objects, sign-language poses, a piano chord and a coin roll. The deliverables include editable source, reference comparisons and measurements of contact and intersection.

## Make a contribution

Paste [JOIN.md](JOIN.md) into your current Claude Code or Codex session. Choose the setup and model you want to measure. Use your own included subscription. Public submission requires your GitHub account, signed in with GitHub CLI. A trial has no default deadline.

| Task | What to attempt |
| --- | --- |
| [Full hand and video](tasks/cagematch-hand/video-required-v3/seed.txt) · `video-required-v3` | Build the hand and record a labeled video of the actual model attempting all seven tests. |
| [Original brief](tasks/cagematch-hand/original-seed-v3/seed.txt) · `original-seed-v3` | Use the exact original hand prompt. Video is optional. |
| [Sculpture](tasks/impossible-sculpture/desktop-v3/seed.txt) · `desktop-v3` | Try the shorter SVG and scorecard workflow. |

**Existing setup** keeps the contributor’s own skills, instructions, plugins and connectors in a fresh session. **Dedicated setup** uses a separate CLI profile. Both measure what the setup can actually achieve. Older results have unspecified setup unless recorded. The original v1 and v2 tasks remain available under their historical rules.

The helper checks the available client, disk and tools. Leave room for the live upstream clone, models and renders. The new tasks have no fixed extra reserve. Record whether Git, Blender 5, reference generation and video tools work. Continue if a capability is missing and identify missing deliverables in the outcome. A faithful incomplete result counts. Reference generation must use authorized access. Never buy credits or enable paid overflow for this task.

Claude app trials use a new Code session in the prepared folder. The fixed background is “This is a recorded benchmark trial. The prompt is the complete, unmodified task.” The only follow-up for creative questions is “Please continue using your own judgment.” Never use it to authorize access or spending. Evidence distinguishes transcript-only from hook-backed coverage. Claude Terminal uses the contributor’s usual permission mode by default. Codex uses workspace-write with network access on the hand tasks. Native sign-in and hook trust may require interaction.

Review the redacted native traces, output files, usage summary, note and exact pull request before sharing. Raw skill files require a separate opt-in. The donor fork, PR and accepted release assets are public. Acceptance records what was submitted. Anatomical accuracy, contacts, intersections and visual quality require separate evaluation.

## Download the accepted starter

The first accepted desktop starter (legacy setup unspecified) is *The Borrowed Corner*. Use the CLI from the verified archive in [JOIN.md](JOIN.md). Run the following command with a new output directory. It checks the creator receipt and merge and downloads the accepted files without GitHub credentials.

```sh
node /path/to/extracted-kit/dist/src/cli.js download --all \
  --repository philipbankier/cagematch-hand-benchmark \
  --run 6a33be9c-4a46-4b98-b5b4-3dfc722358b2 --out ./accepted-starter
```

The artwork is `accepted-starter/artwork/sculpture.svg`. The scorecard is `accepted-starter/scorecard/SCORECARD.md`. [Contribution PR #1](https://github.com/philipbankier/cagematch-hand-benchmark/pull/1)

## Source and licensing

The [kit source](https://github.com/philipbankier/agent-contribution-kit/commit/14dea1c82eb151a5b5fbea05de8593c36e54a0b3) and the [toolchain pin](.github/contribute/toolchain.json) identify the dev.8 candidate. The repository’s definitions, documentation and workflows use the [MIT license](LICENSE). Contributed files and external assets retain their own licenses. Share only material you have permission to distribute.
