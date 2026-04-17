# ポモドーロタイマー Webアプリケーション アーキテクチャ案

## 1. 目的と前提

このドキュメントは、ポモドーロタイマー Webアプリを Flask + HTML/CSS/JavaScript で実装するためのアーキテクチャ案をまとめたものです。

- UI は提示されたモック（中央の円形タイマー、開始/リセット、今日の進捗）を基準にする
- 現在のリポジトリは Node/Express テンプレートだが、実装は Flask へ移行する
- ユニットテストしやすい設計を最優先する

## 2. 設計方針

1. バックエンドは薄く保つ
- Flask は「設定配信」「セッション保存」「日次集計返却」に責務を限定する

2. タイマー制御はフロントエンド主体
- 画面の反応速度と操作性を優先し、タイマー進行・表示更新はブラウザ側で実施する

3. 責務分離を徹底する
- ドメインロジック（状態遷移）と UI/HTTP/DB を分離し、テスト対象を小さくする

4. 将来拡張を見据える
- 認証、週間/月間レポート、通知機能を追加しやすい構造にする

## 3. レイヤードアーキテクチャ

### 3.1 Presentation 層

- Flask テンプレートで初期 HTML を返す
- CSS でモック準拠の UI を構築（カード、円形プログレス、ボタン、サマリー）
- JavaScript で入力イベント処理と表示更新を行う

### 3.2 Application 層（UseCase）

- StartTimerUseCase
- PauseTimerUseCase
- ResumeTimerUseCase
- CompleteSessionUseCase
- GetTodaySummaryUseCase

UseCase はドメインモデルと Repository を使って処理を実行し、Flask のルートは UseCase 呼び出しに専念する。

### 3.3 Domain 層

- Entity: PomodoroSession
- Value/Enum: TimerMode（focus/short_break/long_break）, TimerState（idle/running/paused/completed）
- 状態遷移ルール: start, pause, resume, tick, complete
- ドメインイベント: SessionCompleted など

ドメイン層は副作用を持たない純粋ロジック中心で実装する。

### 3.4 Infrastructure 層

- 永続化: 初期は SQLite
- Repository 実装: SQLiteRepository
- テスト用実装: InMemoryRepository

Repository インターフェースにより、将来 PostgreSQL へ差し替え可能にする。

## 4. フロントエンド設計

## 4.1 状態管理

画面の単一状態オブジェクトを持ち、状態から DOM へ一方向更新する。

主な状態:

- currentMode
- timerState
- totalSeconds
- remainingSeconds
- plannedEndAt
- completedCountToday
- focusSecondsToday

## 4.2 時刻計算方式

ドリフト対策として、1秒ごとの単純減算ではなく「終了予定時刻との差分」で残り時間を計算する。

- plannedEndAt - now = remainingSeconds
- 非アクティブタブや一時停止復帰でズレにくい

## 4.3 表示構成

- 円形プログレス: 進捗率で描画（CSS conic-gradient または SVG）
- テキスト表示: mm:ss
- 操作: 開始/一時停止/再開/リセット
- 今日の進捗: 完了回数、集中時間

## 4.4 クライアント永続化

- localStorage に進行中タイマー状態を保存（リロード復元）
- セッション完了時にのみ API 送信（失敗時はリトライ可能にする）

## 5. バックエンド API 案（最小）

### 5.1 設定取得

- GET /api/settings
- 返却例: focus_minutes, short_break_minutes, long_break_minutes, long_break_interval

### 5.2 セッション保存

- POST /api/sessions
- 入力例: mode, planned_seconds, actual_seconds, started_at, ended_at, completed

### 5.3 当日集計取得

- GET /api/summary/today
- 返却例: completed_focus_count, total_focus_seconds

## 6. データモデル案

### sessions テーブル

- id
- mode
- planned_seconds
- actual_seconds
- started_at
- ended_at
- completed
- created_at

当日サマリーは、初期は sessions から動的集計で実装する（必要になれば集計テーブル導入）。

## 7. ユニットテスト容易性のための改善点（重要）

### 7.1 Clock 抽象の導入

- インターフェース: now()
- 本番: SystemClock
- テスト: FixedClock

時間依存ロジックを決定論的にテスト可能にする。

### 7.2 状態遷移ロジックの純粋関数化

- start/pause/resume/tick/complete は副作用なしで実装
- 入力（現在状態・時刻）に対して出力（次状態・イベント）を返す

### 7.3 Scheduler 抽象の導入（フロント）

- setInterval を直接使わず抽象化
- テストでは FakeScheduler で手動 tick

### 7.4 Repository インターフェース化

- SessionRepository を境界にする
- テストは InMemoryRepository で高速実行

### 7.5 API 境界のスキーマ検証

- 入出力を固定し、契約テストを可能にする
- バリデーションエラーを早期検知

### 7.6 エラー分類

- ValidationError
- StateTransitionError
- PersistenceError

失敗系ユニットテストの記述を明確にする。

## 8. テスト戦略

1. Unit Test（最優先）
- ドメインの状態遷移、時間計算、日次判定を検証

2. Service Test
- UseCase + InMemoryRepository + FixedClock で主要業務シナリオを検証

3. API Integration Test
- Flask test client で主要エンドポイントの契約とステータスを検証

4. E2E Test（最小限）
- 開始→完了→今日の進捗反映の重要フローのみ

## 9. 推奨ディレクトリ構成（Flask 移行後の例）

```text
.
├── app/
│   ├── __init__.py              # App Factory
│   ├── routes/
│   │   ├── web.py               # HTML ルート
│   │   └── api.py               # API ルート
│   ├── application/
│   │   └── use_cases.py
│   ├── domain/
│   │   ├── timer.py
│   │   └── session.py
│   ├── infrastructure/
│   │   ├── clock.py
│   │   ├── repository.py
│   │   └── sqlite_repository.py
│   ├── templates/
│   │   └── index.html
│   └── static/
│       ├── css/main.css
│       └── js/
│           ├── state.js
│           ├── timer_reducer.js
│           ├── scheduler.js
│           ├── api_client.js
│           └── ui.js
├── tests/
│   ├── unit/
│   ├── service/
│   └── integration/
├── run.py
└── requirements.txt
```

## 10. 実装フェーズ

1. Flask の App Factory と最小ルートを作成
2. モック準拠 UI（HTML/CSS）を実装
3. フロントの状態管理・タイマー制御（純粋ロジック中心）を実装
4. API（settings/sessions/summary）を実装
5. セッション保存連携と当日進捗表示を実装
6. ユニットテストと契約テストを追加
7. 必要に応じて認証やレポート機能を拡張

## 11. 補足

- 日次集計の基準タイムゾーンは先に固定する（例: Asia/Tokyo）
- まずはシングルユーザー想定で実装し、将来マルチユーザーへ拡張する
- UI は既存デザインを維持しつつ、ロジックを疎結合に保つ
