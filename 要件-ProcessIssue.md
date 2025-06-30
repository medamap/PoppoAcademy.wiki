# Issue処理要件

## 概要

- ぽっぽ学園のシステムは、Issue の新規投稿及び、新規コメントに反応してAIにて処理が行われる
- この項目は、Issue の登録・コメント検知を行い、どのようにふるまうかを定義する

## 処理対象となるIssue

- 新規登録されたIssueかつdesctiption内に`@execute`が記載されたもの
- 新規登録されたIssueのコメントかつcomment内に`@execute`が記載されたもの

## 無視されるIssue

- 既存Issueのdescriptionまたはcommentを編集しかつ`@execute`を追記したもの
- 既存Issueかつ、ステータスで処理済のもの

