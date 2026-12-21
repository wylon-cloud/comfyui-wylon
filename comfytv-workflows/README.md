<div align="center">

<h1>Wylon ComfyTV Workflows</h1>
<p><strong>Ready-to-import Wylon image and video workflows for ComfyTV.</strong></p>

[![Version](https://img.shields.io/badge/version-0.3.3-blue)](manifest.json)
[![MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![ComfyTV](https://img.shields.io/badge/ComfyTV-1.13.1-222222)](https://github.com/jtydhr88/ComfyTV/tree/v1.13.1)

**English** · [简体中文](README.zh-CN.md)

</div>

Generate images with Qwen-Image-2.1 or MiniMax H3-Image-Biren and videos with MiniMax H3 or Ref2VA in ComfyTV. The pack includes **five ComfyUI graphs and five matching ComfyTV presets**. Each preset reads the stage prompt and returns the saved image or video to ComfyTV.

## 🧩 What to install

| Component | Role | Installation |
| --- | --- | --- |
| [**ComfyUI-Wylon**](https://github.com/wylon-cloud/comfyui-wylon#-install) | Python generation/result-retrieval nodes, API key setup and task panel | Install the plugin in `ComfyUI/custom_nodes/ComfyUI-Wylon/` |
| **This workflow pack** | ComfyTV graphs and their `_preset.json` bindings | Copy the paired JSON files into ComfyTV's user workflow folders |

**ComfyTV and ComfyUI-Wylon must run on the same ComfyUI server.** This pack reuses that server's nodes and credentials. It needs no additional node copies, npm installation or local model weights.

Host versions: **ComfyUI v0.44.0 + ComfyTV v1.13.1 + ComfyUI-Wylon v0.3.3**. The [manifest](manifest.json) records the file pairs, node IDs and compatibility details.

| Platform | ComfyUI installation method |
| --- | --- |
| Windows 10/11 x64 | Manual/venv or official Windows portable |
| macOS | ComfyUI source installation |

The Windows copy instructions below use File Explorer or PowerShell and require no Bash/GCC.

Use the same server and workflow paths for either Windows layout. For portable, `<ComfyUI>` means its **inner `ComfyUI` folder**, not the outer distribution root.

## 📦 Install from source or ZIP

1. Install [ComfyUI-Wylon](https://github.com/wylon-cloud/comfyui-wylon#-install) and [ComfyTV](https://github.com/jtydhr88/ComfyTV/tree/v1.13.1) on the same server, following their own instructions.
2. Get this directory from the [repository source](https://github.com/wylon-cloud/comfyui-wylon/tree/main/comfytv-workflows), or download and extract the [repository source ZIP](https://github.com/wylon-cloud/comfyui-wylon/archive/refs/heads/main.zip). In a source checkout/extraction, the pack is under `comfytv-workflows/`.
3. Back up any same-named destination files. Copy the **contents** of these two source folders, creating destination folders if needed:

   | Pack source | Destination on the ComfyUI server |
   | --- | --- |
   | `workflows/image/` | `<ComfyUI>/user/comfytv/workflows/image/` |
   | `workflows/video/` | `<ComfyUI>/user/comfytv/workflows/video/` |

4. Keep each graph `.json` beside its matching `_preset.json`. Restart ComfyUI or rescan workflows in ComfyTV.

On Windows you can use File Explorer: open the pack's `workflows` folder and copy the JSON files into the matching destination folders above. Or run this in PowerShell from the **pack root** (`comfytv-workflows` in source, or the extracted standalone pack):

```powershell
$ComfyUIRoot = 'C:\AI\ComfyUI'
New-Item -ItemType Directory -Force -Path "$ComfyUIRoot\user\comfytv\workflows\image", "$ComfyUIRoot\user\comfytv\workflows\video" | Out-Null
Copy-Item .\workflows\image\*.json "$ComfyUIRoot\user\comfytv\workflows\image\"
Copy-Item .\workflows\video\*.json "$ComfyUIRoot\user\comfytv\workflows\video\"
```

Replace `$ComfyUIRoot` with the real host path; for example `C:\AI\ComfyUI_windows_portable\ComfyUI` for portable.

For a local build, run `npm run package` from the **repository root** using the developer toolchain (Node.js 22.23.x + npm and Python), or invoke `python scripts/package.py` with your selected Python. It produces the separate `Wylon-ComfyTV-Workflows-0.3.3.zip`; after extraction, the pack root is `Wylon-ComfyTV-Workflows`. Apply the same folder-copy steps above. Build details are in [CONTRIBUTING](https://github.com/wylon-cloud/comfyui-wylon/blob/main/CONTRIBUTING.md).

The workflow pack belongs in ComfyTV's user workflow folders. Only the ComfyUI-Wylon plugin belongs in `custom_nodes`.

## 🔑 Configure and generate

1. In ComfyUI, open **Wylon → Wylon tasks** and apply your Wylon API key. Alternatively set `WYLON_API_KEY` in the ComfyUI server's environment and restart it. This uses a Wylon API key; no Comfy account login is required.
2. In ComfyTV, select a Wylon workflow in an **Image** or **Video** stage.
3. Enter the stage prompt and supply the required media before queueing. For a first run with just a prompt, choose either image workflow or H3 text-to-video.
4. Open the saved result in ComfyTV. Image graphs end at native `SaveImage`; video graphs end at native `SaveVideo` and retain returned soundtracks. Presets read the save node's `ui_save_url`.

Keys are configured by the ComfyUI-Wylon plugin and shared by that server process. Optional local persistence stores plaintext in the ComfyUI user directory; this pack contains no credentials. See [key setup and removal](https://github.com/wylon-cloud/comfyui-wylon/blob/main/docs/USAGE.md#credentials-and-host-access).

## 🗂️ Included workflows

Copy **both files** in each row. Example media is not bundled.

| Workflow | Graph | ComfyTV preset | Required input |
| --- | --- | --- | --- |
| 🖼️ Qwen-Image-2.1 | [JSON](workflows/image/wylon-qwen-2-1.json) | [Preset](workflows/image/wylon-qwen-2-1_preset.json) | Prompt |
| 🖼️ MiniMax H3-Image-Biren | [JSON](workflows/image/wylon-h3-image-biren.json) | [Preset](workflows/image/wylon-h3-image-biren_preset.json) | Prompt |
| 🎬 H3 text-to-video | [JSON](workflows/video/wylon-h3-text.json) | [Preset](workflows/video/wylon-h3-text_preset.json) | Prompt |
| 🎞️ H3 first/last frames | [JSON](workflows/video/wylon-h3-first-last.json) | [Preset](workflows/video/wylon-h3-first-last_preset.json) | Prompt and first image; second image is optional last frame |
| 🎧 H3 Ref2VA | [JSON](workflows/video/wylon-ref2va.json) | [Preset](workflows/video/wylon-ref2va_preset.json) | Prompt and at least one image or public video URL; audio is optional |

The first/last-frame preset removes the last-frame branch when the second image is absent. Ref2VA removes unused image/audio branches before submission. When opening a graph directly in ComfyUI, disconnect unused `LoadImage`/`LoadAudio` branches or select real files for every connected loader.

## ⚙️ Options and media limits

| Setting | Behavior |
| --- | --- |
| Images | Both workflows use synchronous `images/generations` and return an image without a task ID. |
| Qwen-Image-2.1 | Choose one of seven sizes in the graph or keep `server_default`. The stage seed overrides the graph seed when set. Use `0`–`4294967295` for an explicit seed or `-1` (the graph default) to omit it. |
| MiniMax H3-Image-Biren | Sends only `MiniMaxAI/MiniMax-H3-Image-Biren` and the stage prompt. Keep `size` at `server_default` and `seed` at `-1`; the preset does not bind the stage seed. |
| Video seed | Stage seed → `seed`; when unset, ComfyTV picks a random 31-bit integer. |
| Video duration | Stage `duration_s` → **5–15 whole seconds** |
| Video ratio | Stage `aspect_ratio`; default `16:9`; also supports `21:9`, `4:3`, `1:1`, `3:4`, `9:16` |
| Video resolution | Fixed at **768p**, independently of ComfyTV's display resolution selector |
| Video negative prompt | Edit `negative_prompt` in the workflow/sidebar |

- **H3** (`MiniMaxAI/MiniMax-H3`) supports text and dedicated first/last-frame roles. **Ref2VA** (`MiniMaxAI/MiniMax-H3-Ref2VA`) supports reference images, video and audio. Each node is fixed to its corresponding model and has no model selector.
- Ref2VA accepts **12 references total**: up to 9 images, 3 video URLs and 3 audio clips. Each image in a batch counts separately. Include at least one image or video. Use H3 for dedicated first/last frames.
- **Reference videos use public HTTPS URLs reachable by Wylon.** Edit `urls` on **Wylon Reference Video URL** in the ComfyTV sidebar as a literal, one URL per line (up to three); the supplied binding starts as empty `literal:`. The preset binds this source node, whose dedicated output connects to Ref2VA’s `reference_videos` port. A custom stage option may use `option:<your_key>`. Local `/view` links, ComfyTV video wires, uploaded filenames, Base64 and filesystem paths cannot supply a reference video. No automatic upload is provided.
- An empty URL source produces an empty reference bundle, allowing image-only references; Ref2VA still requires an image or video. This source only validates URLs: it reads no credentials, downloads/uploads/generates nothing and incurs no generation charge. Native generated `VIDEO` cannot replace the dedicated `WYLON_REFERENCE_VIDEO` connection. Ref2VA has no URL text control.
- Reference naming in prompts follows the Wylon API. The pack does not translate ComfyTV `@image_N`, `@video_N` or `@audio_N` markers into model tags. Use Wylon reference ordering rules for mixed audio/video inputs.

See the plugin's [media limits and model guide](https://github.com/wylon-cloud/comfyui-wylon/blob/main/docs/USAGE.md#models-and-media) for reference durations, file sizes and supported parameters.

Video generation uses the asynchronous API and waits for finished media. Nonnegative video seeds within the supported API range are forwarded; `-1` omits seed and the model determines its effect. `control_after_generate` is only the local next-run video-seed policy, never an API parameter.

## 🔄 Recovery, updates and troubleshooting

Generation POSTs are never retried automatically. For video or a historical asynchronous image task, preserve an accepted task ID from **Wylon tasks** or the error, then run **Wylon Get Image Task Result** or **Wylon Get Video Task Result** in ComfyUI to retrieve that same task. Retrieval uses GET and does not create, restart or cancel cloud tasks. A failed Generate node cannot pass its task ID downstream: copy the panel/error ID manually. The ordinary retrieval examples belong to the plugin, outside this five-pair pack. Requeueing a Generate node sends another generation request and may incur another charge. Stopping local waiting does not cancel cloud work. If creation times out without an ID, check Wylon history and usage before resubmitting.

| Problem | Check |
| --- | --- |
| Workflow not listed | Same-server setup, correct image/video folders and both paired files; rescan workflows |
| Loader fails before generation | Required first frame supplied; unused loaders disconnected when running directly in ComfyUI |
| Ref2VA validation fails | At least one image/video, correct model/roles, reference counts and public HTTPS URLs |
| Video size differs from stage selector | Service output is fixed at 768p |

**Update:** Back up your graphs, presets, custom bindings and generated media. Keep signed reference URLs out of shared workflows and presets.

**Switch an existing H3 image stage to Biren**

1. Copy `wylon-h3-image-biren.json` and `wylon-h3-image-biren_preset.json` into `workflows/image/` alongside the old pair. Keep the new filenames and rescan. ComfyTV identifies workflows by file path.
2. In each affected stage, select **MiniMaxAI/MiniMax-H3-Image-Biren · Wylon** and save the canvas. In **Workflow Config**, use **Regenerate API** to refresh the cached inputs. If you supplied a matching `wylon-h3-image-biren.api.json`, back it up and move it out of the folder first: ComfyTV uses it instead of converting the graph.
3. After switching all affected canvases, move `wylon-h3-image.json`, `wylon-h3-image_preset.json` and any `wylon-h3-image.api.json` out of the ComfyTV image folder and rescan.

When opening an older H3 image graph directly in ComfyUI, select `MiniMaxAI/MiniMax-H3-Image-Biren` on the image node before running.

**Update Qwen workflows**

- **Qwen-Image-2.1:** Use **Workflow Config → Export preset.json** to save your custom bindings. Copy the updated pair and rescan. Choose **Reset to shipped preset** to load the new seed binding; this replaces custom bindings and metadata. Back up and move any matching `.api.json` out of the folder, then click **Regenerate API**.
- **Qwen-Image-2512** is retired. Choose either current image workflow without copying old size or negative prompt fields. Move `wylon-qwen-2512.json` and `wylon-qwen-2512_preset.json` out of the image folder and rescan.

**Uninstall:** remove those ten JSON files from the ComfyTV user workflow folders and rescan. ComfyUI-Wylon, ComfyTV, server credentials and existing results are managed separately. Removing workflows does not cancel remote tasks.

## 🤝 Support and contribution

Report bugs in [ComfyUI-Wylon Issues](https://github.com/wylon-cloud/comfyui-wylon/issues) with the pack/plugin/host versions, workflow name, reproducible steps and redacted errors. For sensitive reports, follow [SECURITY.md](https://github.com/wylon-cloud/comfyui-wylon/blob/main/SECURITY.md).

Development guidance: [CONTRIBUTING](https://github.com/wylon-cloud/comfyui-wylon/blob/main/CONTRIBUTING.md) · [Contributor checks](https://github.com/wylon-cloud/comfyui-wylon/blob/main/docs/VERIFICATION.md).

Upstream: [ComfyTV v1.13.1 custom workflows](https://github.com/jtydhr88/ComfyTV/blob/v1.13.1/docs/custom-workflows.md).

## 📄 License

[MIT](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)
