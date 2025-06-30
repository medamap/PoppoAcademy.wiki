# Issue処理要件

## 概要

GitHub Issueの監視と処理に関する要件を定義します。この機能は主にぽっぽちゃんが担当します。

## 機能要件

### 1. Issue監視機能

#### 1.1 定期監視
- **監視間隔**: 30秒ごと（設定可能）
- **監視対象**: 指定されたGitHubリポジトリ
- **監視内容**:
  - 新規Issue
  - 既存Issueへの新規コメント
  - ラベルの変更

#### 1.2 フィルタリング
- **処理対象ラベル**:
  - `ai-task`: AI処理が必要なタスク
  - `ready`: 処理可能な状態
- **除外条件**:
  - `processing`: 処理中
  - `completed`: 完了済み
  - `on-hold`: 保留中

### 2. Issue解析機能

#### 2.1 内容解析
- Issueタイトルの解析
- Issue本文の解析
- 添付ファイルの確認
- 関連Issueの特定

#### 2.2 優先度判定
- **高優先度**:
  - `urgent`ラベル付き
  - バグ修正
  - セキュリティ関連
- **通常優先度**:
  - 機能追加
  - ドキュメント更新
- **低優先度**:
  - リファクタリング
  - コード整理

### 3. タスク振り分け機能

#### 3.1 担当者決定
- Issue内容に基づく自動振り分け
- 明示的な担当指定の優先

#### 3.2 パイちゃんへの依頼
- 依頼内容の整形
- コンテキスト情報の付与
- 期待される成果物の明確化

## 非機能要件

### 1. パフォーマンス
- Issue取得: 5秒以内
- 解析処理: 1Issue あたり 2秒以内
- メモリ使用量: 100MB以下

### 2. 信頼性
- API制限への対処
- ネットワークエラーのリトライ
- 処理状態の永続化

### 3. 拡張性
- 新しいラベルへの対応
- カスタムフィルタの追加
- Webhook対応への移行パス

## インターフェース仕様

### 入力
```typescript
interface IssueWatchConfig {
  repository: string;      // "owner/repo"形式
  interval: number;        // ミリ秒単位
  labels: string[];        // 監視対象ラベル
  excludeLabels: string[]; // 除外ラベル
}
```

### 出力
```typescript
interface ProcessableIssue {
  number: number;
  title: string;
  body: string;
  labels: string[];
  priority: 'high' | 'normal' | 'low';
  assignee?: string;
  context: {
    relatedIssues: number[];
    attachments: string[];
  };
}
```

## 実装上の注意点

1. **GitHub API制限**
   - Rate Limitの監視
   - 適切な間隔での実行
   - キャッシュの活用

2. **重複処理の防止**
   - 処理中フラグの管理
   - トランザクション的な更新

3. **エラーハンドリング**
   - 部分的な失敗の許容
   - ログの適切な記録
   - あいり先生への通知

## テストシナリオ

1. **正常系**
   - 新規Issue検出
   - コメント追加検出
   - 正常な振り分け

2. **異常系**
   - API制限到達
   - ネットワーク断
   - 不正なIssue形式

3. **境界値**
   - 大量Issue同時作成
   - 長大なIssue本文
   - 多数のラベル