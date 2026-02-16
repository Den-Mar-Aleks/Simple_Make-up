---
license: other
tags:
  - lora
  - makeup
  - beauty
  - stylized
  - zit-compatible
  - flux-compatible
pipeline_tag: text-to-image
---

# 🔴 Simple_Make-up — Artistic Makeup Enhancement LoRA  
**ZIT & FLUX compatible · Clean · Stylized cosmetic effect**

---

## ⚡ Quick Links

<table>
<tr>

<td width="50%" valign="top">

### ZIT  
[Download Weights](https://huggingface.co/dmsnoa/Simple_Make-up/resolve/main/ZIT/Simple_make-up.safetensors)

<br>

<img src="https://huggingface.co/dmsnoa/Simple_Make-up/resolve/main/ZIT/2026-01-03.png" width="220"><br>
<img src="https://huggingface.co/dmsnoa/Simple_Make-up/resolve/main/ZIT/2026-01-04.png" width="220">

</td>

<td width="50%" valign="top">

### FLUX  
[Download Weights](https://huggingface.co/dmsnoa/Simple_Make-up/resolve/main/FLUX/Simple_Make-up_FLUX.safetensors)

<br>

<img src="https://huggingface.co/dmsnoa/Simple_Make-up/resolve/main/FLUX/2026-01-19-2.png" width="220"><br>
<img src="https://huggingface.co/dmsnoa/Simple_Make-up/resolve/main/FLUX/2026-01-19.png" width="220">

</td>

</tr>
</table>


## 🔍 Overview
**Simple_Make-up** is a makeup-focused stylization LoRA that adds **soft, artistic cosmetic enhancement** without altering:

- identity  
- face structure  
- ethnicity  
- age  
- personality  

All transformations remain within **safe, stylized, non-realistic cosmetic effects**.

---

## 💄 What the Slider Does

| Multiplier | Effect |
|-----------:|--------|
| `-2 → -0.7` | reduced makeup intensity · softer/no-makeup look |
| `-0.6 → -0.2` | very natural minimal makeup |
| `0` | neutral (no influence) |
| `+0.2 → +0.7` | beauty enhancement · clean fashion makeup |
| `+0.8 → +2` | strong glossy / editorial stylized makeup |

The LoRA modifies **only cosmetic effects**.

---

## 🧩 Example Usage (ComfyUI / AITS Toolkit)

```yaml
lora:
  name: "dmsnoa/jix/Simple_MUP"
  multiplier: 0.6
```

### Recommended Base Prompt
```
woman, portrait, clean face, soft light,
realistic skin texture, neutral expression,
high-resolution, photorealistic
```

---

## 🔐 Safety Notice
- Artistic makeup stylization only  
- Does NOT alter identity or facial bone structure  
- Not intended for biometric or medical usage  
- Produces stylized, non-identifiable cosmetic effects  
- Commercial + non-commercial use allowed  

---


## 🧾 License
**CreativeML OpenRAIL-M**

---

## ✏️ Author  
Created by **dmsnoa / jix**

⭐ If this model helped you — consider starring the repository!
