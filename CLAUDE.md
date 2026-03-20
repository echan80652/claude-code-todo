# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

ビルド不要。ブラウザで直接開くか、Live Server などのローカルサーバーで起動する。

## Architecture

`todo/index.html` — HTML / CSS / JavaScript をすべて含む単一ファイルのTODOアプリ。

- データは `localStorage` に永続化（バックエンド・サーバー不要）
- 機能: タスクの追加・完了・削除、全件完了切替、フィルター（すべて/未完了/完了済）、完了まとめて削除
