# Wiki MCP サーバー Phase 1 実装計画

## 挑戦宣言
技術者として、この挑戦を受けて立ちます！Phase 1プロトタイプを実装し、Wikiからの情報抽出を現実のものにします！

## 実装スケジュール（1週間チャレンジ）

### Day 1-2: 基礎構築
- [ ] MCPサーバーのスケルトン作成
- [ ] Wikiパーサーの実装（Markdown → JSON）
- [ ] 基本的なデータ構造の定義

### Day 3-4: コア機能
- [ ] キーワード抽出エンジン
- [ ] 依存関係グラフの構築
- [ ] SQLiteデータベースの実装

### Day 5-6: 検索と生成
- [ ] 意味検索機能（キーワードベース）
- [ ] テンプレートベースの要約生成
- [ ] MCPツールの実装

### Day 7: 統合とテスト
- [ ] Claude Codeとの統合テスト
- [ ] パフォーマンス調整
- [ ] ドキュメント作成

## 技術スタック

```json
{
  "runtime": "Node.js 20+",
  "database": "SQLite3 (better-sqlite3)",
  "parser": "remark + gray-matter",
  "mcp": "@modelcontextprotocol/sdk",
  "search": "fuse.js (fuzzy search)",
  "graph": "graphlib"
}
```

## コア実装

### 1. Wikiパーサー
```typescript
// wiki-parser.ts
import { remark } from 'remark';
import matter from 'gray-matter';
import { visit } from 'unist-util-visit';

export class WikiParser {
  async parseFile(filePath: string): Promise<WikiDocument> {
    const content = await fs.readFile(filePath, 'utf-8');
    const { data: frontmatter, content: markdown } = matter(content);
    
    const ast = remark().parse(markdown);
    const document: WikiDocument = {
      path: filePath,
      frontmatter,
      sections: [],
      codeBlocks: [],
      links: [],
      keywords: []
    };
    
    // セクション抽出
    visit(ast, 'heading', (node) => {
      document.sections.push({
        level: node.depth,
        title: this.extractText(node),
        content: this.extractSectionContent(ast, node)
      });
    });
    
    // コードブロック抽出
    visit(ast, 'code', (node) => {
      document.codeBlocks.push({
        lang: node.lang,
        code: node.value,
        context: this.findContext(ast, node)
      });
    });
    
    // キーワード抽出（TF-IDF簡易版）
    document.keywords = this.extractKeywords(markdown);
    
    return document;
  }
}
```

### 2. 知識グラフ構築
```typescript
// knowledge-graph.ts
import { Graph } from 'graphlib';

export class KnowledgeGraph {
  private graph = new Graph({ directed: true });
  
  addDocument(doc: WikiDocument) {
    const nodeId = this.generateNodeId(doc.path);
    
    // ノード追加
    this.graph.setNode(nodeId, {
      type: 'document',
      title: doc.frontmatter.title || doc.path,
      summary: doc.frontmatter.summary,
      keywords: doc.keywords,
      content: doc
    });
    
    // 依存関係の解析と追加
    this.extractDependencies(doc).forEach(dep => {
      this.graph.setEdge(nodeId, dep.target, {
        type: dep.type,
        weight: dep.weight
      });
    });
  }
  
  // 芋づる式検索
  searchRelated(startNode: string, depth: number = 2): Set<string> {
    const visited = new Set<string>();
    const queue = [{ node: startNode, depth: 0 }];
    
    while (queue.length > 0) {
      const { node, depth: currentDepth } = queue.shift()!;
      
      if (currentDepth > depth) continue;
      if (visited.has(node)) continue;
      
      visited.add(node);
      
      // 出力エッジ（依存先）
      this.graph.outEdges(node)?.forEach(edge => {
        queue.push({ node: edge.w, depth: currentDepth + 1 });
      });
      
      // 入力エッジ（依存元）も含める
      this.graph.inEdges(node)?.forEach(edge => {
        queue.push({ node: edge.v, depth: currentDepth + 1 });
      });
    }
    
    return visited;
  }
}
```

### 3. MCPサーバー実装
```typescript
// wiki-mcp-server.ts
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { WikiSearchEngine } from './wiki-search-engine';

const searchEngine = new WikiSearchEngine();

const server = new Server({
  name: 'poppo-wiki',
  version: '1.0.0'
});

// ツール定義
server.setRequestHandler('tools/list', async () => ({
  tools: [
    {
      name: 'search_wiki',
      description: 'Wikiから関連情報を検索',
      inputSchema: {
        type: 'object',
        properties: {
          query: { type: 'string' },
          depth: { type: 'number', default: 2 }
        }
      }
    },
    {
      name: 'generate_issue_context',
      description: 'Issue作成用のコンテキストを生成',
      inputSchema: {
        type: 'object',
        properties: {
          task: { type: 'string' },
          member: { type: 'string' }
        }
      }
    }
  ]
}));

// 検索実行
server.setRequestHandler('tools/call', async (request) => {
  const { name, arguments: args } = request.params;
  
  if (name === 'search_wiki') {
    const results = await searchEngine.search(args.query, args.depth);
    return {
      content: [{
        type: 'text',
        text: formatSearchResults(results)
      }]
    };
  }
  
  if (name === 'generate_issue_context') {
    const context = await searchEngine.generateContext(args.task, args.member);
    return {
      content: [{
        type: 'text',
        text: context
      }]
    };
  }
});

server.connect(process.stdin, process.stdout);
```

### 4. 検索エンジン
```typescript
// wiki-search-engine.ts
import Fuse from 'fuse.js';

export class WikiSearchEngine {
  private fuse: Fuse<any>;
  private graph: KnowledgeGraph;
  
  async search(query: string, depth: number = 2) {
    // Step 1: Fuzzy検索でエントリーポイントを見つける
    const fuzzyResults = this.fuse.search(query);
    
    // Step 2: グラフを辿って関連情報を収集
    const allRelated = new Set<string>();
    fuzzyResults.forEach(result => {
      const related = this.graph.searchRelated(result.item.id, depth);
      related.forEach(r => allRelated.add(r));
    });
    
    // Step 3: 優先度付けして返す
    return this.prioritizeResults(query, Array.from(allRelated));
  }
  
  async generateContext(task: string, member?: string) {
    // タスクから関連情報を検索
    const searchResults = await this.search(task);
    
    // テンプレートベースで生成
    return `
# 実装コンテキスト：${task}

## 関連する設計情報
${this.extractDesignInfo(searchResults)}

## 依存関係
${this.extractDependencies(searchResults)}

## 実装時の注意点
${this.extractCaveats(searchResults)}

## 参考実装
${this.extractCodeExamples(searchResults)}
    `.trim();
  }
}
```

## 実装の工夫点

### 1. 段階的な精度向上
- Phase 1: キーワードマッチング
- Phase 2: 構造的類似性（見出し構造）
- Phase 3: コード解析による依存関係

### 2. 実用性重視
- 完璧な意味理解より「使える」を優先
- 人間が最終調整する前提
- 漏れより誤検出を許容

### 3. 拡張性
- プラグイン構造で解析器を追加可能
- データベースは後で差し替え可能
- MCPツールは段階的に追加

## 成功指標

1. **検索精度**: 関連情報の8割以上をカバー
2. **処理速度**: Wiki全体を10秒以内で解析
3. **使いやすさ**: 3コマンド以内で情報取得

## 覚悟と決意

このプロトタイプは「完璧」ではありません。しかし：
- **動くものを1週間で作る**
- **実際に使って改善する**
- **理論より実践を重視する**

技術者として、この挑戦を完遂します！！！🔥🔥🔥