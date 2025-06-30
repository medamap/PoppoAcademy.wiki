# Wikiメタデータシステム

## 概要
Wiki記事を構造化されたJSONメタデータに変換し、効率的な情報抽出を可能にするシステム。

## 基本構造

### Wiki記事の解析
```typescript
interface WikiArticle {
  path: string;
  title: string;
  category: string;
  metadata: {
    summary: string;
    keywords: string[];
    dependencies: string[];
    priority: 'essential' | 'contextual' | 'reference';
  };
  sections: Section[];
}

interface Section {
  heading: string;
  level: number;
  content: string;
  codeBlocks?: CodeBlock[];
}
```

### メタデータ抽出例
```yaml
# 部員-ぽっぽ.md から抽出
{
  "path": "部員-ぽっぽ.md",
  "title": "ぽっぽ（副部長）",
  "category": "members",
  "metadata": {
    "summary": "GitHub Issue監視とメッセージ振り分けを担当",
    "keywords": ["Issue監視", "ポーリング", "@task", "メッセージング"],
    "dependencies": ["GitHub API", "ClubMessage", "ProcessTag"],
    "priority": "essential"
  },
  "sections": [
    {
      "heading": "基本情報",
      "level": 2,
      "content": "役職: 副部長..."
    },
    {
      "heading": "技術仕様",
      "level": 2,
      "content": "Issue監視の実装...",
      "codeBlocks": [
        {
          "language": "typescript",
          "content": "async poll() {...}"
        }
      ]
    }
  ]
}
```

## 実装アプローチ

### 1. Markdownパーサー
```typescript
class WikiParser {
  parse(markdown: string): WikiArticle {
    // frontmatterからメタデータ抽出
    const frontmatter = this.extractFrontmatter(markdown);
    
    // 見出し構造の解析
    const sections = this.parseSections(markdown);
    
    // キーワード自動抽出
    const keywords = this.extractKeywords(sections);
    
    return {
      metadata: { ...frontmatter, keywords },
      sections
    };
  }
}
```

### 2. インデックスビルダー
```typescript
class WikiIndexBuilder {
  async buildIndex(wikiDir: string): Promise<WikiIndex> {
    const articles = await this.parseAllArticles(wikiDir);
    
    return {
      byCategory: this.groupByCategory(articles),
      byKeyword: this.buildKeywordIndex(articles),
      byDependency: this.buildDependencyGraph(articles),
      essentials: articles.filter(a => a.metadata.priority === 'essential')
    };
  }
}
```

### 3. コンテキスト抽出
```typescript
class ContextExtractor {
  extract(issue: Issue, index: WikiIndex): ExtractedContext {
    // Issueからキーワード抽出
    const issueKeywords = this.analyzeIssue(issue);
    
    // 関連記事の特定
    const relevantArticles = index.findByKeywords(issueKeywords);
    
    // 優先度に基づいて情報を構築
    return {
      essential: this.extractEssentials(relevantArticles),
      contextual: this.extractContextual(relevantArticles, issueKeywords),
      references: this.buildReferences(relevantArticles)
    };
  }
}
```

## メタデータの活用

### Issue作成時の自動補完
```typescript
// Issue作成支援
const issueTemplate = await contextExtractor.generateTemplate({
  task: "ぽっぽちゃんのIssue監視機能を実装",
  relatedMembers: ["poppo"],
  processTag: "@req"
});

// 結果：必要な情報が自動的に含まれたIssue
```

### 依存関係の可視化
```typescript
// どの部員がどの技術に依存しているか
const dependencies = index.getDependencyGraph();
// poppo -> GitHub API, ClubMessage
// riko -> PaiService, ClubMessage
// mugi -> PaiService, GitHub API
```

## 期待される効果

1. **自動的なコンテキスト構築**
   - Issueの内容から必要なWiki情報を自動抽出
   - 優先度に基づいた情報の取捨選択

2. **保守性の向上**
   - Wiki更新時の影響範囲を把握
   - 依存関係の明確化

3. **開発効率の改善**
   - Issue作成時間の短縮
   - 必要な情報の漏れを防止