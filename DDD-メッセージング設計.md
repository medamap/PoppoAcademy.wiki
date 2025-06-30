# メッセージング設計

## 概要
ぽっぽ学園の部員間コミュニケーションは、メッセージングパターンで実装します。各部員は独立したサービスとして動作し、ClubMessageを介して協調動作します。

## ClubMessage構造

```typescript
interface ClubMessage {
  id: string;                    // メッセージID（UUID）
  from: ClubMember;             // 送信元部員
  to: ClubMember | ProcessTag;  // 宛先（部員名または処理タグ）
  thread: IssueThread;          // GitHubのIssueスレッド
  processTag: ProcessTag;       // 処理タグ（@req, @spec等）
  timestamp: Date;              // タイムスタンプ
  correlationId?: string;       // 関連メッセージのID
  replyTo?: string;            // 返信先メッセージID
}

interface IssueThread {
  issueNumber: number;
  title: string;
  description: string;
  comments: Comment[];
  labels: string[];
  metadata: {
    lastFetchedAt: Date;
    lastUpdatedAt: Date;
  };
}
```

## 部員のメッセージング実装例

### ぽっぽちゃん（Issue監視）
```typescript
class PoppoService extends ClubMember {
  constructor(
    private gh: GitHubClient,
    private publisher: MessagePublisher
  ) {
    super('poppo');
  }

  async poll() {
    const threads = await this.gh.issues.fetch()
      .filter(issue => issue.updatedSince(this.lastPolled))
      .sort((a, b) => a.updatedAt - b.updatedAt);
    
    for (const thread of threads) {
      if (!thread.hasTag('@task')) continue;
      
      const processTag = thread.getProcessTag();
      const message = ClubMessage.create({
        from: this,
        to: this.resolveRecipient(processTag),
        thread: thread,
        processTag: processTag
      });
      
      await this.publisher.publish(message);
    }
  }
  
  private resolveRecipient(tag: ProcessTag): ClubMember {
    // @reqのみの場合はりこちゃんへ
    if (!tag || tag === '@task') return 'riko';
    
    // タグマッピングから宛先を解決
    return ProcessTagMapping[tag] || 'riko';
  }
}
```

### りこちゃん（振り分け）
```typescript
class RikoService extends ClubMember {
  constructor(
    private subscriber: MessageSubscriber,
    private publisher: MessagePublisher,
    private paiService: PaiService
  ) {
    super('riko');
    
    // 自分宛のメッセージを購読
    this.subscriber.subscribe('riko', this.handleMessage.bind(this));
  }
  
  async handleMessage(message: ClubMessage) {
    // ぱいちゃんに分類を依頼
    const classification = await this.paiService.classify(message.thread);
    
    // 分類結果に基づいて次の宛先を決定
    const nextRecipient = this.determineNextRecipient(classification);
    
    // メッセージを転送
    const forwardMessage = ClubMessage.create({
      from: this,
      to: nextRecipient,
      thread: message.thread,
      processTag: classification.tag,
      correlationId: message.id,
      metadata: {
        classification: classification,
        reason: classification.reason
      }
    });
    
    await this.publisher.publish(forwardMessage);
    
    // Issueにコメントを追加
    await this.gh.issues.addComment(
      message.thread.issueNumber,
      `@${classification.tag} として分類しました。${nextRecipient}さん、お願いします！`
    );
  }
}
```

### むぎちゃん（要件分解）
```typescript
class MugiService extends ClubMember {
  constructor(
    private subscriber: MessageSubscriber,
    private publisher: MessagePublisher,
    private paiService: PaiService
  ) {
    super('mugi');
    
    // @req タグのメッセージを購読
    this.subscriber.subscribe('mugi', this.handleMessage.bind(this));
  }
  
  async handleMessage(message: ClubMessage) {
    if (message.processTag !== '@req') return;
    
    // 要求を分解
    const decomposition = await this.paiService.decompose(message.thread);
    
    // 子要求は自分宛に再送信（再帰処理）
    for (const childReq of decomposition.childRequirements) {
      const childMessage = ClubMessage.create({
        from: this,
        to: this, // 自分宛
        thread: this.createChildThread(childReq),
        processTag: '@req',
        correlationId: message.id
      });
      
      await this.publisher.publish(childMessage);
    }
    
    // 要件定義は新規Issueとして作成
    for (const spec of decomposition.specifications) {
      await this.gh.issues.create({
        title: spec.title,
        body: `@spec ${spec.description}`,
        labels: ['specification', 'auto-generated']
      });
    }
  }
}
```

## メッセージングインフラ

```typescript
// シンプルなインメモリ実装
class InMemoryMessageBus implements MessagePublisher, MessageSubscriber {
  private subscribers = new Map<string, MessageHandler[]>();
  
  async publish(message: ClubMessage): Promise<void> {
    const handlers = this.subscribers.get(message.to) || [];
    
    // 非同期で配信（順序保証なし）
    await Promise.all(
      handlers.map(handler => handler(message))
    );
  }
  
  subscribe(topic: string, handler: MessageHandler): void {
    const handlers = this.subscribers.get(topic) || [];
    handlers.push(handler);
    this.subscribers.set(topic, handlers);
  }
}
```

## 設計上の注意点

1. **メッセージの永続化**: 現在の実装はインメモリですが、本番環境では永続化が必要
2. **エラーハンドリング**: メッセージ処理失敗時のリトライ機構
3. **デッドレターキュー**: 処理できないメッセージの隔離
4. **監視とロギング**: メッセージフローの可視化
5. **過度な疎結合の回避**: すべてをメッセージングにせず、適切なバランスを保つ