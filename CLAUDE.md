# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Java実験用サンドボックス。mise + Gradle (Kotlin DSL) でJava 21環境を管理。

## Commands

- `mise run run <ClassName>` — 指定クラスのmainメソッドを実行（Gradle経由）
- `mise run exec <ClassName>` — java直接実行（Gradle不要、高速）
- `mise run live <ClassName>` — ファイル保存で自動再実行（REPL風）
- `mise run repl` — JShell起動
- `mise run test` — JUnit 5テスト全実行
- `mise run watch` — ファイル変更を監視して自動テスト再実行

## Code Style

- **パッケージ宣言なし** — src/main/java/ と src/test/java/ 直下にクラスを置く。パッケージは使わない
- **シンプルさ最優先** — 複雑な設計やアブストラクション不要。最小限のコードで動くものを書く
- **テストは SandboxTest.java に追記** — テーマごとにファイルを分けず、1ファイルにメソッドを追加していく

## Architecture

- `build.gradle.kts` の `application.mainClass` は `-PmainClass=Foo` で動的に指定可能（デフォルト: Main）
- Gradle Wrapperなし — Gradleはmiseで管理
