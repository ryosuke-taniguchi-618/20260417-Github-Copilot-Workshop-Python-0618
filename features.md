# ポモドーロタイマー Webアプリケーション 実装機能一覧

このドキュメントは、ポモドーロタイマーアプリケーションの実装に必要なすべての機能をまとめたチェックリストです。

---

## A. フロントエンド機能

### A1. UI 表示・レイアウト
- [ ] HTML 骨組み（タイマーカード、ボタン、サマリーセクション）
- [ ] 円形プログレス表示（CSS conic-gradient または SVG）
- [ ] タイマー表示（mm:ss フォーマット）
- [ ] 開始/リセット/一時停止ボタンの UI
- [ ] 今日の進捗（完了回数、集中時間）の表示
- [ ] モード表示（作業中/休憩中など）
- [ ] レスポンシブデザイン（モバイル対応）

### A2. 状態管理
- [ ] アプリケーション状態オブジェクトの定義
- [ ] 状態初期化ロジック
- [ ] ローカルストレージへの状態保存
- [ ] ローカルストレージからの状態復元
- [ ] 状態更新ハンドラ

### A3. タイマー制御
- [ ] 開始ボタン押下時の処理
- [ ] 一時停止ボタン押下時の処理
- [ ] リセットボタン押下時の処理
- [ ] 再開ボタン押下時の処理
- [ ] タイマー 1 秒ごとの更新ロジック（Scheduler 抽象）
- [ ] タイマー終了時の自動切り替え（focus→short_break など）
- [ ] 完了フラグの管理

### A4. 時刻・計算ロジック
- [ ] 終了予定時刻の計算
- [ ] 現時刻との差分で残り時間を算出する関数（ドリフト対策）
- [ ] 進捗率計算（表示用）
- [ ] タイムゾーン対応

### A5. API 通信
- [ ] 設定取得（GET /api/settings）
- [ ] セッション保存（POST /api/sessions）
- [ ] 当日集計取得（GET /api/summary/today）
- [ ] エラーハンドリング（通信失敗時の再試行）
- [ ] ローディング状態の管理

### A6. イベントハンドリング
- [ ] ボタンクリックイベント
- [ ] タイマー完了イベント
- [ ] 非アクティブタブからの復帰検知
- [ ] ページリロード時の状態復元

---

## B. バックエンド機能（Flask）

### B1. アプリケーション初期化
- [ ] App Factory パターンの実装
- [ ] 設定管理（Debug/本番）
- [ ] ログ設定

### B2. ルート（Web）
- [ ] GET / → HTML テンプレートを返す

### B3. API ルート・エンドポイント

#### B3.1 設定取得
- [ ] GET /api/settings
- [ ] 返却: focus_minutes, short_break_minutes, long_break_minutes, long_break_interval

#### B3.2 セッション保存
- [ ] POST /api/sessions
- [ ] 入力バリデーション
- [ ] セッション保存処理
- [ ] 返却: 保存結果、ID

#### B3.3 当日集計取得
- [ ] GET /api/summary/today
- [ ] 当日セッション集計
- [ ] 返却: completed_focus_count, total_focus_seconds

### B4. Use Case 層
- [ ] StartTimerUseCase
- [ ] PauseTimerUseCase
- [ ] ResumeTimerUseCase
- [ ] CompleteSessionUseCase
- [ ] GetTodaySummaryUseCase

---

## C. ドメイン層機能

### C1. エンティティ・モデル
- [ ] PomodoroSession クラス
- [ ] TimerMode enum（focus/short_break/long_break）
- [ ] TimerState enum（idle/running/paused/completed）

### C2. 状態遷移・ロジック（純粋関数）
- [ ] start() → idle → running
- [ ] pause() → running → paused
- [ ] resume() → paused → running
- [ ] tick() → 残り時間を減らす
- [ ] complete() → running/paused → completed
- [ ] reset() → 任意 → idle
- [ ] 遷移ルールの検証（不正な遷移を reject）

### C3. ドメインイベント
- [ ] SessionCompleted イベントの定義
- [ ] イベント発火・処理

### C4. 時刻・計算（ドメインロジック）
- [ ] 経過時間の計算
- [ ] 当日の定義（タイムゾーン対応）
- [ ] 当日セッション集計

---

## D. インフラストラクチャ層

### D1. Clock 抽象
- [ ] Clock インターフェース
- [ ] SystemClock 実装（本番）
- [ ] FixedClock 実装（テスト用）

### D2. Scheduler 抽象（JavaScript）
- [ ] Scheduler インターフェース
- [ ] SystemScheduler 実装
- [ ] FakeScheduler 実装（テスト用）

### D3. Repository パターン
- [ ] SessionRepository インターフェース
- [ ] SQLiteRepository 実装
- [ ] InMemoryRepository 実装（テスト用）

### D4. データベース
- [ ] SQLite セットアップ
- [ ] sessions テーブル定義
- [ ] マイグレーションスクリプト

---

## E. テスト機能

### E1. ユニットテスト
- [ ] 状態遷移のテスト（start, pause, resume, complete）
- [ ] 時刻計算のテスト
- [ ] 進捗率計算のテスト
- [ ] 当日判定のテスト
- [ ] エラーケースのテスト

### E2. サービステスト
- [ ] UseCase の統合テスト
- [ ] InMemoryRepository + FixedClock での動作確認

### E3. API 統合テスト
- [ ] /api/settings の動作確認
- [ ] /api/sessions のバリデーション確認
- [ ] /api/summary/today の集計確認

### E4. フロント JavaScript テスト
- [ ] 状態遷移ロジックのテスト
- [ ] タイマー計算のテスト（FakeScheduler 使用）
- [ ] DOM 更新のテスト

### E5. E2E テスト（最小限）
- [ ] タイマー開始→完了→サマリー更新のシナリオ

---

## F. 非機能要件・その他

### F1. エラー処理
- [ ] API 通信失敗時の再試行機構
- [ ] 不正な操作（例: 実行中に再開）のエラー返却
- [ ] タイムアウト処理
- [ ] ユーザーへのエラー通知（UI メッセージ）

### F2. パフォーマンス
- [ ] jQuery 不使用（Vanilla JavaScript）
- [ ] DOM 更新の最小化
- [ ] Asset の圧縮・キャッシング

### F3. セキュリティ
- [ ] CSRF 対策（Flask form token など）
- [ ] SQL インジェクション対策（ORM または パラメータ化クエリ）
- [ ] XSS 対策（テンプレートエスケープ）

### F4. 設定・デプロイ
- [ ] requirements.txt（Python 依存）
- [ ] .env ファイル管理
- [ ] Docker 対応（オプション）
- [ ] CI/CD 設定（GitHub Actions など）

### F5. ドキュメント
- [ ] API 仕様書
- [ ] セットアップガイド
- [ ] テスト実行ガイド

---

## 実装フェーズ別マイルストーン

### Phase 1: コア基盤 （優先度: 最高）
**目標:** Flask アプリと基本 HTML の構築

実装対象:
- A1 (HTML 骨組み、基本 CSS)
- B1, B2 (Flask App Factory、Web ルート)
- C1 (データモデル定義)
- D4 (DB セットアップ)

期待成果: モックに準拠した静的ページが表示される

### Phase 2: タイマー機能（優先度: 高）
**目標:** クライアント側のタイマー動作

実装対象:
- A2, A3, A4 (状態管理、タイマー制御、時刻計算)
- C2 (状態遷移ロジック)
- D1, D2 (Clock/Scheduler 抽象)
- E1, E4 (ユニット/フロントテスト)

期待成果: 開始/一時停止/再開/リセットが動作する

### Phase 3: 永続化・API（優先度: 高）
**目標:** バックエンド API と DB への保存

実装対象:
- B3, B4 (API エンドポイント、UseCase)
- C3, C4 (ドメインイベント、集計ロジック)
- D3 (Repository 実装)
- E2, E3 (サービス/API テスト)

期待成果: セッション完了時に DB へ保存され、当日実績が取得できる

### Phase 4: 連携・UI 完成（優先度: 高）
**目標:** フロント・バック統合

実装対象:
- A5, A6 (API 通信、イベントハンドリング)
- A1 (当日サマリー表示の完成)
- E5 (E2E テスト)

期待成果: タイマー完了時に実績が画面に反映される

### Phase 5: テスト完成（優先度: 中）
**目標:** テストカバレッジ向上

実装対象:
- E1~E5 全体の充実
- エッジケースのテスト

期待成果: テストカバレッジ 80% 以上

### Phase 6: 本番対応（優先度: 中）
**目標:** セキュリティ、パフォーマンス、デプロイの最適化

実装対象:
- F1, F2, F3, F4, F5

期待成果: 本番環境へのデプロイ可能

---

## 参考

- 詳細な設計方針は [architecture.md](architecture.md) を参照
- 優先度は Phase 順に従うことを推奨（Phase 1→2→3→4 で動くアプリが完成）
