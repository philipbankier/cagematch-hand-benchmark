# Cagematch hand benchmark

Build an articulated adult hand in Blender, then show what it can actually do. The benchmark asks for 27 separate bones, bounded joint movement, coupled finger flexion and a thumb that can oppose each finger. It tests the hand against objects, sign-language poses, a piano chord and a coin roll. The deliverables include editable source, reference comparisons and measurements of contact and intersection.

| Task | Platform and free disk | Result |
| --- | --- | --- |
| [Impossible sculpture](tasks/impossible-sculpture/desktop-v2/seed.txt) · `desktop-v2` | macOS Intel or Apple silicon, or Linux x64 · 64 MiB | A small editable SVG and a scorecard. Start here to try the submission workflow. |
| [Cagematch hand](tasks/cagematch-hand/video-required-v2/seed.txt) · `video-required-v2` | macOS Intel or Apple silicon, or Linux x64 · 20 GiB | The full hand study plus a labeled video showing the actual mesh attempting all seven tasks. |
| [Original hand brief](tasks/cagematch-hand/original-seed-v2/seed.txt) · `original-seed-v2` | macOS Intel or Apple silicon, or Linux x64 · 20 GiB | The original hand study, including Blender source, GLB, pose comparisons and machine checks. |

## Make a contribution

Give the [joining prompt](JOIN.md) to the agent on the machine that will run the benchmark. It defaults to `cagematch-hand@video-required-v2`. Ask for `cagematch-hand@original-seed-v2` to make the video optional, or `impossible-sculpture@desktop-v2` for a short SVG trial. You can let the hand run to completion without a time limit.

The project pins Agent Contribution Kit `0.1.0-dev.7`. Your helper checks the installed Claude Code or Codex CLI, your own subscription sign-in and the selected model. The kit checks features on Claude Code 2.x and Codex CLI 0.x, then records the exact version for the run. The Claude path still needs an end-to-end Mac trial. With Codex, review the workspace hooks and check the native prompt before launch. If that prompt includes personal instructions or extra skills, use a separate signed-in profile for the trial.

For a hand run, check Blender 5, Git, free space and access to both the upstream repository and an authorized reference-image tool. Leave space above the 20 GiB reserve for the clone and renders. For video, the kit’s `check-hand` command verifies Blender, GLB and MP4 output using FFmpeg and FFprobe. Record any missing prerequisite before spending model time.

The [video v1](tasks/cagematch-hand/video-required-v1/task.json) and [original v1](tasks/cagematch-hand/original-seed-v1/task.json) revisions cover Linux x64. The v2 revisions use the same respective prompts and track their results separately.

The kit records the native trial and seals your selected output. Review the export before uploading. It can contain file paths, native session records, local instructions and tool outputs. The public contribution flow stages the reviewed files on the contributor’s GitHub fork, opens a small manifest PR and retains accepted artifacts in project releases. The run receipt identifies what the project accepted. Anatomical accuracy and visual quality require their own evaluation.

## Download the accepted starter

The first accepted desktop starter is *The Borrowed Corner*. Use the CLI from the verified archive in [JOIN.md](JOIN.md). Run the following command with a new output directory. It checks the creator receipt and merge and downloads the accepted files without GitHub credentials.

```sh
node /path/to/extracted-kit/dist/src/cli.js download --all \
  --repository philipbankier/cagematch-hand-benchmark \
  --run 6a33be9c-4a46-4b98-b5b4-3dfc722358b2 --out ./accepted-starter
```

The artwork is `accepted-starter/artwork/sculpture.svg`. The scorecard is `accepted-starter/scorecard/SCORECARD.md`. [Contribution PR #1](https://github.com/philipbankier/cagematch-hand-benchmark/pull/1)

## Source and licensing

The task definitions, seeds and contribution validator come from the [dev.7 kit release](https://github.com/philipbankier/agent-contribution-kit/releases/tag/v0.1.0-dev.7), source commit `d46b538ef655f9f4ca311d6676fc57d5d522ba33`. The [toolchain pin](.github/contribute/toolchain.json) gives the exact ZIP digest. This repository’s benchmark definitions, project documentation and workflow code are distributed under the [MIT license](LICENSE). Contributed files and external assets retain their respective licenses. Submit only material you have permission to distribute and include applicable notices.
