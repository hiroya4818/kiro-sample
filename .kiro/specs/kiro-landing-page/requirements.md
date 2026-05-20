# Requirements Document

## Introduction

本ドキュメントは、AWS が開発した AI 搭載開発環境「Kiro」のランディングページ（LP）に関する要件を定義します。このLPは、Kiroの特徴・機能・メリットを訴求し、開発者の関心を引き、利用登録・ダウンロードへの行動を促進することを目的とします。ターゲットユーザーは、生産性向上を求めるソフトウェア開発者（個人・チーム問わず）です。

---

## Glossary

- **LP（ランディングページ）**: ユーザーが最初に訪問するWebページ。コンバージョン（登録・ダウンロード）を目的とする。
- **Kiro**: AWS が開発した AI 搭載の統合開発環境（IDE）。
- **CTA（Call to Action）**: ユーザーに特定の行動を促すボタンやリンク（例：「今すぐ試す」）。
- **Hero_Section**: LPの最上部に配置される、最も目立つメインビジュアルエリア。
- **Feature_Section**: Kiroの機能・特徴を紹介するセクション。
- **Testimonial_Section**: ユーザーの声・推薦文を掲載するセクション。
- **Footer**: ページ最下部のナビゲーション・法的情報エリア。
- **LP_System**: ランディングページ全体を構成するWebシステム。
- **Visitor**: LPを訪問するユーザー（未登録・登録済み問わず）。
- **Responsive_Layout**: デバイス（PC・タブレット・スマートフォン）に応じてレイアウトが最適化される設計。

---

## Requirements

### Requirement 1: ヒーローセクションの表示

**User Story:** 開発者として、Kiroが何であるかを一目で理解したい。そうすることで、自分にとって有益なツールかどうかを素早く判断できる。

#### Acceptance Criteria

1. THE LP_System SHALL Hero_Section を初期ビューポート内（スクロールなしで表示される領域）の最上部に表示する。
2. THE Hero_Section SHALL Kiroのキャッチコピーを 1 文・60 文字以内で表示する。
3. THE Hero_Section SHALL Kiroの概要説明文を 3 文・200 文字以内で表示する。
4. THE Hero_Section SHALL 主要 CTA ボタン（「今すぐ無料で試す」）をキャッチコピーおよび説明文の直下または右隣に表示する。
5. THE Hero_Section SHALL Kiroの動作イメージを示すビジュアル（スクリーンショットまたはアニメーション）を表示する。
6. IF Hero_Section のビジュアルの読み込みに失敗した場合、THEN THE Hero_Section SHALL 代替テキストまたはプレースホルダー画像を表示する。

---

### Requirement 2: 主要機能の紹介

**User Story:** 開発者として、Kiroの具体的な機能を知りたい。そうすることで、自分の開発ワークフローに組み込めるか判断できる。

#### Acceptance Criteria

1. THE Feature_Section SHALL Kiroの主要機能を 4 項目以上 8 項目以下で表示する。
2. THE Feature_Section SHALL 各機能に対してアイコン（代替テキスト付き）・タイトル（30 文字以内）・説明文（100 文字以内）を表示する。
3. WHEN Visitor が機能項目にホバーまたはタップした場合、THE Feature_Section SHALL 150ms 以上 300ms 以内の持続時間で不透明度またはスケール変化による視覚的フィードバックを表示する。
4. THE Feature_Section SHALL 以下の機能を必ず含む：
   - AI によるコード補完・生成
   - スペック駆動開発（Spec-driven development）
   - AWS サービスとのネイティブ統合
   - エージェントによる自律的なタスク実行

---

### Requirement 3: ユーザーの声・社会的証明

**User Story:** 開発者として、他の開発者がKiroをどう評価しているか知りたい。そうすることで、導入への信頼感を高められる。

#### Acceptance Criteria

1. THE Testimonial_Section SHALL 実際のユーザーまたはベータテスターの推薦文を 3 件以上表示する。
2. THE Testimonial_Section SHALL 各推薦文に対して氏名・役職・所属組織を表示する。
3. IF 推薦文の氏名が未提供の場合、THEN THE Testimonial_Section SHALL 氏名を「匿名」と表示する。IF 役職が未提供の場合、THEN THE Testimonial_Section SHALL 役職を「ソフトウェアエンジニア」と表示する。IF 所属組織が未提供の場合、THEN THE Testimonial_Section SHALL 所属組織の表示を省略する。
4. THE Testimonial_Section SHALL 推薦文を 200 文字以内に収め、200 文字を超える場合は 200 文字で切り捨てて末尾に「…」を表示する。

---

### Requirement 4: CTA（行動喚起）の配置

**User Story:** 開発者として、興味を持った瞬間にすぐ登録・ダウンロードできるようにしたい。そうすることで、離脱せずにアクションを起こせる。

#### Acceptance Criteria

1. THE LP_System SHALL CTA ボタンをページ内に 3 箇所以上配置する（Hero_Section・Feature_Section 末尾・Footer 直上）。
2. THE LP_System SHALL 各 CTA ボタンに対して有効な遷移先 URL を設定し、リンク切れのない状態を維持する。
3. WHEN Visitor が CTA ボタンをクリックした場合、THE LP_System SHALL クリック時点から 1 秒以内に登録ページまたはダウンロードページへ同一タブで遷移する。
4. THE LP_System SHALL Hero_Section の CTA ボタンのラベルを「今すぐ無料で試す」とし、それ以外の CTA ボタンのラベルを「ダウンロード」に統一する。
5. IF CTA ボタンの遷移先 URL が無効または到達不能な場合、THEN THE LP_System SHALL エラーページではなく LP 内にエラーメッセージを表示する。

---

### Requirement 5: レスポンシブデザイン

**User Story:** 開発者として、スマートフォンやタブレットからでも快適にLPを閲覧したい。そうすることで、デバイスを問わず情報を得られる。

#### Acceptance Criteria

1. THE LP_System SHALL Responsive_Layout を採用し、画面幅 320px 以上のデバイスで水平スクロールなし・コンテンツ切れなしで正常に表示する。
2. IF 画面幅が 768px 未満の場合、THEN THE LP_System SHALL ナビゲーションメニューをハンバーガーメニューに切り替え、タップで開閉できるようにする。
3. IF 画面幅が 768px 未満の場合、THEN THE LP_System SHALL 複数カラムレイアウトを 1 カラムに切り替える。
4. THE LP_System SHALL タッチターゲット（ボタン・リンク等）の最小サイズを 44×44px 以上とし、タップ・スワイプ操作に対応したインタラクションを提供する。
5. IF 画面幅が 768px 以上 1024px 未満の場合、THEN THE LP_System SHALL タブレット向け中間レイアウト（2カラム）を適用する。

---

### Requirement 6: ページパフォーマンス

**User Story:** 開発者として、LPが素早く表示されることを期待する。そうすることで、待ち時間なく情報を確認できる。

#### Acceptance Criteria

1. WHEN ネットワーク速度が 30Mbps 以上の環境下で Google PageSpeed Insights のラボ測定を実施した場合、THE LP_System SHALL LCP（Largest Contentful Paint）を 2.5 秒以内に収める。
2. THE LP_System SHALL Google PageSpeed Insights のモバイルスコアで 80 点以上を達成する。
3. THE LP_System SHALL 画像アセットを WebP 形式で提供し、WebP 非対応ブラウザ向けに JPEG/PNG フォールバックを用意する。各画像ファイルサイズは 500KB 以内とする。
4. IF ネットワーク速度が 1.6Mbps 以下（3G 相当）の場合、THEN THE LP_System SHALL テキストコンテンツを画像より先にレンダリングする。

---

### Requirement 7: ナビゲーションとフッター

**User Story:** 開発者として、LPの各セクションへ素早くアクセスしたい。そうすることで、必要な情報を効率よく見つけられる。

#### Acceptance Criteria

1. THE LP_System SHALL ページ上部にスティッキーナビゲーションバーを表示し、スクロール中もビューポート上部に固定する。
2. THE LP_System SHALL ナビゲーションバーに Hero_Section・Feature_Section・Testimonial_Section・Footer への各アンカーリンクを含める。
3. WHEN Visitor がナビゲーションリンクをクリックした場合、THE LP_System SHALL 対象セクションの先頭がビューポート上部に到達するまでスムーズスクロールする。
4. THE Footer SHALL プライバシーポリシー・利用規約・著作権表示へのリンクを含め、各リンクが遷移できる状態を維持する。
5. THE Footer SHALL AWS の公式素材から取得したロゴを改変せずに使用する。
6. IF 画面幅が 768px 未満の場合、THEN THE LP_System SHALL ナビゲーションバーのアンカーリンクをハンバーガーメニュー内に格納し、メニュー展開時に表示する。

---

### Requirement 8: アクセシビリティ

**User Story:** すべての開発者として、障害の有無に関わらずLPを利用できるようにしたい。そうすることで、より多くのユーザーにKiroを届けられる。

#### Acceptance Criteria

1. THE LP_System SHALL WCAG 2.1 AA 基準に準拠する。
2. THE LP_System SHALL 情報を伝える画像に対して内容を説明する alt 属性を設定し、装飾的画像に対して alt="" を設定する。
3. THE LP_System SHALL キーボード操作のみでページ全体をナビゲートできるようにし、フォーカスインジケーターを視覚的に明示し、論理的なフォーカス順序を維持する。
4. THE LP_System SHALL 通常テキストと背景のコントラスト比を 4.5:1 以上に保つ。ただし、18pt 以上または太字 14pt 以上の大きいテキストは 3:1 以上とする。
5. THE LP_System SHALL `<header>`・`<nav>`・`<main>`・`<footer>` 等の HTML ランドマーク要素および適切な ARIA ラベルを使用し、スクリーンリーダーがページ構造を正確に読み上げられるようにする。
6. THE LP_System SHALL すべてのインタラクティブ要素（ボタン・リンク・フォーム等）をキーボードおよびスクリーンリーダーで操作可能にする。

---

### Requirement 9: 多言語対応（日本語優先）

**User Story:** 日本人開発者として、日本語でKiroの情報を読みたい。そうすることで、内容を正確に理解できる。

#### Acceptance Criteria

1. THE LP_System SHALL デフォルト言語として日本語（ja）を提供し、`<html lang="ja">` を設定する。
2. THE LP_System SHALL ナビゲーションバー内に言語切り替えボタン（日本語 / English）を表示する。
3. IF Visitor のブラウザの言語設定が英語（en）の場合、THEN THE LP_System SHALL 英語版コンテンツを優先表示する。
4. THE LP_System SHALL 日本語フォントとして Noto Sans JP を使用する。
5. IF Visitor のブラウザの言語設定が日本語・英語以外の場合、THEN THE LP_System SHALL 日本語コンテンツをフォールバックとして表示する。
6. WHEN Visitor が言語切り替えボタンで言語を変更した場合、THE LP_System SHALL 選択した言語設定を localStorage に保存し、次回訪問時も同じ言語で表示する。

---

### Requirement 10: アナリティクスとトラッキング

**User Story:** マーケターとして、LPの訪問者行動を計測したい。そうすることで、コンバージョン改善のためのデータを収集できる。

#### Acceptance Criteria

1. THE LP_System SHALL ページビュー・イベントトラッキング・セッション計測の機能を持つ Google Analytics 4（GA4）を統合する。
2. WHEN Visitor が CTA ボタンをクリックした場合、THE LP_System SHALL 配置セクション名およびボタンラベルを識別子として含むクリックイベントをアナリティクスに送信する。
3. WHEN ページが読み込まれた場合、THE LP_System SHALL ページビューイベントをアナリティクスに送信し、ページビュー・直帰率・平均滞在時間を計測する。
4. IF Visitor がクッキー同意を拒否した場合、THEN THE LP_System SHALL アナリティクスへのデータ送信を含むトラッキングスクリプトの実行を停止する。
5. WHEN Visitor が初回訪問した場合、THE LP_System SHALL アナリティクススクリプト実行前にクッキー同意バナーを表示し、同意が得られるまでトラッキングスクリプトを実行しない。このバナーは EU の GDPR および日本の個人情報保護法に準拠する。
6. WHEN Visitor がクッキー同意バナーで選択を行った場合、THE LP_System SHALL 同意状態を 365 日間保存し、保存期間内は再度バナーを表示しない。
