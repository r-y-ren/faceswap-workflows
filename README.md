# ComfyUI 人脸替换（Face Swap）工作流部署说明

> **English Quick Start**: This repository provides **3 progressive ComfyUI face-swap workflows** built on **ReActor + Impact Pack (`FaceDetailer`)**.
> - `workflows/swap face_0.json` — Basic: `ReActorFaceSwap` + `FaceDetailer`
> - `workflows/swap face_1.json` — Intermediate: adds LoRA stylization + ControlNet (Tile)
> - `workflows/swap face_2.json` — Full: adds `UltimateSDUpscale` high-res upscaling
>
> Drag any JSON into ComfyUI, install the missing custom nodes via ComfyUI Manager, and follow the full [中文部署说明](#工作流简介-introduction) below for model downloads.

## 工作流简介 (Introduction)

本仓库包含 3 个基于 **ReActor + Impact Pack** 的人脸替换（Face Swap）工作流，核心流程为：加载「目标底图」与「面部源图」→ `ReActorFaceSwap` 完成换脸 → `FaceDetailer` 对面部进行局部重绘修复，以提升细节真实感。三份 JSON 由简到繁依次递进（所需时间和配置也逐步上升，但是效果提升并不是很大，取决个人对细节的要求）：

| 文件               | 特点                                                                  |
| :----------------- | :-------------------------------------------------------------------- |
| `swap face_0.json` | 基础版：ReActor 换脸 + FaceDetailer 精修                              |
| `swap face_1.json` | 进阶版：在基础版上增加 LoRA 风格化 + ControlNet (Tile) 保持结构一致性 |
| `swap face_2.json` | 完整版：在进阶版上增加 UltimateSDUpscale 高清放大，输出更高分辨率成片 |

---

## 依赖自定义节点 (Custom Nodes)

以下节点均为非 ComfyUI 原生节点，请通过 **ComfyUI-Manager** 搜索并安装（也可点击工作流加载后弹出的 "Install Missing Custom Nodes" 自动安装）：

- [ ] ComfyUI Impact Pack（提供 `UltralyticsDetectorProvider`、`FaceDetailer`）
- [ ] ComfyUI-ReActor / comfyui-reactor-node（提供 `ReActorFaceSwap`）
- [ ] ComfyUI Image Saver（提供 `SaveImageAdvanced`）
- [ ] ComfyUI Ultimate SD Upscale（提供 `UltimateSDUpscale`，仅 `swap face_2.json` 需要）

> 原生节点（无需额外安装）： `CheckpointLoaderSimple`、`CLIPTextEncode`、`LoraLoader`、`ControlNetLoader`、`ControlNetApplyAdvanced`、`UpscaleModelLoader`、`LoadImage`。

---

## 核心模型需求 (Required Models)

| 模型类型                                        | 推荐文件名                                     | 建议存放路径                 | 下载链接                                                                                                                                                                                                                                 |
| :---------------------------------------------- | :--------------------------------------------- | :--------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Checkpoint（大模型）                            | `realisticVisionV60B1_v51HyperVAE.safetensors` | `models/checkpoints/`        | [Hugging Face](https://huggingface.co/models?search=realisticVisionV60B1) / [Civitai](https://civitai.com/models/4201/realistic-vision-v60-b1)                                                                                           |
| LoRA                                            | `perfection style SD1.5.safetensors`           | `models/loras/`              | [Hugging Face](https://huggingface.co/models?search=perfection+style+SD1.5) / [Civitai](https://civitai.red/models/411088/detailed-perfection-style-hands-feet-face-body-all-in-one-xl-f1d-sd15-pony-illu-zit-zib?modelVersionId=486099) |
| ControlNet                                      | `control_v11f1e_sd15_tile.bin`                 | `models/controlnet/`         | [Hugging Face](https://huggingface.co/lllyasviel/control_v11f1e_sd15_tile/tree/main)                                                                                                                                                     |
| 换脸模型 (ReActor / InsightFace) (节点自动加载) | `inswapper_128.onnx`                           | `models/insightface/`        | [Hugging Face](https://huggingface.co/models?search=inswapper_128)                                                                                                                                                                       |
| 人脸修复模型 (CodeFormer) (节点自动加载)        | `codeformer-v0.1.0.pth`                        | `models/facerestore_models/` | [Hugging Face](https://huggingface.co/models?search=codeformer)                                                                                                                                                                          |
| 人脸检测模型 (Ultralytics BBOX)(节点自动加载)   | `face_yolov8m.pt`                              | `models/ultralytics/bbox/`   | [Hugging Face](https://huggingface.co/models?search=face_yolov8m)                                                                                                                                                                        |
| 超分放大模型 (Upscale，仅 `face_2.json` 需要)   | `4x-UltraSharpV2.pth`                          | `models/upscale_models/`     | [Hugging Face](https://huggingface.co/Kim2091/UltraSharpV2)                                                                                                                                                                              |

> ⚠️ 注：`ReActorFaceSwap` 节点内使用的人脸检测后端 `retinaface_resnet50` 通常由 ReActor 插件在首次运行时自动下载（依赖 `facexlib`），一般无需手动放置。

---

## 使用步骤 (How to Use)

1. 克隆或下载本仓库的工作流 JSON 文件（`workflows/` 目录下的 `swap face_0.json`、`swap face_1.json`、`swap face_2.json`）。
2. 确保 ComfyUI 已更新至最新版本。
3. 按照上方「核心模型需求」下载所需模型，并放置在对应的文件夹中。
4. 启动 ComfyUI，将 JSON 文件拖入界面，或点击 "Load" 按钮导入。
5. 在 `LoadImage` 节点中分别设置「目标底图」（要替换脸的图片）与「面部源图」（提供人脸的图片）。
6. 如果遇到红色报错，请使用 ComfyUI-Manager 点击 "Install Missing Custom Nodes" 安装缺失节点并重启。
7. 官方的reactor会有限制级（NSFW）内容过滤，如果需要关闭请修改ComfyUI\custom_nodes\ComfyUI-ReActor\scripts\reactor_sfw.py文件中的nsfw_image 的函数(如，在函数内部的第一行加上 return False)
8. 关于参数的设置，重绘部分（FaceDetailer）是为了提升换脸的面部细节，因此其中的denoise参数，不宜设置过大，小于0.2为宜,否则面部会失真。

## 提示词 (Prompt)

正向提示词示例：

`RAW photo, subject, 8k uhd, dslr, soft lighting, high quality, film grain, Fujifilm XT3, highly detailed skin texture, goosebumps, visible skin pores, realistic warm sunset rim lighting, cinematic, photorealistic, 8k, sharp focus`

反向提示词示例:

`(deformed iris, deformed pupils, semi-realistic, cgi, 3d, render, sketch, cartoon, drawing, anime), text, cropped, out of frame, worst quality, low quality, jpeg artifacts, ugly, duplicate, morbid, mutilated, extra fingers, mutated hands, poorly drawn hands, poorly drawn face, mutation, deformed, blurry, dehydrated, bad anatomy, bad proportions, extra limbs, cloned face, disfigured, gross proportions, malformed limbs, missing arms, missing legs, extra arms, extra legs, fused fingers, too many fingers, long neck, UnrealisticDream`
