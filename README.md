# brainbee

This is the code for the website of the Belgian Brain Bee, the Belgian node of the International Brain Bee competition! It is built with [Hugo](https://gohugo.io/) and deployed automatically to GitHub Pages on every push to `main`.

```bash
hugo server        # preview locally on http://localhost:1313
```

## How the site is organised

Every year's Brain Bee takes place somewhere else, with its own date, sponsors, judges and winners. All of that lives in **one file per edition**:

```
content/competition/_index.md          ← general info: format, study resources, rules (same every year)
content/competition/2026/index.md      ← everything about the 2026 edition → /competition/2026/
content/competition/2027/index.md      ← everything about the 2027 edition → /competition/2027/
```

The **Competition** menu item gets a dropdown automatically: "General information" plus one entry per edition, newest first.

The **current edition** is the one with the highest year. The general pages use it automatically:

| Page | What it shows from the current edition |
|---|---|
| Home | "Next edition" banner (date + venue) while the event is upcoming |
| Registration | registration status box, form link, recommendation templates, important dates |
| Sponsors | sponsors of the current edition, or a call for sponsors + the sponsors of the previous edition |
| FAQ | date and location |

Each edition page shows that year's date, venue, programme, registration, prizes, jury, sponsors, results and photos. The general Competition page shows a card per edition. Everything that stays the same every year (competition format, rules, study resources, FAQ, about, contact) is plain text in `content/`.

To pin a specific edition as current (for example while you're preparing the next one), set `currentEdition = 2027` in `hugo.toml`.

## Yearly checklist

1. **Create the new edition:** `hugo new content competition/2028/index.md`. This creates a template with every field. Set `eventDate` right away.
2. **Write a news item:** `hugo new content news/2028-save-the-date.md`. Set `edition: 2028` and `draft: false`.
3. As soon as information is known, fill in the edition file: venue, schedule, prizes, judges, sponsors, important dates. Empty fields are hidden or shown as "to be announced".
4. **Registration:** put the recommendation templates in `static/2028/`, then set `registration.status` to `open` along with `formURL`, `deadline`, `recommendationPDF` and `recommendationDOCX`. Change the status to `waitlist` or `closed` when needed.
5. **After the competition:** add the `winners` and `photos` (images go in `static/images/editions/2028/`) and write a news item about the results (`highlight: true` puts it on the home page with the edition's photos).
6. Update the organising committee on the Organisation page if it changed.

## Edition fields

See `content/competition/2026/index.md` for a fully filled-in example.

| Field | Description |
|---|---|
| `year` | The edition year (also the folder name). |
| `edition` | Ordinal, e.g. `"2nd"`. |
| `date` | Publish date of the page. Keep this in the past, or Hugo will not build the page. |
| `eventDate` | The competition day (`2027-03-24`). Decides "Upcoming" vs "Past edition". |
| `summary`, `image` | Shown on the edition card on the Competition page. |
| `venue` | `name`, `city`, `address`, `rooms`, `mapURL`, `directions` (markdown). Empty `name` → "location to be announced". |
| `capacity` | Maximum number of students. |
| `schedule` | List of `time` + `activity`; `scheduleNote` is shown below it. |
| `importantDates` | List of `milestone` + `date` + `details`. |
| `registration` | `status` (`soon`, `open`, `waitlist`, `closed`), `formURL`, `deadline`, `recommendationPDF`, `recommendationDOCX`, `notes`. |
| `prizes` | Markdown text. |
| `judges` | List of `name`, `image`, `bio`, `url`. Judge photos go in `static/images/judges/`. |
| `sponsors` | List of tiers (`tier`, `symbol`, `color`, `logos`). Each logo has `name`, `logo`, `url` and an optional `size` (`large`/`xlarge`). Logos go in `static/images/sponsors/`. |
| `winners` | List of `rank`, `name`, `image`. Rank 1 is shown as champion. |
| `photos` | List of `src` + `alt` for the photo carousel. |

## Shortcodes for use in pages and news items

```
{{< edition show="judges" >}}                 a block of the current edition
{{< edition show="winners" year="2026" >}}    a block of a specific edition
{{< edition show="judges" title="" >}}        without heading
{{< edition show="judges" fallback="Announced soon!" >}}
    show = schedule | venue | dates | prizes | judges | sponsors | winners | photos | registration

{{< edition-info "date" >}}                   inline text: year | date | venue | city | edition | capacity | deadline | link
{{< edition-info "venue" "2026" >}}           … of a specific edition
{{< editions >}}                              cards for all editions (with champions)
{{< carousel />}}                             photos of the page, or of its edition
{{< toggle question="…" >}}…{{< /toggle >}}   collapsible FAQ item
```

## Other settings

`hugo.toml` holds the menu, the contact `email`, the home page texts, and the footer logos and text (`footerLogos`, `footerText`).

## Images

| Folder | Contents |
|---|---|
| `static/images/sponsors/` | sponsor & partner logos |
| `static/images/judges/` | judge portraits (reusable across editions) |
| `static/images/editions/<year>/` | winners & photos of an edition |
| `static/images/news/` | images used in news items |
| `static/<year>/` | downloadable files of an edition (e.g. recommendation templates) |
