skills/ai-manzai/SKILL.md を読み込んだうえで、以下の手順を実行してください。

## 手順

### Step 1: 曜日・カテゴリ・フォーマット確定

**Bashコマンドで今日の曜日を確認する**。自分で計算・推測してはならない。

```bash
TZ=Asia/Tokyo date +%u
```

| 曜日 | フォーマット | カテゴリ |
|------|------------|---------|
| 月 | Twitter風 | 📰 ニュース・トレンド |
| 火 | 2ch風 | 💡 実践Tips・使い方 |
| 水 | Twitter風 | 📊 事例・活用実績 |
| 木 | 2ch風 | 🧠 ビジネス思考 |
| 金 | Twitter風 | 🔧 豆知識・設定Tips |

### Step 2: 全ソース並列fetch

SKILL.md の「2-1. 並列fetch」に従い、当日カテゴリの全ソースを同時にfetchする。**結果をすべて記録しておく**（後のDM送信で使用）。

### Step 3: 候補を5件程度に絞り込み

pre-filterと絞り込みルール（SKILL.md Step 2参照）を適用して5件程度に絞る。**各記事を残した・除外した理由を記録しておく**。

### Step 4: 最終1件を選定

5件の中から漫才映えする1記事を選ぶ。**選んだ理由を記録しておく**。

### Step 5: 選定過程をDMに送信

Slack API（curl）で `channel: D07S7KE6B7V` に選定レポートを送信する。SKILL.md Step 2-5 のフォーマットに従うこと。

### Step 6: 漫才を自動投稿

SKILL.md の Step 3〜7（キャラ選定・情報読み込み・台本生成・Slack投稿・リアクション・成長ログ更新）を実行して `C0B4QFA5ALE` に投稿する。ユーザーへの確認は不要。

### Step 7: 成長ログ更新後のコミット

成長ログが更新された場合、以下を実行：

```bash
cd /home/runner/work/ai-manzai/ai-manzai
git config user.name "github-actions[bot]"
git config user.email "github-actions[bot]@users.noreply.github.com"
git add skills/ai-manzai/characters/*_growth.md
git diff --cached --quiet || git commit -m "update character growth logs $(TZ=Asia/Tokyo date +%Y-%m-%d)"
git diff --cached --quiet || git push
```
