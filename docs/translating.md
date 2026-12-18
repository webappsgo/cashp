# Translation Guide

This guide describes the locale catalog workflow for translators and
reviewers. The catalogs are embedded in the Go package at
`src/common/i18n/locales/`.

## Current status

The package embeds eight locale catalogs. English, Spanish, French, Arabic,
German, and Italian are the required minimum; Japanese and Chinese are
additional complete catalogs. The registry is the source for each locale's
code, English name, native name, direction, and required CLDR plural
categories. The table below mirrors that registry and must be updated whenever
a locale is added or retired.

| Code | Language | Native name | Direction | Required plural categories |
|---|---|---|---|---|
| `en` | English | English | `ltr` | `one`, `other` |
| `es` | Spanish | Español | `ltr` | `one`, `other` |
| `fr` | French | Français | `ltr` | `one`, `other` (`0` is `one`) |
| `ar` | Arabic | العربية | `rtl` | `zero`, `one`, `two`, `few`, `many`, `other` |
| `de` | German | Deutsch | `ltr` | `one`, `other` |
| `it` | Italian | Italiano | `ltr` | `one`, `many`, `other` (`many` only for round multiples of 1,000,000) |
| `ja` | Japanese | 日本語 | `ltr` | `other` |
| `zh` | Chinese | 中文 | `ltr` | `other` |

Loading the embedded catalogs checks that the registry and locale files have
the same languages and that catalog metadata and plural forms match the
registry. The runtime default language list and language selector are derived
from that registry.

The package provides catalog lookup and fallback, request language
negotiation, formatting, plural handling, accessibility helpers, and template
functions. The HTTP server resolves `?lang=`, the language cookie, and
`Accept-Language`, and pages emit the selected `lang` and `dir` metadata. The
server, `cashp-cli`, and `cashp-agent` use the shared catalogs for human-readable
output. Every such string must have a translation key; when a new string is
added, add its English key and translations to every supported locale in the
same change. The locale foundation does not translate application strings
automatically, so add catalog lookups at each user-facing output site.

No individual translator names are recorded in the current locale metadata.
The repository therefore credits zero named translators across eight locale
files; names must not be guessed or assigned to an automated system. A
translator who chooses to be credited may add their name or handle to that
locale's `meta.translators`; the maintainer updates this page when merging the
change.

## Editing a catalog

English (`en.json`) is the source catalog; translators do not edit it. A locale
file is UTF-8 JSON with the same nested key structure and key order. Keep keys
unchanged and translate values only. Preserve the metadata fields `language`,
`name`, `native_name`, `direction`, and `version`; `direction` is `ltr` or `rtl`.

Keep every named interpolation token exactly as written, including braces.
For example, `{count}`, `{total}`, and `{datetime}` must remain unchanged,
although their position in the translated sentence may move. Translate whole
sentences rather than joining fragments. For plural messages, provide every
category required by the locale's CLDR rule, including `other`.

Use one consistent register and a neutral tone. Keep product names, protocol
names, code, file names, configuration keys, URLs, and literal values such as
`dark` and `auto` unchanged. Follow each language's punctuation, spacing,
quotation, and numeral conventions.

The only untranslated application content is product and brand names, protocol
and technology names, code, file names, configuration keys, URLs, and literal
values users enter. The following fixed English content is also intentional:

- `llms.txt` headings, instructions, and route summaries stay English; only
  resolved branding strings follow the request language.
- The DB-IP attribution link text keeps the wording required by its license.
- The last-resort error page stays English because it is used when templates or
  translation lookup have failed.
- The service worker's first-use offline fallback uses its English
  `DEFAULT_STRINGS` page until a translated page stores offline strings. The
  first translated page replaces it.

Do not add other exceptions. Translate headings and labels surrounding fixed
attribution text.

## Translation style and review

AI-assisted translation is expected. Draft translations for every language
where reliable, natural wording is possible; do not hold a language for native
speaker review. If a language is too unfamiliar to translate reliably, leave
that language for a human translator instead of guessing. Human corrections
take precedence in later updates. Do not add AI attribution to locale files,
documentation, or translator credits.

Translate complete phrases, not fragments. Keep each `{name}` placeholder
identical to English, including its braces, and include all required plural
categories for that locale. A plural message counts as one message key;
languages provide their own CLDR categories. An explicit `zero` category may
be added for any language. `{count}` may be omitted in any plural category,
but every other placeholder must appear in every category.

Follow language-specific typography. In French, use a non-breaking space
before `:`, `;`, `!`, and `?`; locale-aware numeric separators and digits come
from `golang.org/x/text`, not hand-edited translation text.

Review each translated page at 320, 768, and 1280 pixels for clipping, awkward
wrapping, or overflow; check right-to-left layouts mirrored. If a script may
not be covered by the system font stack, update the `--font-sans` stack and
verify that long unspaced text wraps with `overflow-wrap: anywhere`.

## Adding a language

To update an existing language, submit one locale file (`{lang}.json`) with
the corrected translations. For a new language, include its locale file and
the corresponding registry and configuration entries. A translator may add
their name or handle to `meta.translators` only when they want to be credited;
the maintainer updates the README and this guide when merging.

1. Copy `src/common/i18n/locales/en.json` to a lowercase BCP 47 filename such
   as `pt.json` or `pt-br.json`.
2. Translate every value and fill the locale metadata. Add one entry to
   `src/common/i18n/registry.go` with the language code, English name, native
   name, direction, and required CLDR plural categories. Keep the registry,
   embedded catalog files, and `i18n.available_languages` defaults in
   sync; runtime loading rejects differences. Runtime UI integration also needs
   to pass the bundle's functions to the relevant templates and resolve a locale
   for each request or command.
3. Keep the translation key set, interpolation tokens, and required plural
   categories identical to the English catalog.
4. Run `make test`; catalog tests check language registry parity, message-key
   parity, named tokens, plural rules, and that translations are not unchanged
   English copies. A source scanner also checks static translation calls in Go,
   Rust, JavaScript, HTML, and Go templates against `en.json`.
5. Review the translated UI at 320, 768, and 1280 pixels after locale
   rendering is wired through the pages. Check right-to-left layouts in their
   mirrored direction.
6. Update the locale count and translator credits in this file and the README
   language list when that list is added.

## Review and credits

Reviewers should verify meaning, placeholders, plural categories, glossary
terms, and layout. A native speaker review is welcome. Human corrections take
precedence over earlier translations; no translator should be credited
without their consent. Contributors may add their chosen name or handle to
`meta.translators`; the maintainer updates this page and the README credits at
merge.

## Glossary

| English term | Translation guidance |
|---|---|
| account | Use the term for a user account; do not confuse it with an organization. |
| API token | Keep the technical meaning distinct from a session cookie. |
| organization | Use the product's group/team term; do not imply a legal corporation unless the text says so. |
| owner | In organization contexts, the member with full organization control; distinguish this from a system administrator. |
| paste | Use the action of inserting copied text, not adhesive. |
| rotate | Use the security meaning of replacing a key or credential. |
| revoke | Use the action of invalidating a credential or permission. |
| tenant | Use the software-isolation meaning; do not translate as a physical tenant. |

Add project-specific recurring terms here before translating new interface
areas, and reuse the agreed term in every catalog.
