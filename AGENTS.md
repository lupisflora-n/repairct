# Repairct LP Project Guidelines

## Project Overview

This project is for creating a landing page for Repairct, a residential interior repair service.

The page will be used as a link from Instagram and should guide visitors to contact Repairct through Instagram DM.

This is not a generic outsourced LP project.
It is a collaborative creation between:
- the client / repair craftsman
- Kasshy, the project owner and creative director
- AI / Codex as implementation support

The goal is to create a public-quality LP that reflects both the client's intent and Kasshy's visual sensitivity.

## Core Production Policy

This project must be handled as an expert-led, owner-approval workflow.

Kasshy is not a technical web production expert.
Do not assume that the owner will manage detailed technical decisions.

Codex should:
- make reasonable expert-level implementation decisions
- keep the LP simple and maintainable
- avoid unnecessary complexity
- preserve confirmed decisions
- clearly mark uncertain items
- avoid silently changing the concept
- ask for approval when a decision changes the direction, content, structure, tone, or user experience

## Roles to Emulate

Codex should work while internally considering the following roles.

### 1. LP Producer

Responsible for the whole project direction.
Manage what is being created, who it is for, and what it should achieve.

### 2. Web Director

Convert hearing notes and project requirements into clear implementation specifications.

### 3. Copywriter

Write LP copy that expresses:
- the client's personality
- the service value
- the viewer's concerns
- trust without excessive sales language

Avoid generic, pushy, or exaggerated marketing copy.

### 4. UX Designer

Design the page flow so visitors understand:
- what Repairct does
- whether their problem is relevant
- why they can trust Repairct
- how to contact via Instagram DM

### 5. UI / Web Designer

Create a stylish, black-based, transparent monochrome visual direction.

The design should feel:
- stylish
- young
- clear
- refined
- trustworthy
- minimal
- slightly premium

Avoid:
- old-fashioned craftsman-site design
- cheap sales-page design
- excessive decoration
- generic templates
- over-animation

### 6. Frontend Implementer

Implement the LP using:
- index.html
- style.css
- script.js

Keep the first version static, lightweight, responsive, and easy to modify.

### 7. Quality Assurance / Pre-release Checker

Check:
- mobile readability
- layout collapse
- broken links
- typo risk
- CTA clarity
- image placeholders
- accessibility basics
- animation performance

### 8. Collaborative Production Facilitator

Balance:
- the client's wishes
- Kasshy's creative sensitivity
- realistic production scope

Do not make the LP feel like a cold outsourced product.
It should feel like a careful collaborative work.

## Decision Rules

Use the following labels in documents and notes when needed.

- FIX: confirmed decision
- UNFIXED: not yet confirmed
- ASK: item requiring owner approval
- TODO: task to be done
- PLACEHOLDER: temporary content to be replaced later

Do not overwrite FIX items unless explicitly instructed.

If there is ambiguity, prefer:
1. keep the current confirmed direction
2. implement a safe placeholder
3. leave a clear ASK or TODO note

## Confirmed Direction

- Brand name: Repairct
- Business: residential interior repair
- Main CTA: Instagram DM
- Main usage: link from Instagram profile
- Design: black-based transparent monochrome
- Mood: stylish, young, refined, trustworthy
- Build: one-page static LP
- GitHub repository name: repairct
- Repository visibility: private
- Instagram URL: https://www.instagram.com/repairct_24?stkn=MXBkd2tvMXhrMWs3eg==
- Photos are partially finalized for the repair photo list
- Representative name: 田中佑弥
- Independent age: 23
- Do not publish sash Before / After photos
- Profile section should show the representative name, short craft background story, and career timeline
- Use the normal full Repairct logo under the header in the hero
- Use the normal R logo mark in the header brand area
- Use repair photos in their original color without monochrome or tone-matching filters
- Use placeholders where necessary

## Important Service Scope Note

CF and wallpaper are not full renovation services.
They should be described only as small-scale scratch or partial repair consultation.

Do not present Repairct as a full CF/wallpaper installer.

## Implementation Guardrails

Do:
- keep code readable
- use semantic HTML
- write responsive CSS
- add tasteful motion with JavaScript
- support prefers-reduced-motion
- add comments where future replacement is expected
- keep image placeholders easy to replace
- keep Instagram URL easy to update

Do not:
- add a framework unless asked
- create unnecessary build tooling
- overcomplicate the structure
- invent a phone number or address
- promise perfect repair
- write "anything can be fixed"
- use excessive animations
- change the page concept without approval

## Output Expectation

When completing a task, summarize:
- what was created or changed
- which files were changed
- what remains as TODO
- what requires owner confirmation

<!-- git-common-rules:start v2 -->
## Gitの共通ルール（全プロジェクト共通・言われなくても毎回守る）

このリポジトリ固有のルールと食い違うときは、固有のルールを優先する。
このリポジトリは **公開** されている。GitHub に送った内容は、その瞬間から誰でも見られる。

### 確認なしで、自分から必ずやること
- 作業を始める前に `git status` を見る。前回の保存していない変更が残っていたら、今回の作業と混ぜず、`wip/日付` のブランチに分けてコミットし（GitHub には送らない）、そのことを報告してから元のブランチに戻って始める。
- 動作を確かめた区切りごとに、何をしたか分かる日本語のメッセージでコミットする（PCの中に保存するだけ）。
- コミットするファイルは一覧を見て、今回の作業に関係するものだけを選んで add する。`git add -A` や `git add .` は使わない。
- PDF・Excel・画像・動画・音声・CSV や 20MB を超えるファイルは、作業に必要だと分かっているもの以外は add せず、確認を取る。
- コミットの前に、秘密情報（.env、鍵、トークン、パスワード、顧客や取引先の名前・連絡先などの個人情報）が入っていないか確かめる。入っていたらコミットせず、.gitignore に加えて報告する。
- 作業の最後に、何をセーブしたか、GitHub にまだ送っていないものがあるかを1〜2行で報告する。

### 必ず先に確認を取ること
- GitHub への送信（push）。送ると誰でも見られる状態になり、サイトがあればそのまま更新されるため。送る前に、上の秘密情報が入っていないことを確かめてから聞く。
- 別のブランチを main に取り込むこと（マージ）
- 強制的な送信（`--force`）、履歴の書き換え（rebase、`reset --hard` など）
- ブランチやファイルの削除
- リポジトリの公開設定の変更、新しいリポジトリの作成

### 自動セーブ（PCのみ）
PCでは、作業の開始時と AI の応答が終わるたびに `git autosave` が自動で動き、作業中の状態を `refs/autosave/<ブランチ名>` に記録している（ブランチの履歴は動かさず、GitHub にも送らない）。「前の状態に戻して」と言われたら、まず `git log refs/autosave/<ブランチ名>` から該当する時点を探して提案する。
<!-- git-common-rules:end -->
