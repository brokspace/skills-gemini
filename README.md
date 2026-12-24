# skills-gemini

Skills for building with the **Gemini API** (text, embeddings and RAG, Live API, CLI) from Google's public Gemini skills repository, packaged for [Brokspace](https://github.com/brokspace/brok).

> **Third-party source.** Community import from [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills), not an official Brokspace skill and not affiliated
> with or endorsed by the upstream authors. The skills keep their original license: **Apache-2.0**.

This is a **skill shard**: Markdown, references and the upstream helper scripts. brok runs nothing on install, it
asks for no permissions and sends nothing.

| Skill | What it does (upstream description) | License |
|---|---|---|
| `/gemini-api-cli` | Call the Gemini API from the shell with gemini-api. Use for media generation (images, TTS, music, video), file and YouTube analysis, audio/v... | Apache-2.0 (repo LICENSE) |
| `/gemini-api-dev` | Use this skill when writing code that calls the Gemini API for text generation, multi-turn chat, multimodal understanding, image generation,... | Apache-2.0 (repo LICENSE) |
| `/gemini-embeddings-rag` | Use this skill when building retrieval-augmented generation (RAG) with the Gemini API: generating and searching embeddings, choosing a vecto... | Apache-2.0 (repo LICENSE) |
| `/gemini-live-api-dev` | Use this skill when building real-time, bidirectional audio/video streaming applications with Gemini Live 1 (gemini-live-1), Gemini Live Dup... | Apache-2.0 (repo LICENSE) |
| `/gemini-omni-flash-api` | Use this skill for generative video editing, text-to-video, image- and video-referenced video generation, first-frame-to-video, first-and-la... | Apache-2.0 (repo LICENSE) |
| `/genie-4-live-world` | Use this skill when building real-time interactive world generation and simulation apps with Genie 4 (models/genie-4) over the Live Interact... | Apache-2.0 (repo LICENSE) |

## Install

Needs brok 0.37 or newer. In your workspace:

```sh
brok shard install https://github.com/brokspace/skills-gemini
brok skill export          # makes the skills available to your coding agent
```

Some skills call tools of their own (Python, Node, a CLI); each SKILL.md says which.

## Upstream, license and credits

| | |
|---|---|
| Source | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills), path `skills/` |
| Pinned commit | [`f4f25e3c8b55af599231b0a00f97dfd56d031cb2`](https://github.com/google-gemini/gemini-skills/tree/f4f25e3c8b55af599231b0a00f97dfd56d031cb2/skills) |
| License | Apache-2.0, shipped unmodified: the upstream [`LICENSE`](LICENSE) at the root, which covers every skill (the upstream skill folders carry none of their own) |
| Copyright | Copyright Google LLC (see LICENSE) |
| Authors | The upstream authors and contributors of [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills/graphs/contributors). All credit for the skills is theirs. |
| Changes | Modified by Brokspace (Apache-2.0 section 4(b)): the frontmatter `description` of `skills/gemini-api-dev/SKILL.md`, `skills/gemini-live-api-dev/SKILL.md`, `skills/gemini-omni-flash-api/SKILL.md`, `skills/genie-4-live-world/SKILL.md` is shortened to brok's 400-character limit, keeping its meaning and trigger words; the exact diff is [`patches/0001-shorten-skill-descriptions.patch`](patches/0001-shorten-skill-descriptions.patch). Everything else in the skill folders is a byte-for-byte copy of the pinned commit; `scripts/check.sh` fails if they drift. Brokspace adds only the packaging: `shard.json`, `UPSTREAM.json`, this README, `scripts/` and `.github/`, under the MIT license in [`LICENSE-BROKSPACE`](LICENSE-BROKSPACE). |

Names such as Anthropic, Claude, OpenAI, Codex, Google and Gemini are trademarks of their owners and are used here
only to say where the skills come from.

Left out of this shard on purpose:

- Nothing: every skill in `skills/` at this commit is included. Google ADK samples (google/adk-samples) are agents, not skills, and are not part of this shard.

## Update from upstream

```sh
scripts/sync.sh                 # re-pull at the pinned commit (must change nothing)
scripts/sync.sh <new-commit-sha> # move the pin; fails if a skill lost its LICENSE or it is no longer Apache-2.0, MIT or BSD
git diff -- '*LICENSE*' '*NOTICE*'  # a person reviews every license and notice change before the pull request
scripts/check.sh
```

Then bump `version` in `shard.json`, note the new commit in `CHANGELOG.md` and open the pull request against
`staging`. The skills list lives in `UPSTREAM.json`: add a skill only after checking its folder's license at the
new commit.

## Release

A `v<version>` tag on `main` builds `skills-gemini-<version>.tar.gz` with an attestation (see
`.github/workflows/release.yml`); `hub-evidence.yml` then records the checker's result on the Shard Hub.
