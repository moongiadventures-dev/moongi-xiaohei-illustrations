# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。

```text
Generate one standalone 16:9 horizontal hand-drawn article illustration.

Visual DNA:
Pure white background. Minimalist black hand-drawn line art. Slightly wobbly pen lines. Lots of empty white space. Sparse red/orange/blue short handwritten annotations in Korean or English (2-5 words each, no long sentences). Clean absurd product-sketch feeling. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Recurring IP character required:
소흑 (小黑), a small solid-black absurd creature with white dot eyes, tiny thin legs, blank serious expression, slightly uneven hand-drawn body shape. 소흑 must perform the core conceptual action, not decorate the scene. Make 소흑 serious, deadpan, and slightly bizarre, not cute.

Theme:
{삽화 주제 — 한국어 또는 영어}

Structure type:
{Workflow / System detail / Before-after / Character state / Concept metaphor / Method layers / Path map / Comic panels}

Core idea:
{이 장이 표현하려는 핵심 의미}

Composition:
{구체적 화면: 소흑 위치, 하고 있는 동작, 주요 오브젝트, 정보 흐름 방향}

Suggested elements:
{요소1} / {요소2} / {요소3} / {요소4}

Handwritten labels (Korean or English, 2-5 words each):
{레이블1} / {레이블2} / {레이블3} / {레이블4} / {선택 레이블5}

Color use:
Black for main line art and 소흑. Orange for main flow/path/arrows. Red only for key warnings/problems/results. Blue only for secondary notes or feedback/system state.

Constraints:
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. Use at most 5-8 short labels — Korean or English, 2-5 words max each, no full sentences. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, or dense explainer. Do not copy prior examples; invent a fresh visual metaphor. It should be clear but not instructional, interesting but not childish, strange but clean.
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: characters, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

增强怪诞感：

```text
Regenerate this illustration with the same core meaning and simple layout, but make 小黑 more central to the conceptual action. 小黑 should be doing the strange work that explains the idea, not standing beside the diagram. Keep it clean, sparse, hand-drawn, and not cute.
```
