# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Tomadaは学習用のシンプルなNode.jsプロジェクトです。基本的なコンソール出力機能のみを持つミニマルな構成になっています。

## Running the Application

```bash
node main.js
```

Expected output:
```
Hello
Hello, World!
```

## Project Structure

- `main.js`: アプリケーションのエントリーポイント。コンソール出力と`helloWorld()`関数を含む単一ファイル構成

## Environment Requirements

- Node.js v14以上

## Git Workflow

このリポジトリでは以下のGit運用を行っています：

- **リモートリポジトリ**: `git@github-aq:DaigoKobayashi-AQ/claude-practice-tomada.git`
- SSH接続には`github-aq`ホストを使用（`~/.ssh/config`で`DaigoKobayashi-AQ`アカウント用に設定済み）
- コミットメッセージは日本語で記述
- ブランチ運用: feature/XXXブランチを作成してPRを経由してマージ
