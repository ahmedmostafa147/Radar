![Radar](docs/banner.jpg)

# Radar: a trade journal for the Egyptian Exchange

[![Tests](https://github.com/ahmedmostafa147/Radar/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/ahmedmostafa147/Radar/actions/workflows/tests.yml)

Radar helps retail traders on the Egyptian Exchange (EGX) keep risk under control. Before a trade it works out the largest position your risk rule allows. After it, it records the result and shows how you are really doing.

**[Open the web app](https://radar-one-phi.vercel.app)** · [Run it](#run-it) · [Architecture](#architecture) · [بالعربي](#العربية)

![The trade calculator on the website: set the capital and risk limit, then a far stop turns the verdict red and a closer stop turns it green](docs/demo.gif)

<sub>The calculator on the live site, with sample numbers. It works without an account.</sub>

It is free, with an Arabic right-to-left interface. There is an Android app built with Flutter and a website built with Next.js, and both read and write the same journal.

Radar is a journaling and risk tool. It gives no investment advice, places no orders and does not connect to any broker.

## What it does

| Screen | What it is for |
|---|---|
| **My trades** (صفقاتي) | Today's decisions, real trades, planned trades, performance, analytics, a watchlist and CSV export |
| **Market** (السوق) | Who bought and who sold in the session: Egyptian, Arab and foreign investors |
| **Stocks** (الأسهم) | Listed stocks with indicative prices |
| **Trade calculator** (حاسبة الصفقة) | Suggested quantity from entry, stop and your risk limit, updated as you type |
| **Goal** (الهدف) | How long a target could take, from your own results or from saving |
| **Settings** (الإعدادات) | Capital, maximum risk per trade and appearance |

**The discipline part.** Any position whose risk goes over your limit is flagged red: in the calculator, in the form while you type, and on the trade itself.

Each trade has a status (planned, open, closed or cancelled), tags, a pre-save checklist, a dated timeline, screenshots, and a 0–100 score for how well it was prepared.

Analytics cover expectancy, profit factor, median R, win and loss streaks, best and worst weekday and month, average holding period, and results per tag.

You can also fill in a trade from a screenshot of a recommendation. That uses Gemini with your own API key, which stays on your device.

**Account and data.** You sign in with email or Google. The journal is stored in your account on Cloud Firestore, so the app and the website show the same trades. Your Gemini key and trade screenshots stay on the phone.

## Run it

```bash
flutter pub get
flutter run                    # on an Android device or emulator
flutter build apk --release    # release build
flutter test
flutter analyze
```

It needs Flutter 3.50.3 / Dart 3.14.3 or newer. The app targets Android only. It is not on Google Play.

The website is in `site/`:

```bash
cd site
npm install
npm run dev                    # http://localhost:3000
```

## What is in the repository

| Path | What it holds |
|---|---|
| `lib/`, `android/`, `test/` | The Flutter app |
| `site/` | The website: landing page, dashboard, legal pages and price API (Next.js). Details in [`site/README.md`](site/README.md), in Arabic |
| `worker/` | Python jobs that fetch investor flows and send web alerts. Details in [`worker/README.md`](worker/README.md), in Arabic |
| `design/`, `tool/` | The shared colour source, and the generators for the theme and the calculation bundle |
| `firestore.rules` | Security rules: only the owner can read or change their trades |

---

## Package pins

| Package | Version | Why |
|---|---|---|
| `flutter_bloc` | `^9.1.1` | Cubits. No codegen. |
| `cloud_firestore` | `^6.7.1` | The only store for the journal. |
| `firebase_auth`, `google_sign_in` | `^6.5.6`, `^7.2.0` | Sign-in with email or Google. |
| `shared_preferences` | `^2.5.5` | Device preferences only: theme, onboarding, the Gemini key. |
| `fl_chart` | `^1.2.0` | Equity curve only. |
| `intl` | `0.20.3` | **Pinned exactly.** It has to match `flutter_localizations` from the SDK: Flutter 3.50 needs 0.20.3 or newer, Flutter 3.44 only accepts 0.20.2. |
| `uuid` | `^4.5.1` | Trade ids. |
| `image_picker` | `^1.2.3` | Screenshot attachments, gallery only. |
| `path_provider` | `^2.1.6` | App documents directory for images and CSV files. |
| `flutter_localizations` | sdk | Mandatory, see "Arabic and RTL" below. |

No codegen, no `build_runner`. `SyncCodec` maps records to and from Firestore by
hand, and the website uses the same shape.

---

## Architecture

Feature-first, with a pure calculation core:

```
lib/
  core/
    calc/          ← all business logic, pure Dart, zero Flutter imports
    state/         ← AccountScopedCubit, context reads, loading/failure views
    preferences/   ← SharedPreferences, for device-only values
    formatters.dart
    theme.dart
  trades/  watchlist/  today/  dashboard/  calculator/  settings/  shell/
  features/        ← auth, market, ai_parser, onboarding, sync
    <feature>/data/   ← one repository per collection, on Firestore
    <feature>/cubit/  ← one cubit over it
```

**`lib/core/calc/` imports no Flutter, no storage, and no intl.** That is a hard
constraint, and it is what makes every formula in the spec a plain unit test
with no widget binding and no async. It is also what lets the layer be
compiled to JavaScript, so the website runs the same Dart code for position
sizing instead of a second copy — see `tool/gen-calc-js.mjs`.
The calculation functions take `capital` and `maxRiskPercent` as explicit
parameters rather than reading them from storage, which is why editing capital
in Settings recomputes every screen with no extra wiring.

State: one `Cubit` per concern, wired in `main()` and pointed at the signed-in
account by the Firebase auth stream. Data comes from Firestore streams, so every
list has a REAL loading state and a real failure state — `TradesBuilder` and
`WatchlistBuilder` unpack them in one place, because "you have no trades" and
"we could not read your trades" must never look the same. `SettingsGate` is a
gate rather than a builder: capital divides into every position size in the
product, so the app waits once for the risk rule instead of letting the class
defaults stand in for a frame and render a confident wrong number.

---

## Two things worth knowing before you change the code

### 1. The risk comparison and the sizing floor both need epsilons — together

The spec's own acceptance fixture (entry 10.00, stop 9.50) is exact in binary,
because `10.00 - 9.50 = 0.5` is a power of two. Real EGX prices are not:

```
entry 1.10, stop 1.00, capital 10,000, risk 1%
  1.10 - 1.00           = 0.10000000000000009   (not 0.1)
  100.0 / that          = 999.9999999999991     (true answer: 1000)
  floor()               → 999                   ← under-sizes by one share
  then at qty 1000:
  riskPct               = 0.010000000000000009
  riskPct > 0.01        → true                  ← false red flag AT the limit
```

The two are coupled. Fixing only the floor makes the suggested quantity land a
few ulps over the limit, so the app would flag the very position it just
recommended. Both live in `lib/core/calc/risk_math.dart` as `kQtyEpsilon` and
`kRiskEpsilon`, and `exceedsRiskLimit()` is the only place a risk ratio may be
compared — never write `riskPct > maxRiskPercent` inline.

Regression tests for this are in `test/risk_math_test.dart`,
`test/trade_metrics_test.dart`, and `test/sizing_result_test.dart`.

### 2. Number formatting deliberately uses locale `'en'`, not `'ar'`

`NumberFormat('#,##0.00', 'ar')` emits Arabic-Indic digits (٦٬٨٠٠٫٠٠) because
intl's `ar` locale sets `ZERO_DIGIT` to ٠. Switching to `'ar_EG'` does **not**
help — CLDR assigns Egypt the `arab` numbering system too. The spec requires
Western digits, and the number-formatting locale is independent of the UI
locale, so every formatter in `lib/core/formatters.dart` is built against `'en'`
and the `ج.م` suffix is appended as a literal. `formatters_test.dart` asserts
that no output contains a codepoint in `U+0660..U+0669`.

Date formatting avoids `DateFormat` entirely: with an explicit locale it
requires `initializeDateFormatting()` to have been awaited, and without one it
follows `Intl.defaultLocale`. The pattern is purely numeric, so it is built by
hand.

### Arabic and RTL

`flutter_localizations` is not optional. Without `GlobalMaterialLocalizations`,
the first dialog, date picker, or `Dismissible` throws "No MaterialLocalizations
found", and `GlobalWidgetsLocalizations` is what actually establishes
`TextDirection.rtl` app-wide. There are no ARB files and no `gen_l10n` — the app
is single-locale, so Arabic strings are inline literals.

Numeric text is rendered LTR inside the RTL layout (`NumericText`), otherwise a
minus sign lands on the visually wrong end of the number. Numeric input fields
set `textDirection: ltr` for the same reason, and `parseNumber`/`parseInteger`
accept Arabic-Indic digits, which `double.parse` would reject.

---

## Deviations from the spec

Both were agreed before implementation:

1. **Breakeven is a fourth result state, «تعادل».** The spec's literal
   `result = pnl > 0 ? win : loss` classifies a scratch trade (exit exactly at
   entry) as a loss, which drags down the win rate and pollutes the
   average-loss figure with a zero. Breakeven trades count as closed and stay in
   the win-rate denominator, but are excluded from both averages. The §9
   acceptance fixture is unaffected.

2. **Historical capital is not stored per trade.** Editing capital in Settings
   retroactively changes old trades' risk %. This matches the spec's data model.
   The headline metric, R multiple, is capital-free (`pnl / riskEGP`), so it
   stays meaningful regardless.

Other engineering calls made where the spec was silent are documented at their
definition sites: `avgLossEgp` is signed (negative); `averageR` excludes
zero-risk trades from both numerator and denominator; sort ties break on `id`
because `List.sort` is not stable and date-only values collide constantly;
`exitPrice` and `exitDate` are enforced as both-or-neither.

---

## Out of scope

No broker import, short selling, multiple portfolios or multi-currency. Prices are indicative: open positions are measured against the last close, and the UI says «آخر إغلاق» (last close) rather than «السعر الحالي» (current price) for that reason.

---

<div dir="rtl">

## العربية

رادار دفتر صفقات مجاني للبورصة المصرية. قبل الصفقة بيحسبلك أقصى كمية أسهم مسموحة حسب قاعدة المخاطرة بتاعتك، وبعدها بيسجّل النتيجة ويوريك أداءك الحقيقي.

- **تطبيق أندرويد وموقع** بنفس الدفتر. [افتح الموقع](https://radar-one-phi.vercel.app).
- **الدخول** بالإيميل أو بحساب جوجل، وصفقاتك محفوظة في حسابك.
- **تنبيه أحمر** لأي صفقة مخاطرتها أعلى من الحد اللي إنت حاطّه.
- **تحليل الأداء**، وقائمة مراقبة، وتخطيط للصفقات، وهدف، وتصدير CSV.
- **قراءة توصية من صورة** بـ Gemini، بمفتاحك إنت، والمفتاح بيفضل على جهازك.

رادار أداة تسجيل وحساب مخاطرة. مش بيقدّم نصايح استثمارية، ومش بينفّذ بيع أو شراء، ومش متصل بأي وسيط.

</div>
