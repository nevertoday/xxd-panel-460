<div align="center">

# XXD Panel 460｜Pastel Guide Map

**Keeps the photo above and redraws below it a pastel flat-line guide map, with a title and one short line.**

<a href="README.md">简体中文</a> · <strong>English</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ar.md">العربية</a>

</div>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 460 · 01 · Valley village"><br><sub>01 · Valley village</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 460 · 02 · Seaside boardwalk"><br><sub>02 · Seaside boardwalk</sub></td>
  </tr>
</table>

<p align="center"><sub>Top: the original photo. Bottom: the same photo in this style.</sub></p>

## What it is

A Skill for AI agents such as Claude Code and Codex. Give it a photo and it paints a finished PNG following the original Panel 460 prompt.

- **What it looks like:** The upper half keeps the photograph as it was taken, and any new lettering sits below. The lower half turns the subject, the objects and the space into icon-like symbols, stacked at uneven scale into an undulating band of scenery: one even outline weight, hard-edged flat colour with no gradients, and silhouettes layered so near and far come from overlap, not from light and shadow. Hues follow the photo but stay a high-key pastel of close, low-contrast colour, with warm accents, clean, translucent, bright and friendly. Both sides rise and cradle the middle, one side heavier than the other; the band runs off the left, right and bottom, an even margin holds the top, and the upper middle is one pale tinted field with only a few small symbols. A title and a small subtitle sit on that axis, naming a place or an object from the photo, like the lettering on a guide-map cover, and a bubble above holds one short spoken line; any language, simplified characters when Chinese is used, and no musings.
- **Keywords:** Even single-line contour · Hard-edged flat colour, no gradients · High-key pastel of close hues · Valley-shaped scenery band · Title, subtitle and speech bubble
- **What you can make:** A top–bottom comparison (photo above, design below), a left–right comparison, the design alone, or a wallpaper set for phone, tablet, desktop and watch. Pick several at once, at any ratio or exact pixel size.
- **What it is not:** Not a filter and not a template: every image is redrawn from your photo, and each photo is its own job.

## Get started in three steps

**1. Install.** Works with Claude Code, Codex and other agents that support Skills:

```bash
npx skills add https://github.com/nevertoday/xxd-panel-460 --skill xxd-panel-460
```

Then restart your agent session. You can also `git clone` this repository and link the folder to `~/.claude/skills/xxd-panel-460` or `~/.codex/skills/xxd-panel-460`.

**2. Make sure your agent can generate images.** This Skill has no image model of its own; it uses your agent's image generation, preferably GPT Image 2.

- Codex works as is when its built-in image generation is on.
- Claude Code and other agents without built-in image generation need an OpenAI-compatible image API. It takes about five minutes: see [Setting up image generation](#setting-up-image-generation).

Not sure? Just try it. If images can't be generated, the Skill stops and tells you before doing any work.

**3. Send a photo and say one sentence:**

> Use xxd-panel-460 to turn this photo into a 3:4 top–bottom poster with an English title.

If your request is complete, it starts right away; anything you left out (layout, ratio, text) it asks about, usually in one or two questions. Results are PNGs in a new folder under `~/Desktop/xxd/xxd-panel-460/`.

## Which photos work best

**Works well**

- A place with clear layers: a valley village, a pier, a pastel alley, a flower field
- One recognisable thing: a cat, a bicycle, a cup of coffee, an ice cream
- A small scene with spatial structure: a seat by a window, a person in a meadow, a hand holding a photo

**Not a good fit**

- Requests for gradients, modelled light and shadow, or a dark high-contrast palette; the lower half stays flat, overlapped and high-key pastel
- Requests for musings, long copy or several text blocks; only a title, a small subtitle and one short spoken line
- Abstract images with no place, object or spatial structure to turn into a scenery band
- Photos whose interest is dense signage and tiny print, which the lower half reduces to symbols

## Samples

Each image below is a finished result this Skill made from one photo. The top–bottom and left–right sets use different photos.

### Top–bottom: photo above, design below

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 460 · 01 · Valley village"><br><sub>01 · Valley village</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 460 · 02 · Seaside boardwalk"><br><sub>02 · Seaside boardwalk</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-03.png" alt="XXD Panel 460 · 03 · Pink-walled alley"><br><sub>03 · Pink-walled alley</sub></td>
    <td width="50%"><img src="./assets/examples/sample-04.png" alt="XXD Panel 460 · 04 · Tulip field"><br><sub>04 · Tulip field</sub></td>
  </tr>
</table>

<details>
<summary>Show 14 more</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-05.png" alt="XXD Panel 460 · 05 · Path through wheat"><br><sub>05 · Path through wheat</sub></td>
    <td width="50%"><img src="./assets/examples/sample-06.png" alt="XXD Panel 460 · 06 · Coffee by the window"><br><sub>06 · Coffee by the window</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-07.png" alt="XXD Panel 460 · 07 · Picnic fruit basket"><br><sub>07 · Picnic fruit basket</sub></td>
    <td width="50%"><img src="./assets/examples/sample-08.png" alt="XXD Panel 460 · 08 · Meadow sheep"><br><sub>08 · Meadow sheep</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 460 · 09 · Lakeside egret"><br><sub>09 · Lakeside egret</sub></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 460 · 10 · Country-lane bicycle"><br><sub>10 · Country-lane bicycle</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-11.png" alt="XXD Panel 460 · 11 · Fair-weather cumulus"><br><sub>11 · Fair-weather cumulus</sub></td>
    <td width="50%"><img src="./assets/examples/sample-12.png" alt="XXD Panel 460 · 12 · Morning mist on the lake"><br><sub>12 · Morning mist on the lake</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-13.png" alt="XXD Panel 460 · 13 · Glass greenhouse"><br><sub>13 · Glass greenhouse</sub></td>
    <td width="50%"><img src="./assets/examples/sample-14.png" alt="XXD Panel 460 · 14 · Park bench"><br><sub>14 · Park bench</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-15.png" alt="XXD Panel 460 · 15 · Beach parasol"><br><sub>15 · Beach parasol</sub></td>
    <td width="50%"><img src="./assets/examples/sample-16.png" alt="XXD Panel 460 · 16 · Cliffside lighthouse"><br><sub>16 · Cliffside lighthouse</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-17.png" alt="XXD Panel 460 · 17 · Wildflower slope"><br><sub>17 · Wildflower slope</sub></td>
    <td width="50%"><img src="./assets/examples/sample-18.png" alt="XXD Panel 460 · 18 · Walk on the beach"><br><sub>18 · Walk on the beach</sub></td>
  </tr>
</table>

</details>

### Left–right: photo left, design right

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-19.png" alt="XXD Panel 460 · 19 · Sitting tabby"><br><sub>19 · Sitting tabby</sub></td>
    <td width="50%"><img src="./assets/examples/sample-20.png" alt="XXD Panel 460 · 20 · Perched sparrow"><br><sub>20 · Perched sparrow</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-21.png" alt="XXD Panel 460 · 21 · Masted sailboat"><br><sub>21 · Masted sailboat</sub></td>
    <td width="50%"><img src="./assets/examples/sample-22.png" alt="XXD Panel 460 · 22 · Iced lemon tea"><br><sub>22 · Iced lemon tea</sub></td>
  </tr>
</table>

<details>
<summary>Show 15 more</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-23.png" alt="XXD Panel 460 · 23 · White lily"><br><sub>23 · White lily</sub></td>
    <td width="50%"><img src="./assets/examples/sample-24.png" alt="XXD Panel 460 · 24 · Monstera leaf"><br><sub>24 · Monstera leaf</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-25.png" alt="XXD Panel 460 · 25 · Photo in hand"><br><sub>25 · Photo in hand</sub></td>
    <td width="50%"><img src="./assets/examples/sample-26.png" alt="XXD Panel 460 · 26 · Upright suitcase"><br><sub>26 · Upright suitcase</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-27.png" alt="XXD Panel 460 · 27 · Narrow arched alley"><br><sub>27 · Narrow arched alley</sub></td>
    <td width="50%"><img src="./assets/examples/sample-28.png" alt="XXD Panel 460 · 28 · Wooden spiral stair"><br><sub>28 · Wooden spiral stair</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-29.png" alt="XXD Panel 460 · 29 · Walker under a red umbrella"><br><sub>29 · Walker under a red umbrella</sub></td>
    <td width="50%"><img src="./assets/examples/sample-30.png" alt="XXD Panel 460 · 30 · White dress on grass"><br><sub>30 · White dress on grass</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-31.png" alt="XXD Panel 460 · 31 · Towering cumulus"><br><sub>31 · Towering cumulus</sub></td>
    <td width="50%"><img src="./assets/examples/sample-32.png" alt="XXD Panel 460 · 32 · Raindrops on glass"><br><sub>32 · Raindrops on glass</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-33.png" alt="XXD Panel 460 · 33 · Jam on toast"><br><sub>33 · Jam on toast</sub></td>
    <td width="50%"><img src="./assets/examples/sample-34.png" alt="XXD Panel 460 · 34 · Rising balloon"><br><sub>34 · Rising balloon</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-35.png" alt="XXD Panel 460 · 35 · Cherry blossom branch"><br><sub>35 · Cherry blossom branch</sub></td>
    <td width="50%"><img src="./assets/examples/sample-36.png" alt="XXD Panel 460 · 36 · Beach sandals"><br><sub>36 · Beach sandals</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-37.png" alt="XXD Panel 460 · 37 · Glass fish tank"><br><sub>37 · Glass fish tank</sub></td>
  </tr>
</table>

</details>

## Just say it

No parameters to memorise. Say what you want:

| You want | Say |
|---|---|
| Top–bottom comparison | Make a 3:4 top–bottom comparison |
| Left–right comparison | Make a 16:9 left–right comparison, photo on the left |
| Design only | Just the design, no photo, 9:16 portrait |
| A wallpaper set | Make matching wallpapers for phone, tablet, desktop and watch |
| Several ratios | Make this one at 1:1, 3:4 and 16:9 |
| Your own text | Use the title “Let the wind pass through” exactly as written |
| No text | No text at all |
| Text language | Write the text in Japanese |
| A whole folder | Turn every photo in this folder into a top–bottom comparison |
| Same as last time | Use my settings from last time |

Prefer the command line? The flags map one to one:

```text
/xxd-panel-460 photo.jpg --mode top-bottom --size 3:4 --text prompt --locale en-US
/xxd-panel-460 photo.jpg --mode design-only --size 9:16 --text none
/xxd-panel-460 ./photos --mode left-right --size 16:9 --text prompt --locale ja-JP
```

All flags are listed under [Parameters](#parameters).

## FAQ

**Does the original photo have to appear?** No. Ask for “design only” or a wallpaper set and the whole canvas is design.

**Who writes the text?** By default the image model writes it from your photo; you only choose the language. Give your own words and they are used exactly; or ask for no text. Anything that looks factual (places, dates, numbers) comes only from you or from what is visible in the photo, never invented.

**What if I don't like the result?** Say “one more”. It redraws from the original photo instead of editing the last result, so every attempt is different.

**Do photos in a batch mix together?** No. Each photo is generated on its own and never borrows another photo's colours, text or layout. Settings are asked once for the whole batch.

**Where do my photos go?** Only to the image model your agent uses. The Skill uploads nothing elsewhere and never prints endpoints or keys.

**How does this relate to other Panels?** XXD Panels are a family of styles, one per number, fully independent; install only the ones you like. To have AI recommend a style for a photo, or compare several at once, use the catalog [xxd-panel-all](https://github.com/nevertoday/xxd-panel-all).

## Original prompt

This style is defined entirely by Xiaoxiaodong's [original prompt](references/original-prompt/zh-CN.md) (in Chinese). The Skill only appends the layout, size and text settings you choose; it never summarises, translates or rewrites the prompt.

Reading translations (for reading only; never sent to the image model): [English](references/original-prompt/en.md) · [日本語](references/original-prompt/ja.md) · [한국어](references/original-prompt/ko.md) · [العربية](references/original-prompt/ar.md)

## Setting up image generation

You need an OpenAI-compatible API that serves `gpt-image-2` (or a compatible model) and its API key. This creates a separate config and leaves your Codex settings alone:

```bash
mkdir -p ~/.xxd-imagegen
cat > ~/.xxd-imagegen/config.toml <<'EOF'
model_provider = "image"

[model_providers.image]
base_url = "https://api.openai.com/v1"   # or your compatible endpoint
env_key = "XXD_IMAGE_API_KEY"
EOF

# add to ~/.zshrc or ~/.bashrc so your agent can read them
echo 'export XXD_IMAGEGEN_CODEX_DIR=~/.xxd-imagegen' >> ~/.zshrc
echo 'export XXD_IMAGE_API_KEY=your-key' >> ~/.zshrc
```

Reopen your terminal and agent, then check once from this Skill's folder:

```bash
python3 scripts/configured_imagegen.py probe
```

`"ok":true` means it works. The check only reports readiness; it never prints the endpoint or key. If your Codex already generates images through a compatible API, skip this step.

## Parameters

| Flag | Values |
|---|---|
| `--mode` | `top-bottom` · `left-right` · `design-only` · `wallpaper-pack` (phone, tablet, desktop, watch); combine freely |
| `--size` | `auto` recommended · `source` match the photo · `1:1` `3:4` `4:3` `4:5` `5:4` `2:3` `3:2` `9:16` `16:9` `21:9` `5:7` `7:5` · exact pixels such as `2160x3840`; combine freely |
| `--text` | `prompt` written from the photo · `exact` your words (with `--copy "…"`) · `none` no text |
| `--locale` | text language, e.g. `zh-CN` `en-US` `ja-JP` `ko-KR` `ar` |
| `--wallpaper` | `linked` a matching set · `independent` four separate designs |
| `--wallpaper-size` | device pixels, e.g. `phone=1440x3200,desktop=3840x2160` |
| `--out` | another output root (default `~/Desktop/xxd/xxd-panel-460/`) |
| `--prefs` | `last` reuse · `edit` start from last time · `new` choose again · `off` don't remember this time · `clear` forget |

- With every value given, nothing is asked; otherwise only the missing values are. Pass a folder instead of `photo.jpg` to batch.
- Combinations are generated one by one: 2 modes × 3 sizes = 6 images, each composed for its own canvas rather than cropped.
- Comparisons are exactly 50:50. Usually the model paints only the design half and a script places the untouched photo beside it, so the split is centred and the photo is unchanged.
- Files are named like `source-001-street-top-bottom-3x4-1152x1536.png`, all in one flat task folder.
- Only layout, size, text mode and language are remembered, never photos, copy or keys.

<!-- xxd-readme-ads:start -->
## About XXD

XXD is Xiaoxiaodong's abbreviated brand name. This project is created and maintained by [@xiaoxiaodong01](https://x.com/xiaoxiaodong01).

## Xiaoxiaodong multi-platform membership · CNY 699/year

> **Advertising disclosure:** The QR code, membership, and paid-service links below are XXD promotional information. Scanning or purchasing is entirely optional and does not affect access to this project.

One annual membership unlocks three benefits together: **Knowledge Planet + the XXD Member Prompt Library + membership for all General Skills**. They are included in one membership; no separate purchase is required.

<!-- xxd-panel-command-system:start -->

### How the Skills work together

| Level | Included | What it does |
|---|---|---|
| **General** | [`xxd-panel-all`](https://github.com/xiaoxiaodong-ai/xxd-panel-all) | Detects available numbered Skills, recommends them by image, theme, or use, and organizes multi-style and batch tasks. |
| **Soldier** | `xxd-panel-NNN` | Each numbered Skill follows its own original brief and aesthetic to complete the specific task assigned by the General. |

<!-- xxd-panel-command-system:end -->

### What you receive

1. **One-to-one WeChat AI learning and project support**
   Add Xiaoxiaodong on WeChat via the QR code below to discuss AI learning, tools, and real projects one to one, with practical guidance and answers. Representative questions may be organized into member resources.
2. **A growing member prompt library**
   The [XXD Member Prompt Library](https://vip.xiaoxiaodong.ai/) currently contains about 140,000 prompts and keeps growing.
3. **All General Skills and usage support**
   One membership covers every General Skill, with usage guidance and Q&A when you need help.
4. **Priority for high-need requests**
   Frequently requested, high-need prompts and Skills are reviewed and developed first where appropriate.

### How to join

- [Activate membership on the member website](https://vip.xiaoxiaodong.ai/).
- Or scan the QR code below to add Xiaoxiaodong on WeChat for one-to-one activation support.

<p align="center"><a href="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png"><img src="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png" alt="Contact Xiaoxiaodong" width="280"></a></p>
<!-- xxd-readme-ads:end -->

## License

**Free for noncommercial use; commercial use needs separate permission.** This project (Skill, original prompts, scripts and documentation) is licensed under [PolyForm Noncommercial 1.0.0](LICENSE). The source is public, but it is not open source as the OSI defines it.

- **Free:** personal study and hobby work; making images from your own photos to keep or share on your personal accounts (not ads, sponsored posts or product promotion); noncommercial changes and redistribution with the LICENSE included.
- **Commercial use by individuals needs permission:** paid client work, ads and product promotion, small-batch merchandise, paid courses or communities. Usually granted, as the author confirms in writing.
- **Organisations must sign an agreement:** any commercial use by a company, studio, MCN or brand, internal use included, and any integration into an app, website, SaaS or API.
- **Not licensed:** reselling, renaming or repackaging the Skills, prompts or samples.
- The Xiaoxiaodong membership does not include a commercial licence. The original photos in the samples belong to their photographers and are shown for demonstration only.

To apply, add Xiaoxiaodong on WeChat and write "commercial licence". Full terms and the QR code: [Commercial licensing](COMMERCIAL.md).
