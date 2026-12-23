---
id: blanqr-app
kind: artifact
artifact: feature
title: Blanqr(画面を 1 色で塗りつぶすアプリ)
activity: implementation
status: active
date: 2025-12-22
catalog: app
does: キーを押すだけで画面の全体を黒などの 1 色で塗りつぶし、もう一度押すと元に戻せる
use: Rust を入れた Windows のパソコンで、このリポジトリを clone し、`cargo build --release` でビルドする。`target\release\blanqr.exe` を実行する。`Ctrl+Shift+B` で塗りつぶしを切り替える。色は、タスクトレイのアイコンを右クリックして選ぶ
sample: https://github.com/tapoh22334/branqr#readme
checked: 2026-12-23
note: 配布用のファイルはない。実行するたびに、Windows の起動と同時に始まる設定が登録される
sources: [README.md, src/main.rs, src/startup.rs]
---

リポジトリの名前は branqr、アプリの名前は Blanqr である。画面の表示の確認や、画面を暗くするために使える。

2026-12-23 に、main のソースを Windows Server 2025 でビルドし、起動した。`Ctrl+Shift+B` を入力すると画面の全体が黒になり、もう一度入力すると元に戻った。色を選ぶダイアログで色を変えると、次の塗りつぶしがその色になった。画面が 1 枚の環境で確かめたため、複数の画面での動作は確かめていない。
