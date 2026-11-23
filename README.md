# 調べる・覚える — Standalone iPhone PT-BR ↔ 日本語 Translate Memo (V2)

A zero-backend, mobile-first Brazilian Portuguese (`pt-BR`) ↔ Japanese (`ja`) translation and vocabulary notebook built as a **single self-contained `index.html`**, needing internet exclusively when calling Google Translate.

## Running on iPhone (Connectivity & Persistence)

1. **Full-Screen Home Screen App Mode (Recommended PWA)**
   Host this folder (`index.html`, `manifest.webmanifest`, `sw.js`) on any static HTTPS URL (e.g., GitHub Pages, Cloudflare Pages, or Netlify Drop), open it in iPhone Safari, and tap **Share → Add to Home Screen** (`standalone` display mode per [Web App Manifest no iOS](https://blog.fellyph.com.br/desenvolvimento-mobile/utilizando-web-app-manifest-no-ios/) and [Apple Supported Meta Tags](https://developer.apple.com/library/archive/documentation/AppleApplications/Reference/SafariHTMLRef/Articles/MetaTags.html)). Home Screen installation isolates app storage from standard Safari tab eviction ([WebKit Storage Policy](https://webkit.org/blog/14403/updates-to-storage-policy/)) and caches the app shell offline via `sw.js`.
2. **Direct Single-File Local Mode (`index.html` Only)**
   Because iOS Files' built-in Quick Look preview disables `fetch()` network requests and blocks persistent storage ([Apple StackExchange Quick Look](https://apple.stackexchange.com/questions/373157/quick-look-preview-of-html-files-not-working-after-ios-13-upgrade-in-ipad)), opening `index.html` directly inside the **Files** app will block internet translation. Open it via **Safari** (hosted URL or local server) or a dedicated local HTML viewer app ([Pagira iOS HTML Guide](https://www.prestapps.com/pagira/blog/open-html-file-on-iphone)), and use **`⚙ → 🔌 接続・保存テスト`** inside the app to verify live translation and storage status.
3. **Automatic Save & Last-Usage Restoration**
   Every memo, word cache entry, active tab (`調べる` / `覚える` › `文` / `単語`), sort order, POS filter, mask mode, search query, and unfinished composer draft is mirrored across `localStorage` and `IndexedDB` on every change as well as on `pagehide` and `visibilitychange`, with a live **`保存済 HH:MM`** indicator in the top bar.

## V2 Features & Backend Engine

- **Sentence → Word Auto-Extraction with `例` Linking**: Saving a sentence (`文`) automatically tokenizes its Portuguese words (splitting enclitic pronouns like `-lo`/`-me` while keeping compounds like `segunda-feira`), skips creating duplicates by merging new example sentences into existing words' `examples[]`, and sets the original sentence as `例`.
- **3-Tier Automatic POS & Lemma Detection (11 Stamps)**: Classifies words across **`動` `名` `形` `前` `副` `代` `接` `冠` `感` `数` `句`** using **(1)** an embedded ~135-word offline PT-BR function-word & irregular-verb lexicon (`0ms`, zero API calls, preventing isolated `"no"`/`"a"` mistranslations), **(2)** Google Translate `dt=bd` dictionary POS + base lemma (`reverse_translation`), and **(3)** Portuguese morphological suffix rules.
- **Inline POS Editing, Ordering & Organization in `覚える`**:
  - Tap any `[動]` / `[名]` / `[前]` square stamp in **`覚える › 単語`** to change its POS inline.
  - Tap **`🗑 削除`** on any entry in `文` or `単語` to delete immediately with a **5-second `元に戻す` (Undo)** bar.
  - Sort by **Newest (`★` pinned first)**, **Oldest**, **Custom Order (`▲` / `▼`)**, **`A → Z` (`pt-BR` locale)**, or **POS Group**, hide function words (`冠・前・代・接`) in 1 tap, mark items **`✓ 覚えた`**, or use **`☑ 整理・選択`** for bulk delete, bulk POS updates, and duplicate merging.
- **Dual Storage & iPhone Ergonomics**: Mirrors data across **`IndexedDB` and `localStorage`** ([MDN Storage Quotas](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)) with offline translation queuing (`⏳ 未翻訳`), `📤 iPhone共有` JSON backup (`navigator.share`), IME `isComposing` guards, and `16px` inputs to prevent iOS Safari auto-zoom ([CSS-Tricks](https://css-tricks.com/16px-or-larger-text-prevents-ios-form-zoom/)).

## Google Translate Engines (`⚙`)

| Engine Mode | Auth | Details |
| --- | --- | --- |
| **Google Translate Web Mode (`gtx`, Default)** | None | Uses `translate.googleapis.com/translate_a/single` (`dt=t`, `dt=rm`, `dt=bd`, `dt=qca`, `dj=1`) with persistent local word caching to stay well under web rate limits ([Olbrasoft/Text #12](https://github.com/Olbrasoft/Text/issues/12)). |
| **Google Cloud Translation API v2** | API Key ([Authenticate to Cloud Translation](https://docs.cloud.google.com/translate/docs/authentication)) | Calls `POST https://translation.googleapis.com/language/translate/v2` ([Translate text with Cloud Translation](https://docs.cloud.google.com/translate/docs/translate-text)), which includes 500,000 free characters per month ([Google Cloud Translation](https://cloud.google.com/translate)). |
