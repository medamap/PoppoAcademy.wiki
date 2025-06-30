# Wiki要約システム

## 概要
Wikiの内容が増大するにつれ、Issue作成時に必要な情報を抽出することが困難になる問題を解決するためのシステム。

## 問題点

### コンテキストの希釈化
- Wikiに詳細な設計・仕様が蓄積される
- 「詳細はWiki参照」では範囲が広すぎる
- AIのコンテキストウィンドウを圧迫
- 重要な情報が埋もれる

## 解決案

### 1. インデックスファイルの作成
```yaml
# wiki-index.yaml
categories:
  architecture:
    - file: DDD-アーキテクチャ.md
      summary: "オニオンアーキテクチャの原則"
      keywords: ["レイヤー", "依存関係", "ドメイン"]
      priority: high
      
  members:
    - file: 部員-ぽっぽ.md
      summary: "Issue監視とメッセージ振り分け"
      keywords: ["Issue", "ポーリング", "@task"]
      priority: high
```

### 2. コンテキストビルダー
```typescript
class ContextBuilder {
  // Issue内容から必要なWiki情報を自動抽出
  async buildContext(issue: Issue): Promise<string> {
    const keywords = this.extractKeywords(issue);
    const relevantDocs = await this.findRelevantDocs(keywords);
    
    return this.summarize(relevantDocs, {
      maxTokens: 2000,
      focusOn: keywords
    });
  }
}
```

### 3. 実装指示テンプレート
```markdown
# 実装コンテキスト

## 実装対象
{{タスクの簡潔な説明}}

## 必要な背景知識
{{関連するWikiからの抽出}}

## アーキテクチャ制約
{{DDDやメッセージングに関する必須情報}}

## 実装時の注意点
{{課題.mdから該当部分を抽出}}

## 関連部員の仕様
{{影響を受ける部員の仕様を抽出}}
```

### 4. 段階的な要約レベル

#### レベル1: エッセンシャル（必須）
- 全てのIssueに含めるべき最小限の情報
- アーキテクチャの基本原則
- ユビキタス言語の定義

#### レベル2: コンテキスト（文脈依存）
- Issueの内容に応じて抽出
- 関連する部員の仕様
- 該当する開発プロセス

#### レベル3: リファレンス（参照）
- 詳細が必要な場合のみ
- 完全なWikiへのリンク

## 実装アプローチ

### Phase 1: 手動要約
1. 各Wikiページに`## 要約`セクションを追加
2. 重要度とキーワードをメタデータとして記載
3. Issue作成時に手動でコピペ

### Phase 2: 半自動化
1. スクリプトで要約セクションを抽出
2. キーワードマッチングで関連情報を提案
3. 人間が最終調整

### Phase 3: AI支援
1. Issue内容をAIが分析
2. 必要なWiki情報を自動抽出・要約
3. コンテキストサイズ内に収まるよう調整

## 運用ルール

### Wiki更新時
- 要約セクションも必ず更新
- キーワードを適切に管理
- 依存関係を明記

### Issue作成時
1. タスクの種類を特定
2. 必要なコンテキストレベルを決定
3. ContextBuilderで情報を生成
4. 人間がレビュー・調整

## 期待効果
- コンテキストの適切なサイズ維持
- 実装に必要な情報の確実な伝達
- Wikiの成長に伴う複雑性の管理