How login stores and serves an organization's public profile in more than one language. For tools that show organization data (Portal today, others later).

> Status: living document. Sections marked **TBD** are not decided yet.

## 1. Key ideas

- Login is the single source of truth for organization data. Other tools read it; they don't copy or store it.
- Every organization has a **base language**. Other languages are **translations** of the base.
- Only some fields are translatable. The rest are the same in every language.

## 2. Fields

| Field | Translatable | Notes |
|---|---|---|
| `name` | No | Identity. Changing it needs admin approval. |
| `slug` | No | Built from the name. Used in URLs. |
| `tagline` | Yes | Max 120 characters. |
| `description` | Yes | Markdown. |
| `video_url` | Yes | YouTube only, stored as `https://www.youtube.com/watch?v=ID`. |
| `website`, `contact_email` | No | |
| logo (`avatar_url`), `banner_url` | No | Relative URLs, resolve against the login API host. |

New translatable fields: **TBD** (process to add one).

## 3. Languages

- Codes: ISO 639-1, two letters (e.g. `en`, `es`, `pt`, `ne`). All codes are allowed except `sw`. Regional variants (`pt-BR`): **TBD**.
- Base language is automatic:
  - English, if it has content.
  - Otherwise, the first language with content.
- English is always listed in the editor, even when empty.
- When English gets content, it becomes the base and the previous base becomes a translation.

## 4. Visibility

An organization is public when it is approved by an admin **and** it is not marked as "Draft (private)". New organizations are public by default (but still need approval).

## 5. Reading the data (API)

`GET /api/public/org/{slug}?locale=xx` (no auth)

- Translatable fields come in `locale` when the org has it. Otherwise each field falls back to the base language, field by field.
- Extra fields in the response:
  - `default_locale`: the base language.
  - `field_locales`: the language each translatable field actually came in.
  - `available_locales`: the base first, then every translation.
  - `id`: internal id, to join with data in other tools (e.g. Portal plans).
- `404` if the org doesn't exist, isn't approved or isn't public.

## 6. URLs

| Where | URL |
|---|---|
| Login (manage) | `/app/org/{slug}` |
| Portal (public) | `/{ui-locale}/org/{slug}?lang=xx` |

- In Portal, the interface language (`/{ui-locale}/`) and the content language (`?lang=`) are independent. `?lang=` makes the link shareable in a specific language.
- Without `?lang=`: the interface language if the org has it, otherwise the base.
- Renaming an org changes its slug. Old links stop working; there are no redirects.

## 7. Guidance for other tools

- Read live from the API; don't cache for long (Portal doesn't cache at all).
- Use `field_locales` to set the `lang` attribute on each field and to show a "not available in your language" note.
- **TBD**: recommended language picker, how to link back to the org page.


## Changelog

- 2026-10-27: first version.