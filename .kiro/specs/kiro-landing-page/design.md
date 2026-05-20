# Design Document: Kiro Landing Page

## Overview

Kiro ランディングページ（LP）は、AWS が開発した AI 搭載 IDE「Kiro」を開発者に訴求し、登録・ダウンロードへのコンバージョンを最大化するための静的 Web ページです。

### 技術スタック選定

| 技術 | 選定理由 |
|------|---------|
| **Next.js 14 (App Router)** | SSG による高速初期表示、画像最適化、i18n ルーティング対応 |
| **TypeScript** | 型安全性によるバグ防止と保守性向上 |
| **Tailwind CSS** | ユーティリティファーストで迅速なレスポンシブ実装 |
| **next-intl** | App Router 対応の i18n ライブラリ。サーバーコンポーネントでの翻訳取得をサポート |
| **Google Analytics 4** | `@next/third-parties` の `GoogleAnalytics` コンポーネントで統合 |
| **Framer Motion** | 機能カードのホバーアニメーション（150〜300ms）を宣言的に実装 |

### 主要設計方針

- **静的サイト生成（SSG）**: ページ全体を `next build` 時に静的 HTML として出力し、LCP 2.5 秒以内を達成する
- **コンテンツ優先レンダリング**: 画像は `loading="lazy"` + `priority` 属性で制御し、テキストを先行表示
- **プログレッシブエンハンスメント**: JavaScript 無効環境でも基本コンテンツを閲覧可能にする
- **同意ファースト**: GA4 スクリプトはクッキー同意取得後にのみ実行する

---

## Architecture

```mermaid
graph TD
    A[Visitor Browser] -->|HTTPS| B[CDN / Vercel Edge]
    B --> C[Next.js Static HTML]
    C --> D[React Client Components]
    D --> E[ConsentManager]
    E -->|同意後のみ| F[GA4 gtag.js]
    D --> G[LanguageProvider]
    G --> H[next-intl]
    H --> I[/locales/ja.json]
    H --> J[/locales/en.json]
```

### ディレクトリ構成

```
src/
├── app/
│   ├── [locale]/
│   │   ├── layout.tsx          # HTML lang 属性、フォント、メタデータ
│   │   └── page.tsx            # LP 本体（各セクションの組み合わせ）
│   └── middleware.ts            # ロケール検出・リダイレクト
├── components/
│   ├── layout/
│   │   ├── Navbar.tsx           # スティッキーナビ、ハンバーガーメニュー
│   │   └── Footer.tsx           # リンク、著作権、AWS ロゴ
│   ├── sections/
│   │   ├── HeroSection.tsx
│   │   ├── FeatureSection.tsx
│   │   ├── TestimonialSection.tsx
│   │   └── CtaSection.tsx
│   ├── ui/
│   │   ├── CtaButton.tsx        # CTA ボタン共通コンポーネント
│   │   ├── FeatureCard.tsx      # 機能カード（アニメーション付き）
│   │   ├── TestimonialCard.tsx  # 推薦文カード
│   │   └── CookieBanner.tsx     # クッキー同意バナー
│   └── analytics/
│       └── AnalyticsProvider.tsx # GA4 同意制御ラッパー
├── i18n/
│   ├── routing.ts               # ロケール定義
│   └── request.ts               # next-intl サーバー設定
├── locales/
│   ├── ja.json                  # 日本語コンテンツ
│   └── en.json                  # 英語コンテンツ
└── lib/
    ├── analytics.ts             # GA4 イベント送信ユーティリティ
    └── consent.ts               # localStorage 同意状態管理
```

---

## Components and Interfaces

### Navbar

```typescript
interface NavbarProps {
  locale: 'ja' | 'en';
}
```

- スティッキー配置（`position: sticky; top: 0`）
- 画面幅 768px 未満でハンバーガーメニューに切り替え
- アンカーリンク: `#hero`, `#features`, `#testimonials`, `#footer`
- 言語切り替えボタン（日本語 / English）

### HeroSection

```typescript
interface HeroSectionProps {
  catchcopy: string;       // 60文字以内
  description: string;     // 200文字以内（3文）
  ctaLabel: string;        // 「今すぐ無料で試す」
  ctaHref: string;
  visualSrc: string;
  visualAlt: string;
}
```

- `<section id="hero">` でマークアップ
- ビジュアルは `next/image` で WebP 配信 + JPEG フォールバック
- 画像読み込み失敗時は `onError` でプレースホルダーに差し替え

### FeatureSection

```typescript
interface Feature {
  id: string;
  icon: React.ReactNode;   // SVG アイコン（alt テキスト付き）
  title: string;           // 30文字以内
  description: string;     // 100文字以内
}

interface FeatureSectionProps {
  features: Feature[];     // 4〜8件
}
```

- Framer Motion の `whileHover` で opacity/scale アニメーション（duration: 0.15〜0.3s）
- 必須機能 4 件は定数として定義し、コンテンツ管理から除外しない

### TestimonialSection

```typescript
interface Testimonial {
  id: string;
  quote: string;           // 200文字以内（超過時は切り捨て + "…"）
  name: string | null;     // null → "匿名"
  role: string | null;     // null → "ソフトウェアエンジニア"
  organization: string | null; // null → 表示省略
}
```

### CtaButton

```typescript
interface CtaButtonProps {
  label: string;
  href: string;
  section: 'hero' | 'features' | 'footer-cta'; // GA4 イベント識別子
  variant?: 'primary' | 'secondary';
}
```

- クリック時に `trackCtaClick(section, label)` を呼び出す
- `href` が無効な場合は LP 内エラーメッセージを表示（`onError` ハンドラ）

### CookieBanner

```typescript
interface ConsentState {
  analytics: boolean;
  savedAt: number;         // Unix timestamp
}
```

- 初回訪問時に表示（`localStorage` に `kiro_consent` キーが存在しない場合）
- 同意状態を 365 日間 `localStorage` に保存
- 同意拒否時は GA4 スクリプトをロードしない

### AnalyticsProvider

```typescript
interface AnalyticsProviderProps {
  children: React.ReactNode;
  gaId: string;
}
```

- `ConsentState.analytics === true` の場合のみ `<GoogleAnalytics gaId={gaId} />` をレンダリング
- `@next/third-parties/google` の `GoogleAnalytics` コンポーネントを使用

---

## Data Models

### 翻訳リソース（locales/ja.json の構造）

```json
{
  "nav": {
    "hero": "ホーム",
    "features": "機能",
    "testimonials": "ユーザーの声",
    "footer": "フッター",
    "lang_ja": "日本語",
    "lang_en": "English"
  },
  "hero": {
    "catchcopy": "AIと共に、開発の未来を切り拓く。",
    "description": "KiroはAWSが開発したAI搭載IDEです。...",
    "cta": "今すぐ無料で試す",
    "visual_alt": "Kiroの動作画面"
  },
  "features": {
    "title": "主要機能",
    "items": [
      {
        "id": "ai-completion",
        "title": "AIコード補完・生成",
        "description": "..."
      }
    ]
  },
  "testimonials": {
    "title": "ユーザーの声",
    "items": [...]
  },
  "cta_section": {
    "title": "今すぐKiroを試してみましょう",
    "button": "ダウンロード"
  },
  "footer": {
    "privacy": "プライバシーポリシー",
    "terms": "利用規約",
    "copyright": "© 2024 Amazon Web Services, Inc.",
    "download": "ダウンロード"
  },
  "cookie": {
    "message": "このサイトはアナリティクスのためにCookieを使用します。",
    "accept": "同意する",
    "decline": "拒否する"
  }
}
```

### ロケールルーティング

```typescript
// i18n/routing.ts
export const locales = ['ja', 'en'] as const;
export type Locale = (typeof locales)[number];
export const defaultLocale: Locale = 'ja';
```

### ミドルウェアによるロケール検出

```
1. localStorage の kiro_lang を確認（クライアントサイドで後処理）
2. Accept-Language ヘッダーを解析
3. en → /en/... にリダイレクト
4. それ以外 → /ja/... にリダイレクト（フォールバック）
```

### GA4 イベントスキーマ

```typescript
// lib/analytics.ts
export function trackCtaClick(section: string, label: string): void {
  if (typeof window === 'undefined') return;
  window.gtag?.('event', 'cta_click', {
    event_category: 'engagement',
    event_label: label,
    cta_section: section,
  });
}

export function trackPageView(url: string): void {
  window.gtag?.('event', 'page_view', { page_path: url });
}
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: 推薦文の切り捨て

*For any* 推薦文テキスト（文字列）に対して、`truncateTestimonial` 関数を適用した結果は常に 200 文字以内であり、元のテキストが 200 文字を超える場合は末尾が「…」で終わる。

**Validates: Requirements 3.4**

---

### Property 2: 推薦文のデフォルト値補完

*For any* `name`・`role`・`organization` フィールドが null または非 null の任意の組み合わせを持つ推薦文データオブジェクトに対して、`normalizeTestimonial` 関数を適用した結果は、`name` が null の場合は「匿名」、`role` が null の場合は「ソフトウェアエンジニア」、`organization` が null の場合は空文字列（表示省略）となる。

**Validates: Requirements 3.3**

---

### Property 3: 言語設定の永続化ラウンドトリップ

*For any* 有効なロケール値（`'ja'` または `'en'`）に対して、`saveLocalePreference(locale)` を呼び出した後に `loadLocalePreference()` を呼び出すと、保存したロケールと同じ値が返される。

**Validates: Requirements 9.6**

---

### Property 4: クッキー同意状態の永続化ラウンドトリップ

*For any* 同意状態（`true` または `false`）に対して、`saveConsentState(state)` を呼び出した後に `loadConsentState()` を呼び出すと、保存した状態と同じ値が返される。また、保存から 365 日以内であれば有効と判定される。

**Validates: Requirements 10.6**

---

### Property 5: CTA ボタンのラベル整合性

*For any* CTA ボタンコンポーネントのインスタンスに対して、`section === 'hero'` の場合はラベルが「今すぐ無料で試す」であり、それ以外のセクション（`'features'`・`'footer-cta'` 等）の場合はラベルが「ダウンロード」である。

**Validates: Requirements 4.4**

---

### Property 6: 機能カードアニメーション持続時間の範囲

*For any* 機能カードコンポーネントに対して、ホバー/タップ時のアニメーション `duration` 設定値は常に 0.15 秒以上 0.30 秒以下の範囲内に収まる。

**Validates: Requirements 2.3**

---

### Property 7: 機能カードの必須フィールド表示

*For any* 有効な `Feature` オブジェクト（`id`・`icon`・`title`・`description` を持つ）に対して、`FeatureCard` コンポーネントをレンダリングした結果は、アイコン要素・タイトルテキスト・説明文テキストをすべて含む。

**Validates: Requirements 2.2**

---

### Property 8: 画像の alt 属性設定

*For any* 情報を伝える画像コンポーネントのインスタンスに対して、レンダリングされた `<img>` 要素は空でない `alt` 属性を持つ。装飾的画像の場合は `alt=""` が設定される。

**Validates: Requirements 8.2**

---

## Error Handling

### 画像読み込み失敗

```typescript
// HeroSection.tsx
<Image
  src={visualSrc}
  alt={visualAlt}
  onError={(e) => {
    (e.target as HTMLImageElement).src = '/images/placeholder-hero.png';
  }}
/>
```

- `next/image` の `onError` コールバックでプレースホルダー画像に差し替え
- プレースホルダーは軽量な SVG または単色 PNG（< 1KB）

### CTA リンク切れ

```typescript
// CtaButton.tsx
const handleClick = async (href: string) => {
  try {
    const res = await fetch(href, { method: 'HEAD', mode: 'no-cors' });
    router.push(href);
  } catch {
    setError('現在このリンクは利用できません。しばらくしてから再度お試しください。');
  }
};
```

- ビルド時に `next build` の静的解析でリンク切れを検出
- ランタイムでは LP 内にインラインエラーメッセージを表示（エラーページへ遷移しない）

### ブラウザ言語フォールバック

- `Accept-Language` が `ja` でも `en` でもない場合 → 日本語（`/ja/`）にフォールバック
- `localStorage` アクセス失敗（プライベートブラウジング等）→ セッション内メモリで代替

### WebP 非対応ブラウザ

```html
<picture>
  <source srcSet="/images/hero.webp" type="image/webp" />
  <img src="/images/hero.jpg" alt="Kiroの動作画面" />
</picture>
```

`next/image` は自動的に `<picture>` 要素を生成し、WebP 非対応ブラウザには JPEG/PNG を配信する。

---

## Testing Strategy

### 方針

このフィーチャーは主に UI レンダリング・設定・外部サービス統合で構成されるため、プロパティベーステスト（PBT）は一部のピュア関数（テキスト変換・状態管理）にのみ適用し、UI コンポーネントにはスナップショットテストと例ベーステストを使用する。

### ユニットテスト（Vitest + Testing Library）

| テスト対象 | テスト内容 |
|-----------|-----------|
| `truncateTestimonial` | 200文字以内の文字列はそのまま返す、超過時は切り捨て + "…" |
| `normalizeTestimonial` | null フィールドのデフォルト値補完 |
| `saveLocalePreference` / `loadLocalePreference` | localStorage ラウンドトリップ |
| `saveConsentState` / `loadConsentState` | 同意状態の保存・読み込み・有効期限判定 |
| `CtaButton` | section に応じたラベル検証 |
| `FeatureCard` | アニメーション duration 設定値の範囲検証 |

### プロパティベーステスト（fast-check）

Property 1〜8 に対応するプロパティテストを実装する。各テストは最低 100 回のイテレーションを実行する。

```typescript
// 例: Property 1 の実装
import fc from 'fast-check';
import { truncateTestimonial } from '@/lib/testimonial';

test('Property 1: 推薦文の切り捨て', () => {
  // Feature: kiro-landing-page, Property 1: 推薦文の切り捨て
  fc.assert(
    fc.property(fc.string({ minLength: 0, maxLength: 500 }), (text) => {
      const result = truncateTestimonial(text);
      expect(result.length).toBeLessThanOrEqual(200);
      if (text.length > 200) {
        expect(result.endsWith('…')).toBe(true);
      }
    }),
    { numRuns: 100 }
  );
});

// 例: Property 2 の実装
import { normalizeTestimonial } from '@/lib/testimonial';

test('Property 2: 推薦文のデフォルト値補完', () => {
  // Feature: kiro-landing-page, Property 2: 推薦文のデフォルト値補完
  const nameArb = fc.option(fc.string({ minLength: 1 }), { nil: null });
  const roleArb = fc.option(fc.string({ minLength: 1 }), { nil: null });
  const orgArb = fc.option(fc.string({ minLength: 1 }), { nil: null });
  fc.assert(
    fc.property(nameArb, roleArb, orgArb, (name, role, organization) => {
      const result = normalizeTestimonial({ name, role, organization, quote: 'test', id: '1' });
      expect(result.name).toBe(name ?? '匿名');
      expect(result.role).toBe(role ?? 'ソフトウェアエンジニア');
      expect(result.organization).toBe(organization ?? '');
    }),
    { numRuns: 100 }
  );
});
```

### スナップショットテスト（Vitest + React Testing Library）

- `HeroSection`, `FeatureSection`, `TestimonialSection`, `Footer` の各セクションに対してスナップショットテストを実施
- 日本語・英語の両ロケールでスナップショットを生成

### アクセシビリティテスト（axe-core + jest-axe）

- 各セクションコンポーネントに対して `axe` を実行し、WCAG 2.1 AA 違反がないことを確認
- コントラスト比・alt 属性・ARIA ラベルを自動検証

### E2E テスト（Playwright）

| シナリオ | 検証内容 |
|---------|---------|
| CTA クリック遷移 | 1 秒以内に遷移先ページへ到達 |
| ハンバーガーメニュー | 768px 未満でメニュー開閉が動作する |
| スムーズスクロール | アンカーリンクで対象セクションへスクロール |
| クッキーバナー | 初回訪問時に表示、同意後に非表示 |
| 言語切り替え | ボタンクリックで言語が切り替わり localStorage に保存される |

### パフォーマンステスト

- `next build` 後に Lighthouse CI を実行し、モバイルスコア 80 点以上・LCP 2.5 秒以内を CI で検証
- 画像ファイルサイズは `imagemin` で 500KB 以内に圧縮されていることをビルド時に確認
