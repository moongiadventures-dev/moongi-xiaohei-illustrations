---
name: ian-xiaohei-illustrations
description: Generate Ian-style hand-drawn article illustrations. Use when the user wants to create concept graphics, carousel visuals, blog illustrations, workflow diagrams, or metaphor sketches in Korean or English — using the 소흑(小黑) IP, pure white background, minimal hand-drawn line art, sparse red/orange/blue annotations, and a clean absurd product-sketch aesthetic.
---

# Ian 소흑 Hand-Drawn Illustrations

## 스킬 시작 방법

**Claude Code / Codex / Claude 채팅 모두 동일하게 작동함.**

### 기본 시작

슬래시 커맨드로 켜기:
```
/ian-xiaohei-illustrations
```
켜지지 않으면 직접 파일 읽기로 실행:
```
C:\Users\Christine\.claude\skills\ian-xiaohei-illustrations\SKILL.md 읽고 실행해줘
```
그 다음 분석할 글, 링크, Notion 페이지, 주제 등을 붙여넣기하면 됨.

### 내 캐릭터로 교체해서 시작 (권장)
프롬프트만으로는 커스텀 캐릭터가 정확히 나오지 않는다.
**캐릭터 이미지를 직접 첨부**하면 그 이미지를 reference로 사용해서 생성한다.

```
/ian-xiaohei-illustrations
[캐릭터 이미지 첨부]
이 캐릭터를 소흑 대신 써줘. [분석할 글 또는 주제]
```

캐릭터 이미지가 있으면:
- 소흑(小黑) 대신 첨부된 캐릭터를 핵심 동작 주체로 사용
- 스타일(선화 굵기, 표정, 체형)을 최대한 유지
- 이미지 생성 시 캐릭터 이미지를 image reference로 함께 전달
- 매 장마다 동일 캐릭터가 일관되게 등장하도록 같은 reference 재사용

캐릭터 이미지가 없으면 기본 소흑(小黑)으로 진행.

---

## 핵심 포지션

글이나 콘텐츠의 핵심 판단, 흐름, 구조, 상태, 은유를 16:9 가로형 손그림 삽화로 변환한다. 상업 일러스트, PPT 인포그래픽, 귀여운 캐릭터 포스터가 아니라 — 깔끔하고 기묘하고 창의적인 손그림 설명도.

**기본 언어: 한국어 또는 영어.** 사용자가 한국어로 작업하면 한국어 주석, 영어로 작업하면 영어 주석. 텍스트는 짧게 — 이미지 생성 AI가 한국어/영어 짧은 레이블은 잘 렌더링함. 긴 문장은 피할 것.

기본 비주얼 IP는 “소흑(小黑)”: 검정 실루엣, 흰 점 눈, 가는 다리, 무표정. 핵심 동작의 주체여야 하고, 장식으로만 서 있으면 안 됨.
**캐릭터 이미지가 첨부된 경우 소흑 대신 해당 캐릭터를 사용.**

## 先读这些参考

按任务需要读取，不要一次塞满上下文：

- `references/style-dna.md`：风格 DNA、颜色、文字、禁忌。
- `references/xiaohei-ip.md`：小黑 IP 的形象、性格、动作库和禁忌。
- `references/composition-patterns.md`：结构类型、原创隐喻方法和反复刻规则。
- `references/prompt-template.md`：单张生图提示词模板。
- `references/qa-checklist.md`：生成后检查和迭代规则。
- `assets/examples/`：只作低频视觉校准，不进入默认生成路径。不要照抄这些案例的构图、物件或标注。

## 工作流

### 1. 消化正文

先读用户给的正文、链接、Notion 页面、Markdown 文件或截图内容。提炼：

- 核心观点是什么
- 哪些段落承担认知转折
- 哪些内容适合用图解释
- 哪些地方只适合文字，不需要图

不要平均配图。优先选择“认知锚点”，例如：核心判断、两个断点、输入输出闭环、分流、前后对比、一鱼多吃、承接路径、常见坑、角色状态变化。

### 2. 先出配图策略

如果用户只是说”분석해줘 / shot list 짜줘 / 어디에 그림 넣을지 봐줘”，先给 shot list。每张图写清楚：

- 어느 단락 뒤에 배치할지
- 图的주제
- 핵심 의미
- 구도 타입
- 소흑이 그림 안에서 하는 동작
- 추천 요소
- 추천 레이블 (한국어 또는 영어, 2-5단어)

默认 4-8 张。文章很短时 1-3 张；长文也不要轻易超过 9 张。够用就好，避免把正文做成画册。

### 3. 单张生成

如果用户明确要求“生成 / 输出 / 做图 / 帮我生成”，不要停下来等确认；用内置 `image_gen` 每张单独生成。不要把多张图拼在一张里。

每张图只讲一个核心结构。提示词必须包含：

- 16:9 가로형 삽화
- 순백 배경
- 검정 손그림 선화
- 소량의 빨강/주황/파랑 손글씨 레이블 (한국어 또는 영어, 2-5단어씩)
- 여백 충분히
- 소흑(또는 첨부된 캐릭터)이 핵심 동작 주체
- PPT, 상업 일러스트, 귀여운 캐릭터, 복잡한 구조도, 좌상단 타입 제목 금지

**캐릭터 이미지가 첨부된 경우 생성 방법:**
- Higgsfield 등 image-to-image / reference image 기능이 있는 툴 사용
- 캐릭터 이미지를 reference로 설정하고 프롬프트에 아래 문구 추가:
  ```
  Use the character from the reference image instead of 소흑.
  Keep the same hand-drawn line art style, character proportions, facial expression,
  and overall aesthetic from the reference. The character performs the core action.
  Maintain the exact character design from the reference image.
  ```
- 매 장마다 동일한 reference 이미지를 재사용 → 캐릭터 일관성 유지
- Claude Code / Codex / Claude 채팅 모두 동일: 이미지 첨부 후 위 프롬프트 사용

**한국어/영어 레이블 팁:** 레이블은 반드시 2-5단어 이내로 짧게. 긴 문장은 이미지 안에서 깨짐. "시스템 과부하" "input → output" "막힌 구간" 같은 짧은 표현이 잘 렌더링됨.

不要复刻过往案例。案例只提供风格密度和小黑参与方式，不能直接复用“传送带断点 / 小黑拉线 / 素材鱼 / 盖章工具箱 / 常见坑路径”等已有构图，除非用户明确要求复刻某张图。每次都要从当前文章重新发明一个奇怪但成立的隐喻。

### 4. 检查与迭代

生成后检查 `references/qa-checklist.md`。如果出现以下问题，优先重生成或局部编辑：

- 小黑只是装饰
- 画面太满
- 太像流程图/PPT
- 中文太多或错字严重
- 左上角出现“常见坑/流程图/系统架构图”等标题
- 画风太可爱、幼稚、死板
- 背景不是干净白底

### 5. 保存交付

如果用户在 workspace 内工作，把最终图复制到：

```text
assets/<article-slug>-illustrations/
```

按顺序命名：

```text
01-topic-name.png
02-topic-name.png
```

保留原始生成文件，不要覆盖已有资产，除非用户明确要求替换。

## 输出口径

生成前的策略输出要短而准。生成后的交付要包含：

- 生成了几张
- 每张图的用途
- 保存路径
- 哪些图最稳，哪些图是可选

不要长篇解释风格理论；让图自己说话。
