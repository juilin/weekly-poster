# Create Weekly Poster

A Codex Skill for turning a one-line topic into a weekly-report poster: visual draft, style choice, then a final image review. It creates artwork, not the report itself.

![Left: sketch of two paper robots revealing a weekly-report sign. Right: the same composition rendered as a layered paper-cut poster.](examples/before-after.jpg)

*Left: composition sketch. Right: polished paper-cut treatment. This original illustration shows the intended difference between the two stages; it is not a recorded end-to-end run of the released skill.*

**[Open the Skill](create-weekly-poster/SKILL.md)** · [See the manual test cases](examples/checks.md)

## Try it

Install the skill inside this repository, not the repository wrapper. On macOS or Linux:

```sh
git clone https://github.com/juilin/weekly-poster.git
mkdir -p ~/.agents/skills
cp -R weekly-poster/create-weekly-poster ~/.agents/skills/
```

If you already installed it, update that existing copy instead of installing another one. Open a fresh Codex session and select `$create-weekly-poster`. For project-only use, copy it under the project's `.agents/skills/` instead. Examples:

- `$create-weekly-poster 這週用紙雕風的天文台，文字是「CV週報完成」。`
- `$create-weekly-poster 沒想法，先提三個。`
- `$create-weekly-poster 只評論這張圖，先別生圖。`

Image generation and reference editing depend on the current environment. If unavailable, the skill delivers prompts and states that it did not generate an image. This repository contains reusable instructions and original demo material, not personal posters, logos or third-party characters.

## License

Apache-2.0. See [LICENSE](LICENSE).
