# Wiki MCP サーバー設計

## 概要
Wikiの内容を意味的に解析し、構造化データベースに格納。MCPサーバーとして動作し、Claude Codeから効率的に情報を抽出できるシステム。

## アーキテクチャ

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Wiki Files    │────▶│  Wiki Analyzer  │────▶│  Local DB       │
│   (Markdown)    │     │  (意味解析)      │     │  (Redis/SQLite) │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                         ▲
                                                         │
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Claude Code    │────▶│   MCP Server    │────▶│ Semantic Search │
│  (Client)       │◀────│   (API提供)      │◀────│ (意味検索)       │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## データ構造

### 意味ツリーJSON
```json
{
  "nodes": {
    "poppo-domain": {
      "id": "poppo-domain",
      "type": "domain",
      "title": "ぽっぽドメイン",
      "summary": "Issue監視とメッセージ振り分けを担当",
      "children": ["poppo-service", "issue-polling", "message-routing"],
      "metadata": {
        "file": "部員-ぽっぽ.md",
        "section": "技術仕様",
        "keywords": ["Issue", "GitHub", "polling", "@task"],
        "dependencies": ["github-api", "club-message"]
      }
    },
    "issue-polling": {
      "id": "issue-polling",
      "type": "feature",
      "title": "Issue監視機能",
      "summary": "定期的にGitHub Issueを取得し更新を検出",
      "parent": "poppo-domain",
      "implementation": {
        "language": "typescript",
        "code": "async poll() { ... }",
        "interfaces": ["GitHubClient", "MessagePublisher"]
      }
    }
  },
  "edges": [
    {
      "from": "poppo-domain",
      "to": "github-api",
      "type": "depends_on"
    },
    {
      "from": "poppo-service",
      "to": "riko-service",
      "type": "sends_message"
    }
  ]
}
```

## MCP サーバー実装

### サーバー定義
```typescript
// wiki-mcp-server.ts
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { WikiKnowledgeBase } from './wiki-knowledge-base';

const server = new Server({
  name: 'wiki-knowledge',
  version: '1.0.0',
  description: 'ぽっぽ学園Wikiの意味検索サーバー'
});

// ツール定義
server.setRequestHandler('tools/list', async () => ({
  tools: [
    {
      name: 'search_wiki_context',
      description: 'タスク概要から必要なWiki情報を抽出',
      inputSchema: {
        type: 'object',
        properties: {
          taskDescription: { type: 'string' },
          targetMember: { type: 'string', optional: true },
          depth: { type: 'number', default: 2 }
        }
      }
    },
    {
      name: 'generate_issue_template',
      description: 'Wiki情報を基にIssueテンプレートを生成',
      inputSchema: {
        type: 'object',
        properties: {
          taskDescription: { type: 'string' },
          includeLevel: { 
            type: 'string',
            enum: ['essential', 'contextual', 'full']
          }
        }
      }
    }
  ]
}));

// ツール実行
server.setRequestHandler('tools/call', async (request) => {
  const { name, arguments: args } = request.params;
  
  switch (name) {
    case 'search_wiki_context':
      return await searchWikiContext(args);
    case 'generate_issue_template':
      return await generateIssueTemplate(args);
  }
});
```

### Wiki解析エンジン
```typescript
class WikiAnalyzer {
  async analyzeWikiFiles(wikiDir: string) {
    const files = await glob('**/*.md', { cwd: wikiDir });
    
    for (const file of files) {
      const content = await fs.readFile(path.join(wikiDir, file), 'utf-8');
      const ast = remark.parse(content);
      
      // 意味解析
      const semanticTree = await this.buildSemanticTree(ast, file);
      
      // データベースに保存
      await this.saveToDatabase(semanticTree);
    }
  }
  
  private async buildSemanticTree(ast: Node, file: string) {
    // セクション解析
    const sections = this.extractSections(ast);
    
    // コードブロック解析
    const codeBlocks = this.extractCodeBlocks(ast);
    
    // 依存関係抽出
    const dependencies = this.extractDependencies(sections, codeBlocks);
    
    // キーワード抽出（TF-IDF使用）
    const keywords = await this.extractKeywords(sections);
    
    return {
      file,
      sections,
      codeBlocks,
      dependencies,
      keywords,
      semanticEmbedding: await this.generateEmbedding(sections)
    };
  }
}
```

### 意味検索エンジン
```typescript
class SemanticSearchEngine {
  constructor(private db: Database) {}
  
  async searchByTask(taskDescription: string, depth: number = 2) {
    // タスク説明から意図を解析
    const intent = await this.analyzeIntent(taskDescription);
    
    // 関連ノードを検索
    const primaryNodes = await this.findPrimaryNodes(intent);
    
    // 芋づる式に関連情報を取得
    const relatedNodes = await this.expandRelatedNodes(primaryNodes, depth);
    
    // 優先度でソート
    return this.prioritizeNodes(relatedNodes, intent);
  }
  
  private async expandRelatedNodes(nodes: Node[], depth: number) {
    const expanded = new Set(nodes);
    let currentDepth = 0;
    
    while (currentDepth < depth) {
      const newNodes = [];
      
      for (const node of expanded) {
        // 依存関係を辿る
        const deps = await this.db.getEdges(node.id, 'depends_on');
        
        // 親子関係を辿る
        const children = await this.db.getChildren(node.id);
        
        // メッセージ関係を辿る
        const messages = await this.db.getEdges(node.id, 'sends_message');
        
        newNodes.push(...deps, ...children, ...messages);
      }
      
      newNodes.forEach(n => expanded.add(n));
      currentDepth++;
    }
    
    return Array.from(expanded);
  }
}
```

### Issue生成
```typescript
async function generateIssueTemplate(args: any) {
  const { taskDescription, includeLevel } = args;
  
  // 意味検索
  const context = await searchEngine.searchByTask(taskDescription);
  
  // LLMで要約・再構築
  const template = await llm.generate({
    prompt: `
      以下のコンテキストを基に、実装Issueを作成してください。
      
      タスク: ${taskDescription}
      
      抽出されたコンテキスト:
      ${JSON.stringify(context, null, 2)}
      
      含めるべき情報レベル: ${includeLevel}
    `,
    system: `
      あなたは開発タスクのIssue作成を支援するアシスタントです。
      Wikiから抽出された情報を整理し、実装に必要な情報を
      適切にまとめてください。
    `
  });
  
  return {
    content: [
      {
        type: 'text',
        text: template
      }
    ]
  };
}
```

## 使用例

### Claude Codeから使用
```bash
# MCPサーバー起動
npm run wiki-mcp-server

# Claude Codeの設定に追加
{
  "mcpServers": {
    "wiki-knowledge": {
      "command": "node",
      "args": ["./wiki-mcp-server.js"]
    }
  }
}
```

### 実際の使用
```
User: ぽっぽちゃんがIssueをフェッチする処理を実装して

Claude: Wiki検索中... [search_wiki_context]
関連情報を抽出しました。Issue作成中... [generate_issue_template]

## 実装タスク：ぽっぽちゃんのIssue監視機能

### 概要
GitHub APIを使用してIssueを定期的に監視し、更新があった場合に
適切な部員へメッセージを振り分ける機能を実装します。

### 技術要件
- GitHub API v4 (GraphQL) を使用
- ポーリング間隔: 5分（設定可能）
- ClubMessageフォーマットでメッセージ送信

### 実装詳細
[Wikiから抽出された具体的な仕様...]
```

## 理論的背景

### 学術研究との関連
1. **Information Extraction Pipelines** (Springer, 2022)
   - 40の再利用可能コンポーネントによるKG構築
   - 本システムでも同様のパイプライン構造を採用

2. **Knowledge Graph Construction Survey** (MDPI, 2024)
   - Extraction → Learning → Evaluation の3段階アプローチ
   - 我々も Wiki解析 → 意味学習 → 検索評価 で実装

3. **Named Entity Recognition (NER)**
   - 部員名、技術用語、プロセスタグの自動認識
   - BERT系モデルによる文脈理解

### 実装で参考にする手法
- **トリプルストア構造**: (Subject, Predicate, Object)
  - 例：(ぽっぽ, depends_on, GitHub API)
- **知識グラフ埋め込み**: 意味的類似性の計算
- **グラフ畳み込みネットワーク**: 関係性の学習

## 期待効果

1. **開発効率の劇的向上**
   - Issue作成時間を90%削減
   - 必要な情報の抜け漏れ防止

2. **コンテキストの最適化**
   - 必要な情報のみを抽出
   - LLMのトークン消費を最小化

3. **知識の構造化**
   - Wikiが自動的に知識グラフ化
   - 依存関係の可視化

## 実証的アプローチ

### Phase 1: プロトタイプ
- シンプルなキーワードマッチング
- 手動でのメタデータ付与
- 効果測定と改善点の洗い出し

### Phase 2: 機械学習導入
- NERによるエンティティ抽出
- TF-IDFによる重要度計算
- 簡易的な意味埋め込み

### Phase 3: 本格的な知識グラフ
- BERTベースの意味理解
- グラフデータベース導入
- 推論機能の実装