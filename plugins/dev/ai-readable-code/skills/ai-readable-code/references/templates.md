# ひな形

ルートの `CLAUDE.md` のひな形は、このリポジトリの `templates/CLAUDE.md.template` を使う。ここには、それ以外のひな形を置く。

---

## 仕様書：`docs/specs/<機能名>.md`

1機能1ファイル。ファイル名は `src/features/<機能名>/` のディレクトリ名と一致させる。機能が大きくなったら `docs/specs/<機能名>/<サブ機能>.md` に分ける。

```markdown
---
id: contract
title: 契約確定
status: draft        # draft / agreed / implemented / deprecated
code:
  - src/features/contract/
sources:             # 議事録など、仕様の素材（外部ツールのURLでよい）
  - https://www.notion.so/...
updated: 2026-12-07
---

# 契約確定

## 目的

（なぜこの機能が必要か。1〜3行）

## 用語

ルートの CLAUDE.md の用語集にない用語だけ書く。追加した用語は用語集にも足す。

## 業務ルール

- CONTRACT-R1: 
- CONTRACT-R2: 

## 画面・API

## 受け入れ条件

- CONTRACT-AC1: 
- CONTRACT-AC2: 

## 決まっていないこと

- 

## 変更履歴

- 2026-12-07: 初版
```

- ルール・受け入れ条件の ID は `<機能名の大文字>-R<番号>` / `-AC<番号>` とし、一度振った番号は使い回さない（削除した番号は欠番のままにする）
- 実装したコードとテストのコメントに同じ ID を書く
- `決まっていないこと` が残っている箇所は実装しない。決めて仕様書を更新してから実装する

---

## ADR：`docs/adr/NNNN-<題名>.md`

番号は4桁の連番。一度書いた ADR は書き換えず、判断を変えるときは新しい ADR を書いて古いものの状態を `superseded` にする。

```markdown
---
status: accepted     # proposed / accepted / superseded
date: 2026-12-07
superseded_by:       # 置き換えられたら新しいADRのパス
---

# NNNN. <題名>

## 背景

## 決定

## 理由と、採らなかった案

## 影響
```

---

## 機能用 CLAUDE.md：`src/features/<機能名>/CLAUDE.md`

その機能を触るときの入口。短く保ち、仕様の中身は書かない（仕様書を参照する）。

```markdown
# <機能名>

- 概要：（1〜2行）
- 仕様：docs/specs/<機能名>.md
- 入口ファイル：
- 他の機能との依存：
- 注意点：
```
