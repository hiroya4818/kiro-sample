# Implementation Plan: Kiro Landing Page

## Overview

Next.js 14 (App Router) + TypeScript + Tailwind CSS を用いて Kiro ランディングページを実装する。SSG による高速表示、i18n（日本語/英語）、GA4 アナリティクス、クッキー同意管理、アクセシビリティ（WCAG 2.1 AA）を段階的に構築し、各ステップで動作確認できるよう設計する。

---

## Tasks

- [ ] 1. プロジェクト基盤のセットアップ
  - Next.js 14 (App Router)・TypeScript・Tailwind CSS プロジェクトを初期化する
  - `src/` ディレクトリ構成（`app/[locale]/`・`components/`・`i18n/`・`locales/`・`lib/`）を作成する
  - `next-intl`・`framer-motion`・`fast-check`・`@next/third-parties`・`@testing-library/react`・`vitest`・`axe-core`・`jest-axe` を依存関係に追加する
  - `i18n/routing.ts` にロケール定義（`locales: ['ja', 'en']`・`defaultLocale: 'ja'`）を実装する
  - `app/middleware.ts` に Accept-Language ヘッダー解析とロケールリダイレクトロジックを実装する
  - `app/[locale]/layout.tsx` に `<html lang={locale}>`・Noto Sans JP フォント・メタデータを設定する
  - _Requirements: 9.1, 9.3, 9.5_

- [ ] 2. 翻訳リソースとユーティリティ関数の実装
  - [ ] 2.1 翻訳 JSON ファイルの作成
    - `locales/ja.json` と `locales/en.json` を設計書のスキーマに従って作成する（nav・hero・features・testimonials・cta_section・footer・cookie の各キー）
    - `i18n/request.ts` に next-intl サーバー設定を実装する
    - _Requirements: 9.1, 9.2, 9.4_

  - [ ] 2.2 推薦文ユーティリティ関数の実装
    - `lib/testimonial.ts` に `truncateTestimonial(text: string): string` を実装する（200 文字超過時は切り捨て + "…"）
    - `lib/testimonial.ts` に `normalizeTestimonial(testimonial: Testimonial): NormalizedTestimonial` を実装する（null フィールドのデフォルト値補完）
    - _Requirements: 3.3, 3.4_

  - [ ]* 2.3 Property 1: 推薦文の切り捨てプロパティテスト
    - **Property 1: 推薦文の切り捨て**
    - fast-check で任意の文字列（0〜500 文字）に対して `truncateTestimonial` の結果が 200 文字以内であり、元テキストが 200 文字超の場合は "…" で終わることを検証する
    - **Validates: Requirements 3.4**

  - [ ]* 2.4 Property 2: 推薦文デフォルト値補完プロパティテスト
    - **Property 2: 推薦文のデフォルト値補完**
    - fast-check で `name`・`role`・`organization` が null/非 null の任意の組み合わせに対して `normalizeTestimonial` の結果が正しいデフォルト値を返すことを検証する
    - **Validates: Requirements 3.3**

- [ ] 3. 言語設定・同意状態の永続化ライブラリ実装
  - [ ] 3.1 言語設定永続化の実装
    - `lib/locale.ts` に `saveLocalePreference(locale: Locale): void` と `loadLocalePreference(): Locale | null` を実装する（localStorage の `kiro_lang` キーを使用）
    - localStorage アクセス失敗時（プライベートブラウジング等）はメモリフォールバックを実装する
    - _Requirements: 9.6_

  - [ ]* 3.2 Property 3: 言語設定永続化ラウンドトリッププロパティテスト
    - **Property 3: 言語設定の永続化ラウンドトリップ**
    - fast-check で有効なロケール値（`'ja'` または `'en'`）に対して `saveLocalePreference` → `loadLocalePreference` のラウンドトリップが同じ値を返すことを検証する
    - **Validates: Requirements 9.6**

  - [ ] 3.3 クッキー同意状態管理の実装
    - `lib/consent.ts` に `ConsentState` 型・`saveConsentState(state: boolean): void`・`loadConsentState(): ConsentState | null` を実装する（localStorage の `kiro_consent` キー、365 日有効期限）
    - _Requirements: 10.4, 10.5, 10.6_

  - [ ]* 3.4 Property 4: クッキー同意状態永続化ラウンドトリッププロパティテスト
    - **Property 4: クッキー同意状態の永続化ラウンドトリップ**
    - fast-check で同意状態（`true` または `false`）に対して `saveConsentState` → `loadConsentState` のラウンドトリップが同じ値を返し、365 日以内は有効と判定されることを検証する
    - **Validates: Requirements 10.6**

- [ ] 4. GA4 アナリティクスユーティリティと AnalyticsProvider の実装
  - [ ] 4.1 GA4 イベント送信ユーティリティの実装
    - `lib/analytics.ts` に `trackCtaClick(section: string, label: string): void` と `trackPageView(url: string): void` を実装する
    - _Requirements: 10.1, 10.2, 10.3_

  - [ ] 4.2 AnalyticsProvider コンポーネントの実装
    - `components/analytics/AnalyticsProvider.tsx` を実装する（`ConsentState.analytics === true` の場合のみ `<GoogleAnalytics gaId={gaId} />` をレンダリング）
    - `@next/third-parties/google` の `GoogleAnalytics` コンポーネントを使用する
    - _Requirements: 10.1, 10.4, 10.5_

- [ ] 5. CookieBanner コンポーネントの実装
  - [ ] 5.1 CookieBanner の実装
    - `components/ui/CookieBanner.tsx` を実装する（初回訪問時表示・同意/拒否ボタン・localStorage への同意状態保存）
    - GDPR および個人情報保護法に準拠したバナーテキストを日本語・英語で用意する
    - _Requirements: 10.4, 10.5, 10.6_

  - [ ]* 5.2 CookieBanner のユニットテスト
    - 初回訪問時にバナーが表示されること、同意後に非表示になること、拒否後に GA4 がロードされないことをテストする
    - _Requirements: 10.4, 10.5, 10.6_

- [ ] 6. CtaButton コンポーネントの実装
  - [ ] 6.1 CtaButton の実装
    - `components/ui/CtaButton.tsx` を実装する（`CtaButtonProps` インターフェース、クリック時の `trackCtaClick` 呼び出し、リンク切れ時のインラインエラーメッセージ表示）
    - `section === 'hero'` の場合はラベルを「今すぐ無料で試す」、それ以外は「ダウンロード」に設定する
    - タッチターゲット最小サイズ 44×44px を CSS で保証する
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 5.4_

  - [ ]* 6.2 Property 5: CTA ボタンラベル整合性プロパティテスト
    - **Property 5: CTA ボタンのラベル整合性**
    - fast-check で任意の `CtaButtonProps` インスタンスに対して `section === 'hero'` の場合はラベルが「今すぐ無料で試す」、それ以外は「ダウンロード」であることを検証する
    - **Validates: Requirements 4.4**

- [ ] 7. FeatureCard コンポーネントの実装
  - [ ] 7.1 FeatureCard の実装
    - `components/ui/FeatureCard.tsx` を実装する（`Feature` インターフェース、Framer Motion の `whileHover` で opacity/scale アニメーション duration 0.15〜0.30s）
    - アイコンに alt テキストを設定し、タイトル・説明文を表示する
    - _Requirements: 2.2, 2.3_

  - [ ]* 7.2 Property 6: 機能カードアニメーション持続時間プロパティテスト
    - **Property 6: 機能カードアニメーション持続時間の範囲**
    - fast-check で任意の `Feature` オブジェクトに対して `FeatureCard` のアニメーション `duration` 設定値が 0.15 秒以上 0.30 秒以下であることを検証する
    - **Validates: Requirements 2.3**

  - [ ]* 7.3 Property 7: 機能カード必須フィールド表示プロパティテスト
    - **Property 7: 機能カードの必須フィールド表示**
    - fast-check で有効な `Feature` オブジェクトに対して `FeatureCard` のレンダリング結果がアイコン・タイトル・説明文をすべて含むことを検証する
    - **Validates: Requirements 2.2**

- [ ] 8. TestimonialCard コンポーネントの実装
  - [ ] 8.1 TestimonialCard の実装
    - `components/ui/TestimonialCard.tsx` を実装する（`Testimonial` インターフェース、`normalizeTestimonial` と `truncateTestimonial` を使用して表示）
    - _Requirements: 3.1, 3.2, 3.3, 3.4_

  - [ ]* 8.2 TestimonialCard のユニットテスト
    - 氏名・役職・所属組織の null 時デフォルト値表示、200 文字超の推薦文切り捨て表示をテストする
    - _Requirements: 3.2, 3.3, 3.4_

- [ ] 9. チェックポイント — ユーティリティ・UI 基盤の確認
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 10. Navbar コンポーネントの実装
  - [ ] 10.1 Navbar の実装
    - `components/layout/Navbar.tsx` を実装する（スティッキー配置、アンカーリンク `#hero`・`#features`・`#testimonials`・`#footer`、言語切り替えボタン）
    - 画面幅 768px 未満でハンバーガーメニューに切り替え、タップで開閉できるようにする
    - ナビゲーションリンクのスムーズスクロールを実装する
    - _Requirements: 7.1, 7.2, 7.3, 7.6, 9.2_

  - [ ]* 10.2 Navbar のアクセシビリティテスト
    - axe-core で WCAG 2.1 AA 違反がないことを確認する（ARIA ラベル・フォーカス順序・コントラスト比）
    - _Requirements: 8.1, 8.3, 8.5, 8.6_

- [ ] 11. HeroSection コンポーネントの実装
  - [ ] 11.1 HeroSection の実装
    - `components/sections/HeroSection.tsx` を実装する（`<section id="hero">`、キャッチコピー・説明文・CTA ボタン・ビジュアル画像）
    - `next/image` で WebP 配信 + JPEG フォールバック、`onError` でプレースホルダー差し替えを実装する
    - 情報を伝える画像に空でない `alt` 属性を設定する
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 6.3_

  - [ ]* 11.2 Property 8: 画像 alt 属性設定プロパティテスト
    - **Property 8: 画像の alt 属性設定**
    - fast-check で任意の情報画像コンポーネントインスタンスに対してレンダリングされた `<img>` 要素が空でない `alt` 属性を持つことを検証する
    - **Validates: Requirements 8.2**

  - [ ]* 11.3 HeroSection のスナップショットテスト
    - 日本語・英語の両ロケールでスナップショットを生成し、レイアウト崩れを検出する
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5_

- [ ] 12. FeatureSection コンポーネントの実装
  - [ ] 12.1 FeatureSection の実装
    - `components/sections/FeatureSection.tsx` を実装する（`<section id="features">`、4〜8 件の機能カード表示）
    - 必須機能 4 件（AI コード補完・スペック駆動開発・AWS 統合・エージェント実行）を定数として定義する
    - Feature_Section 末尾に CTA ボタン（`section="features"`）を配置する
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 4.1_

  - [ ]* 12.2 FeatureSection のスナップショットテスト
    - 日本語・英語の両ロケールでスナップショットを生成する
    - _Requirements: 2.1, 2.2, 2.4_

- [ ] 13. TestimonialSection コンポーネントの実装
  - [ ] 13.1 TestimonialSection の実装
    - `components/sections/TestimonialSection.tsx` を実装する（`<section id="testimonials">`、3 件以上の推薦文カード表示）
    - _Requirements: 3.1, 3.2, 3.3, 3.4_

  - [ ]* 13.2 TestimonialSection のスナップショットテスト
    - 日本語・英語の両ロケールでスナップショットを生成する
    - _Requirements: 3.1, 3.2_

- [ ] 14. CtaSection と Footer コンポーネントの実装
  - [ ] 14.1 CtaSection の実装
    - `components/sections/CtaSection.tsx` を実装する（Footer 直上の CTA セクション、`section="footer-cta"` の CTA ボタン）
    - _Requirements: 4.1, 4.4_

  - [ ] 14.2 Footer の実装
    - `components/layout/Footer.tsx` を実装する（`<footer id="footer">`、プライバシーポリシー・利用規約・著作権表示リンク、AWS ロゴ）
    - _Requirements: 7.4, 7.5_

  - [ ]* 14.3 Footer のアクセシビリティテスト
    - axe-core で WCAG 2.1 AA 違反がないことを確認する
    - _Requirements: 8.1, 8.5_

- [ ] 15. LP 本体ページの組み立てとレスポンシブ対応
  - [ ] 15.1 app/[locale]/page.tsx の実装
    - `app/[locale]/page.tsx` に全セクション（Navbar・HeroSection・FeatureSection・TestimonialSection・CtaSection・Footer）を組み合わせる
    - `<header>`・`<nav>`・`<main>`・`<footer>` の HTML ランドマーク要素と適切な ARIA ラベルを設定する
    - AnalyticsProvider と CookieBanner を組み込む
    - _Requirements: 8.5, 10.1, 10.5_

  - [ ] 15.2 レスポンシブレイアウトの実装
    - Tailwind CSS でブレークポイント（320px・768px・1024px）に応じたレイアウト切り替えを実装する（1 カラム / 2 カラム / マルチカラム）
    - 768px 未満でハンバーガーメニューへの切り替えを確認する
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5_

  - [ ]* 15.3 レスポンシブレイアウトのユニットテスト
    - 各ブレークポイントでレイアウトが正しく切り替わることをテストする
    - _Requirements: 5.1, 5.2, 5.3, 5.5_

- [ ] 16. パフォーマンス最適化の実装
  - [ ] 16.1 画像最適化の実装
    - 全画像を WebP 形式で用意し、`next/image` の `<picture>` 要素による JPEG/PNG フォールバックを確認する
    - Hero ビジュアルに `priority` 属性を設定し、その他の画像に `loading="lazy"` を設定する
    - 各画像ファイルサイズが 500KB 以内であることを確認する
    - _Requirements: 6.3, 6.4_

  - [ ] 16.2 SSG ビルド設定の確認
    - `next.config.ts` で静的エクスポート設定を確認し、`next build` で全ページが静的 HTML として出力されることを確認する
    - _Requirements: 6.1, 6.2_

- [ ] 17. アクセシビリティの最終確認
  - [ ] 17.1 全セクションのアクセシビリティテスト
    - 全コンポーネントに対して axe-core を実行し、WCAG 2.1 AA 違反がないことを確認する
    - キーボードナビゲーション・フォーカスインジケーター・論理的フォーカス順序を検証する
    - コントラスト比（通常テキスト 4.5:1 以上、大きいテキスト 3:1 以上）を確認する
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5, 8.6_

- [ ] 18. 最終チェックポイント — 全テストの確認
  - Ensure all tests pass, ask the user if questions arise.

---

## Notes

- `*` が付いたサブタスクはオプションであり、MVP を優先する場合はスキップ可能
- 各タスクは特定の要件番号を参照しており、トレーサビリティを確保している
- チェックポイントで段階的な動作確認を行う
- プロパティテストは fast-check を使用し、最低 100 回のイテレーションを実行する
- ユニットテストは Vitest + Testing Library を使用する
- アクセシビリティテストは axe-core + jest-axe を使用する

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["2.1"] },
    { "id": 1, "tasks": ["2.2", "3.1", "3.3", "4.1"] },
    { "id": 2, "tasks": ["2.3", "2.4", "3.2", "3.4", "4.2", "5.1"] },
    { "id": 3, "tasks": ["5.2", "6.1"] },
    { "id": 4, "tasks": ["6.2", "7.1", "8.1"] },
    { "id": 5, "tasks": ["7.2", "7.3", "8.2", "10.1"] },
    { "id": 6, "tasks": ["10.2", "11.1"] },
    { "id": 7, "tasks": ["11.2", "11.3", "12.1"] },
    { "id": 8, "tasks": ["12.2", "13.1", "14.1", "14.2"] },
    { "id": 9, "tasks": ["13.2", "14.3", "15.1"] },
    { "id": 10, "tasks": ["15.2"] },
    { "id": 11, "tasks": ["15.3", "16.1", "16.2"] },
    { "id": 12, "tasks": ["17.1"] }
  ]
}
```
