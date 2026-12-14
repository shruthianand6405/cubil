# CUBIL centralised static translation engine — implementation guide

Revision 1.1.0-static. Replaces the earlier broad translation-engine proposal/package; do not deploy its dynamic APIs or components for this revision. Based on the supplied About CUBIL implementation documentation, not on the original widget source files. No additional frontend libraries, new database components or machine-translation credentials are needed.

## 1. Scope and architecture

One shared `frontend/translation-engine.js` attachment per browser document. Header/creator widgets and page widgets consume it. If App36 renders widgets in isolated iframes, each document must load the same attachment once; a parent window's global object is not assumed to be available. The library owns language resolution, session monitoring, translation dictionaries, static DOM translation, runtime templates, bounded cache, request deduplication, race protection and scoped RTL. Individual widgets retain their UI/business logic, navigation, English emergency fallback and custom renderers. The existing Settings and Footer remain the owners of preference persistence and session population.

```
Settings -> update-user-preference -> userdata_USER_PROFILE
         -> sessionStorage.cubil_user_preferences
Footer   -> get-user-preference -> same session key
         -> optional cubil_user_preferences notification
                        |
          TranslationEngine (one attachment)
           | language master / session ID
           | component + language + audience dictionaries
           | textContent / attributes / template values / lang + dir
           v
       J36.Notification.BlApi(url, token, payload)
           | get-available-languages
           | get-language-content
           v
       J36 CacheManager (raw data, explicit expiry)
           | cache miss
           v
       userdata_LANGUAGE + CUBIL_Language_Content
```

## 2. Database setup — retain existing components

- `userdata_LANGUAGE`: `id`, `language_code`, `language_name`.
- `userdata_USER_PROFILE`: `preferred_language_id`, managed by existing preference APIs, unchanged.
- `CUBIL_Language_Content`: `component_key`, `language_code`, `content_key`, `translated_text`, `is_active`, `user_type`.

Add `user_type` only if not already present; existing rows should be `all` (null/blank also supported). Use boolean `true` for active records. Keep one active row per `(component_key, language_code, content_key, user_type)`; treat null/blank as `all` for uniqueness. Use lowercase component keys and language codes, stable snake_case content keys. No new tables or columns are required beyond the user_type already described. If duplicate active rows exist, the last returned row wins within its audience; correct duplicates before deployment, do not rely on database row order. If J36 supports indexes, index component/language/active and enforce the logical uniqueness in the admin flow.

Example:

| component_key | language_code | content_key | translated_text | is_active | user_type |
|---|---|---|---|---|---|
| about_cubil | en | page_title | About CUBIL | true | all |
| about_cubil | ur | page_title | کیوبل کے بارے میں | true | all |
| home | en | welcome_user | Welcome, {name} | true | user |
| home | en | welcome_user | Welcome to CUBIL | true | guest |

Urdu example is illustrative and should be reviewed. Use your supplied existing key inventory, not a new naming convention. Maintain an `all` row for general keys. Database content must be plain text, never markup, credentials or personal information.

## 3. Deploy the two existing process APIs

Back up current scripts before replacing. Copy each `backend/*.js` directly into its corresponding existing J36 process Logic script; no bundler or shared backend file is required. Set `languageCacheScope` / `contentCacheScope` to the same deployment-specific identifier, e.g. `cubil-uat`. If multiple tenants have different content, isolate cache scopes using a verified server-side tenant identity or separate deployments; do not deploy the example fixed scope for mixed-tenant content. Verify `selectTableData` returns a row array and boolean `is_active`, as documented. The scripts expect the platform-provided `postData`, `userObject`, `selectTableData`, `resolve`, `CacheManager` bindings. The two scripts cache the same raw language master entry.

| URLName | file | request |
|---|---|---|
| get-available-languages | backend/get-available-languages.js | `{}` |
| get-language-content | backend/get-language-content.js | `{component_name, languageCode, is_guest?}` |

No new endpoints. Success shapes are retained:

```json
{"status":true,"statusCode":200,"isRecordFound":true,"data":{"languages":[{"id":1,"language_code":"en","language_name":"English"}]}}
```

```json
{"status":true,"statusCode":200,"message":"Language content fetched successfully.","isRecordFound":true,"data":{"componentName":"about_cubil","languageCode":"ur","userType":"guest","translations":{"page_title":"…"}}}
```

Invalid component/language returns 400; database failure returns 500 with `data: {}`. Cache failure falls back to database. The language master validates supported codes; the client still chooses the language. The server identifies guests by role 111 or `@guest.` login/email, otherwise a classified session is `user`. Undeterminable session uses boolean `is_guest`, default guest. The hint is retained for compatibility with the documented existing contract, **not authorization**. Both audiences' translations must be public UI copy; do not put protected material into a user-specific translation row. Actual roles/email field shapes and role classification require live verification. The server caches raw active rows and merges `all` first, then exact audience on every request. Never return raw cached rows to clients.

## 4. API Config and single attachment

Keep the current `API Config` entries, names and tokens. Upload `frontend/translation-engine.js` as one shared J36 attachment. Add its actual attachment URL to the existing shared header loader once (same mechanism as walkthrough/UI preferences). If a widget has a separate document, use the existing loader there with the same file, not a second library. Run `examples/bootstrap.js` integration code once per document (it is an example of setup code, not an additional library to upload).

The existing working API resolver is the source of truth for configuration field names. Supply a wrapper that accepts a URLName and returns `{url, token}`; it must resolve the case-insensitive `URLName`, build the full URL from `window.__PATH__.appUrls.businessIntelligence` plus configured `URLValue`, and return the exact configured encoded value. The original resolver and encoded field name were not supplied in the current documentation, so the wrapper is intentionally a deployment adapter rather than a guessed platform API. No hardcoded server address or token. Engine calls `J36.Notification.BlApi(config.url, config.token, payload)`.

```javascript
// Example only: pass your actual existing resolver and optional adapters.
await initializeCubilTranslation(resolveConfiguredApi, subscribeToPreferences, getCurrentAudience);
```

`resolveConfiguredApi` above is your adapter, not an App36 API. The optional subscription adapter accepts `(channel, handler)` and returns an unsubscribe function if supported. Bind the exact working `j3g6.subscribe` signature from About or another widget; do not invent it. The callback only triggers a session re-read. Without it, polling, focus, pageshow and storage events still work. `getCurrentAudience` returns `{scope, isGuest}` using a verified, opaque, non-secret auth-session identifier that changes on sign-in/out, and a boolean guest hint. Never use credentials, emails, names or raw session cookies. If no reliable scope is available, omit this adapter; persistent dictionaries are disabled, memory cache works per document. In this case require a full document reload (or `destroy`, `clearCache`, reinitialise and re-register) on sign-in/out. If your subscription cannot unsubscribe, avoid repeated destroy/init within a document or supply an adapter that gates callbacks after cleanup.

## 5. Widget migration — About CUBIL first

Keep current HTML/CSS, including empty text tags and scoped RTL rules. Keep the existing back button, layout and viewport code. Remove only the duplicated language list, API translation fetching, session polling/subscription and DOM translation code after the shared library is connected. Retain the full existing `ABOUT_DEFAULT_TRANSLATIONS` as emergency fallback. The supplied `examples/about.js`/`.html` are minimal examples, not drop-in replacements for the actual complete About widget.

```html
<h1 data-i18n="page_title"></h1>
<button data-i18n-aria-label="back_aria_label"><span data-i18n="back"></span></button>
```

```javascript
await window.TranslationEngine.registerPage({
    componentKey: 'about_cubil',
    root: '#aboutPage',
    fallbackTranslations: ABOUT_DEFAULT_TRANSLATIONS,
    onLanguageChange: () => {
        renderStats();
        renderJourney();
        renderValues();
    }
});
function getTranslation(key) {
    return window.TranslationEngine.t('about_cubil', key);
}
```

`onLanguageChange` runs after dictionaries are installed, including initial successful or fallback render. Existing custom renderers must keep escaping if using HTML strings; prefer `textContent`. `data-i18n` belongs on leaf text elements (setting textContent replaces nested elements). Use separate attributes for `placeholder`, `aria-label`, `title`; `data-i18n-ignore` excludes its subtree. Root receives `lang` and `dir`, not the whole application document. A MutationObserver translates added elements, not arbitrary text changes. For in-place attribute/key updates call `translateDOM` or `setTemplate`. Call `disconnect('about_cubil')` when a page root is removed; destroy the engine only when the document is actually torn down. Register one root per component per document.

## 6. Home, Header, Footer, Settings, Walkthrough

Register each root with its actual existing `component_key` and English fallback. Example Home in `examples/home.js` preserves `cbT(key, vars, fallback)` argument order. Existing header/footer code remains responsible for navigation and preferences; do not add another independent preference system. Settings still calls `update-user-preference`, writes `sessionStorage['cubil_user_preferences']`, then broadcasts on `cubil_user_preferences`. The engine polls every 750 ms and responds to storage/focus/pageshow/channel. It does not write preferences. `preferred_language_id` is resolved through the returned language list; unknown ID -> English. No network requests for unchanged preferences after success (unless a new widget is registered or an explicit refresh is requested). Failed loads retry at 15-second intervals. If a user selects a new language, outdated responses are discarded using a global sequence and per-page request counter. With separate iframe contexts, sessionStorage sharing and J36 notification delivery require runtime verification.

## 7. Translation lookup and templates

Precedence per key: selected-language database (audience override already applied) -> English database (only same returned audience) -> widget's English fallback dictionary -> explicit fallback -> raw key. English is always queried from the existing table, including for English users, and local strings are only emergency/missing-key fallback. For non-English pages target and English dictionaries are requested in parallel (each cached separately). On initial target failure, render English DB if available or JS fallback; later target failures keep the last rendered content and never change preference. The per-page handle's `getLanguage()` reports rendered language; engine `getLanguage()` reports resolved desired language. An empty successful target dictionary falls back key-by-key. If the language master fails initially, attempt English and retry master.

```javascript
window.TranslationEngine.t('home', 'welcome_user', {name: userName}, 'Welcome, {name}');
window.TranslationEngine.setTemplate('home', greetingElement, 'welcome_user', {name: userName});
```

Both `{name}` and `{{name}}` are accepted, with literal substitution (no eval); unmatched tokens remain visible. Use `Intl.NumberFormat` / `Intl.DateTimeFormat` in the widget for runtime numeric/date values, and separate plural keys if needed. Do not translate names, numbers or identifiers through a provider. Template values never enter translation API payloads or dictionary caches. This supports future dynamic UI now without machine translation.

## 8. Cache design, expiry and invalidation

| Layer | Contents | Default validity |
|---|---|---|
| Document memory | master, merged dictionaries, in-flight promises | master 5m, dictionary 2m, 80 entries |
| sessionStorage | master, and merged dictionaries only with stable session scope + known audience matching response | master 5m, dictionary 2m, 80 entries |
| J36 CacheManager | shared raw language master, active raw content rows per component/language | master 60m, content 5m |
| Existing database | authoritative language and content rows | until changed |

Cache IDs: backend `<scope>:i18n:v2:languages` and `<scope>:i18n:v2:content:about_cubil:ur`; browser `<scope>:i18n:static:v2:...` includes component, language and opaque session/audience identity. Backend stores `{rows,expiresAt}`; explicit TTL validation, no assumed native TTL. Cache failures do not prevent translation. No localStorage; dictionary session persistence is opt-in as above. On observed auth-scope or audience change, the engine clears merged dictionaries, resets displayed copy to neutral fallback and fetches the new audience. For logout, call `clearCache()` before navigation; otherwise session entries expire or remain inaccessible under a different scope. All content still must be non-sensitive. Frontend memory/persistent caching is bounded; backend physical eviction and concurrency are platform-specific. There is no distributed lock; two workers can fetch the same cold rows.

TTL is checked on lookup, not a guarantee that an already displayed page updates after expiry. Unchanged preferences do not generate periodic network traffic. To see edits while a widget remains mounted, explicitly refresh. Backend and frontend TTLs can compound (content normally up to ~7m on fresh lookups, language list ~65m); already mounted views stay unchanged until refresh or navigation. There is no new version table. After editing translation rows, remove the known backend cache entry using an authorised server-side maintenance operation (not a public API):

```javascript
const editedContentCache = new CacheManager({
    identifier: 'cubil-uat:i18n:v2:content:about_cubil:ur',
    persistent: true
});
await editedContentCache.Remove();
```

For language master changes remove `<scope>:i18n:v2:languages`. If removal semantics are not supported in your deployment, wait for TTL. Then call `TranslationEngine.clearCache()` and `await TranslationEngine.refresh()` in the active document. A client refresh alone cannot clear backend cache. For widespread emergency invalidation, change the cache key version in both process scripts and the frontend attachment, redeploy and reload. Never flush unrelated caches. Confirm CacheManager persistence, key restrictions, TTL and Remove/write semantics in UAT.

## 9. Public library interface

| Method | Purpose |
|---|---|
| configure(options) / init() | once per document |
| registerPage({componentKey, root, fallbackTranslations, onLanguageChange, observe}) | register widget, await first application |
| t(componentKey, key, vars?, fallback?) | synchronous dictionary lookup |
| setTemplate(componentKey, element, key, vars?, fallback?) | local runtime template |
| translateDOM(componentKey, root?) | translate explicit subtree |
| getLanguage() | desired code |
| refresh() | force frontend lookup and rerender; server cache remains valid |
| clearCache() | clear local memory and translation session entries, not preferences |
| disconnect(componentKey) / destroy() | observer / engine cleanup |
| setDebug(boolean) / getCacheStats() | central diagnostics |

`registerPage` returns `{t, translateDOM, getLanguage, disconnect}` scoped to that component. Debug mode logs API names, resolved code, preference ID and generic errors, never tokens or content. Set debug false in production. `getCacheStats()` is per document, not backend metrics.

## 10. Future dynamic translation (not implemented)

Do not add provider scripts, dynamic translation table, public-source registry or `data-i18n-dynamic` scanning now. The engine is structured so a future `translateText` / `translateBatch` extension can use the same active language and request guards. Keep original source text separate from displayed translated text. Add explicit public content eligibility, source hash/context keys, batching and reviewed translations at that stage. Never pass personal chats, user messages or sensitive health/housing details into a shared translation cache. Sona safety text should use reviewed static keys. Current dynamic templates are only interpolation, not free-text translation.

## 11. Validation and rollout

Run `node --test tests/*.test.js` from package root (Node 18+ recommended for local tests only; no Node dependency is introduced into App36). Tests use mocked J36 helpers, storage and minimal DOM; not browser or live platform tests. In App36 verify guest/user overrides incl. role 111 and @guest login; English DB source; Urdu RTL at mobile/desktop; language switch from Settings without reload; navigation back; session ID missing/unknown; newly added nodes; fallback on API config failure; cache reuse and expiry; changed translations after Remove+refresh; guest sign-in/out; separate widget contexts; no duplicate handlers; actual response shape, token resolution and boolean field types. Test against your real API config and existing fallback dictionaries before removing page-local logic. Roll out About first, then Home, Header/Footer, Settings and Walkthrough. Preserve previous working APIs/library attachments for rollback.

## 12. Decisions and blockers

Only the implementation documentation was provided, not the live About/Home/Settings/Footer scripts or complete key inventory file. The examples demonstrate migration rather than replacing those full widgets. API configuration, subscription and authenticated session-scope adapters must be connected to verified existing code. Polling remains functional without a notification adapter. Static-only architecture intentionally omits the earlier manifest/version/dynamic-provider APIs and tables. TTL policy, client English DB fallback and optional session dictionary persistence are new design choices. Tests do not establish live App36 compatibility, RTL CSS correctness, or production CacheManager behaviour. Verify all before deployment.
