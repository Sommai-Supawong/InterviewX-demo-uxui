# InterviewX demo

Open `index.html` directly in a browser. HTML, CSS, JavaScript, Inter and Noto Sans Thai WOFF2 subsets are embedded; no server or network is required. Font copyright notices, source URLs and SIL OFL 1.1 licenses are included in the HTML comment beside the styles.

The first visit uses Thai. The header and confirmation dialogs offer Thai / English. Language, theme, profile, history and draft data use the existing `ix-demo-v1` storage key. If storage fails, the current tab remains usable. Legacy questions are treated as English; newly submitted answers retain the language of the question shown when submitted. Answers are never translated. Scores and feedback remain demo examples.

Category indices 0–3 and page identifiers remain stable. New dates use ISO timestamps; display uses the selected locale, Gregorian years and Arabic digits. History searches match English category names, Thai aliases and descriptions. Unparseable legacy dates are displayed unchanged.

## Browser regression checks

No test runner existed in the original repository. The added Selenium regression script uses Chrome and disposable browser data:

```sh
python -m pip install selenium
python tests/localization.py
```

Verified in headless Chrome: Thai default and invalid locale fallback; persistence on reload; legacy draft/history migration; exact preservation of typed answers and unsaved names; English/Thai history search and category filtering; dialog translation and keyboard focus; two-question flow, review, editing, submission and result; language changes while preparing/analyzing, including an open exit dialog; no duplicate results; safe HTML escaping; blocked storage reads/writes; offline reload and embedded font loading; no severe browser console errors. Checked horizontal page overflow for all eight pages in both languages and themes at 375, 820 and 1366 CSS pixels (96 combinations).

Screenshots supplement the automated geometry checks. These checks do not replace a full visual review on physical devices or testing with screen readers and multiple browser engines. Thai line breaking can vary by browser/OS. Offline checks emulate network disconnection in Chrome.

## English terms retained in Thai

- InterviewX: product name.
- Software Engineering, Marketing, Business & Management, General Interview: established category names; Thai descriptions and search aliases explain each field.
- AI, Figma, Front-end, STAR: recognizable technology/product names and the interview response framework.
- English: native language name in the language selector.
