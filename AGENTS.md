# Kórar.is user guide

User-facing documentation for the Kórar.is web app, built on Mintlify. We also use it as our own reference for UX stability and for marketing material, so accuracy comes first.

This repository is public. Never add personal data, copyrighted scores, admin-only information or anything about servers.

## Facts

- Every claim must be true of the app's code today. Check the component, the server route and the locale files (`client/src/locales/{is,en}/translation.json`) before you write it. If you can't confirm something, leave it out.
- `docs/features.md` in the app's repository says what exists. It is a checklist, not a source of wording or limits.
- Describe the web app only. Leave out planned features, the phone app, the platform admin dashboard and technical internals.

## Page format

Each task page follows this order:

1. Frontmatter: `title` (up to 60 characters), `sidebarTitle` (1 to 4 words), `description` (one sentence, up to 160 characters), `keywords` (include the Icelandic terms).
2. Three lines:
   ```
   **Who:** who can do this.<br />
   **Starts at:** where in the app.<br />
   **Ends with:** the result.
   ```
3. One `##` section per task, with `<Steps>` when the order matters.
4. `## Good to know` with rules and limits, as a short list.

Link to related pages where the reader needs them, not in a list at the end.

## Style

- Use "select" for buttons and links by name. Use "tap", "press" or "swipe" only for gestures on a touch screen and for keys.
- Second person, active voice, one idea per sentence. Simple words. No marketing language, no em dashes, no emoji.
- Sentence case for titles and headings.
- Labels from the app: Icelandic in bold first, English in brackets. For example **Næsta æfing** (Next rehearsal). Copy both exactly from the locale files. After the first use on a page, use the Icelandic label alone.
- Quote a message from the app only when the reader needs to recognise it.
- Links are root-relative with no extension: `/music/listen`.
- Don't add screenshots unless asked. They are made separately, with made-up data.

## Terminology

| Use | For |
| --- | --- |
| Kórar.is | the product |
| admin, moderator, member | the three choir roles |
| "admins and moderators" | people who manage a choir (never "managers") |
| voice part | rödd |
| score | nótur, one piece's PDF |
| piece | verk |
| learning track | æfingarskrá |
| setlist | lagalisti |
| forum | Spjall, a choir's own threads |
| open discussions | Umræður, the site-wide threads |
| public choir, hidden choir | the two visibility settings |

## Icelandic pages

The Icelandic guide is in `is/`, with the same file names as the English pages. Change both languages in the same commit.

- Keep the same headings, steps, tables and lists in the same order in both languages.
- Links go to `/is/...`. Images are shared.
- Write labels from the app in bold, in Icelandic only, exactly as in the locale file. Never inflect a label: write "undir **Hópar**", not an inflected form.
- Second person singular, imperative: "Veldu", "Opnaðu". Avoid wording that assumes the reader's gender.
- The top three lines are **Fyrir hverja:**, **Hvar:** and **Útkoma:**. "Good to know" is "Gott að vita".
- Use admin (never stjórnandi, which means conductor), félagi, ritstjóri, æfingarskrá, nótur, verk, lagalisti, nótnasafn, spjall (a choir's own) and umræður (site-wide). A public choir or event is opinn, not opinber.
- A tab is "undir flipanum **X**", not "í" or "á".
- The brand is **Kórar.is**, never inflected and never "Korar.is".
- Section links use the Icelandic heading: `#gott-að-vita`.

### Terms

| English | Icelandic |
| --- | --- |
| admin / admins | admin (same in all forms; "admin kórsins"). NEVER stjórnandi (it means conductor) |
| moderator | ritstjóri |
| member | félagi |
| conductor | kórstjóri |
| choir page | síða kórsins |
| visitor | gestur |
| Home (page) | **Heima**; "á Heima" |
| tab | flipi |
| card (Home, event) | spjald |
| strip, bar at bottom | borði |
| menu | valmynd |
| user menu | notendavalmynd |
| toolbar | tækjastika |
| window/dialog | gluggi |
| account | aðgangur |
| sign in / out / up | skrá sig inn / skrá sig út / nýskrá sig |
| username, password | notendanafn, lykilorð |
| first name | eiginnafn (never fornafn) |
| user guide | leiðbeiningar |
| directory | kóraskrá |
| public choir / event | opinn kór / viðburður (not opinber) |
| hidden choir | falinn kór |
| unclaimed page; to claim | óyfirtekin síða; taka yfir |
| application; apply | umsókn; sækja um aðild |
| invite link; invitation | boðshlekkur; boð |
| voice part | rödd |
| set of voice parts | raddskipan |
| group | hópur |
| leave (absence) | leyfi |
| event / rehearsal / concert | viðburður / æfing / tónleikar |
| series (repeated events) | röð |
| answer (RSVP) | svar; svara |
| attendance | mæting |
| roll call | mætingarlisti |
| calendar feed/subscribe | gerast áskrifandi að dagatalinu / áskrift |
| score, sheet music | nótur |
| piece | verk (never lag) |
| library (the choir's) | nótnasafn |
| learning track | æfingarskrá (pl. æfingarskrár). Never "lag" |
| recording | upptaka |
| audio file | hljóðskrá |
| full mix | the label **Allar raddir** |
| setlist | lagalisti |
| category | flokkur |
| programme | efnisskrá |
| markings | merkingar |
| shared layer | sameiginlegar merkingar |
| eraser, pencil | strokleður, blýantur |
| forum (own choir) | spjall |
| open discussions (site-wide) | umræður |
| thread / reply / post | þráður / svar / færsla |
| poll / vote | könnun / svara, greiða atkvæði |
| announcement; pinned | tilkynning; fest |
| album / photo / cover | albúm / mynd / forsíðumynd |
| device | tæki |
| the installed app | appið (Kórar.is á heimaskjánum) |
| the app (= the website in general) | Kórar.is |
| offline, no connection | án nettengingar |
| browser | vafri |
| copy (kept on device) | eintak |
| Google Drive folder | Drive-mappa, mappa í Google Drive |
| sync | samstilla |
| limit | hámark |
| upload / download | hlaða upp / sækja |
| export | flytja út |
| delete / revoke / undo | eyða / afturkalla / afturkalla |
| public album | opinbert albúm (the website says **Gera opinbert**) |
| audio bar | hljóðstika |
| controls (score viewer) | stjórntæki |
| checkbox | gátreitur |
| form | eyðublað (not form) |
| PDF file | PDF-skjal |
| upcoming, ahead | fram undan (two words, except in the label **Tónleikar framundan**) |
| who (several people) | hverjir |
