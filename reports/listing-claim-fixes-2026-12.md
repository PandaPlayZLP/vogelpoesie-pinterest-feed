# Listing claim fixes, paste list, 2026-12

**DRAFT. Nothing in this file has been applied.** No Etsy edits were made. This is the second paste list, in the format of `reports/listing-seo-drafts-2026-11-25.md`, for the false claims on listings outside the 15 SEO drafts.

## Read this first: the feed changed on 2026-12-08

The brief for this list was written against the feed as it stood on 2026-11-25. On 2026-12-08 the daily regeneration (commit `f293da4`, nearly every row changed) pulled a rewritten set of live descriptions into `feed.tsv`. Every wording in this file was taken from `feed.tsv` on `origin/main` (commit `0db7158`, 2026-12-09), and it no longer matches the brief in two places:

- **The hoodies (all four, including 4456776688) no longer open with `100% Bio-Baumwolle` and no longer list 85% / 15%.** Opening and spec list now both say `100 % Baumwolle (aus kontrolliert biologischem Anbau)`, with `350 g/m²` and `Stanley/Stella Cruiser 2.0`. The 85% / 15% and `320 g/m²` text exists only in older feed commits. The two texts disagree about what the garment is made of, and the feed cannot say which one is true. That needs one check by Tino (section 1).
- **The mug descriptions now quote the verse in their first line** (right after the first sentence), where the 2026-11-25 problem list said they were silent about it. They still do not say that the verse is *printed on the mug*. The photos confirm that it is (section 2).

| Claim from the problem list | Status on 2026-12-10 | Action |
|---|---|---|
| `100% Bio-Baumwolle` against 85% / 15% on the hoodies | Text is now self-consistent (100 % in both places), but it contradicts the old spec. **Which one is true is unverified.** | Tino checks the Cruiser 2.0 composition at Shirtigo, then pastes the matching block in section 1 |
| `mit Spruch` mugs say nothing about a verse | Verse is quoted in the first line. **Verse is printed on all 9 mugs** (photos checked). | Optional clearer first line for 7 mugs (section 2) and two corrected draft lines (section 3) |
| Stieglitz bag `Jutebeutel` against cotton | Retitled `Stoffbeutel` in the 2026-12-08 stats. The listing is **missing from `feed.tsv`**, so its description could not be checked here. | Out of scope here, see section 5 |
| Zaunkönig T-shirt `Kleinster Vogel Europas` | Title still live and unchanged. Fixed by draft 15 of the SEO drafts, no extra text needed. | Paste draft 15 |

**Warning for the 15 SEO drafts: do not paste draft 3 (Eisvogel Hoodie 4456776688) as written.** Its description line says `85% Bio-Baumwolle, 15% recyceltes Polyester, 320 g/m² mit weichem Innenfleece` (conflicts with the live text, see section 1) and `kraftvollem Linolschnitt-Motiv`, but the listing photos show a botanical illustration, not a linocut (section 4). Drafts 7 and 12 need the line corrections in section 3. The drafts were not redone here.

## Method and limits

- **Feed text has its line breaks removed.** `clean_text` in `scripts/pinterest_feed.py` collapses all whitespace (including line breaks and bullets) into single spaces. The `Old text` blocks below are therefore the feed's one-line version. On Etsy the same text is probably split over several lines, so search for the first words and replace the whole first sentence or paragraph, instead of searching for the joined string.
- **Etsy image API not called from here.** `GET /v3/application/listings/{id}/images` could not be tried with the read-only key. There are no `ETSY_*` variables on this machine, and the key exists only as a GitHub Actions secret that cannot be read back (`gh secret list` shows one secret, `ETSY_API_KEY`, dated 2026-10-28; `etsy_auth.py` also accepts `keystring:shared_secret` inside that one value). The answer to "does the key reach image data" is still yes: the daily build (`scripts/pinterest_feed.py`) calls `GET /listings/batch` with `includes=Images` using the same key and writes the image URLs into `feed.tsv`. That is a different endpoint from `/listings/{id}/images`, which was not tried.
- **Photos instead.** `feed.tsv` already carries the public `image_link` / `additional_image_link` URLs of every listing (they come from the same Etsy images). The first image of each of the nine mugs was opened and read. The verse is visible on the mug in all nine.
- **Hoodie photos** (first two images of 4456765739 and 4456776688) were read for the motif style only.
- No live Etsy pages were read. "Live" in this file means "as of the 2026-12-09 feed".

## 1. Four hoodies: Eisvogel Aquarell, Rotkehlchen, Kranich, and Eisvogel Linolschnitt (instead of draft 3's description line)

**Tino: one check first.** Open the Shirtigo product page (or the garment label of a sample) for **Stanley/Stella Cruiser 2.0** and read the composition.

- If it is **100 % organic cotton**: the live text is already correct. Paste nothing. Also remove `320 g/m²` / `Innenfleece` anywhere else it survives.
- If it is **85 % organic cotton / 15 % recycled polyester**: paste block B below for each hoodie. The wording of `85 % Bio-Baumwolle, 15 % recyceltes Polyester` is the wording of the earlier feed (commit `2a596bd`, 2026-12-08, the last feed before the rewrite, spec line `Material: 85% Bio-Baumwolle, 15% recyceltes Polyester`), spaced like the current text.
- **Weight and fleece:** the old text said `320 g/m², schwer und warm, weiches Innenfleece`, the current text says `350 g/m²` and names the textile `Stanley/Stella Cruiser 2.0`. Both cannot be true. The blocks below leave the `Gewicht` line alone; set it from the same Shirtigo page.
- The fourth block, Eisvogel Linolschnitt 4456776688, is in draft 3 of the SEO drafts as well. Use the block here **instead of** draft 3's description line, which must not be pasted (see the warning at the top). Its motif style needs the separate decision in section 4.
- The brief asked for the corrected opening "from the spec-list figures". The spec-list figures are 100 % today and were 85/15 before 2026-12-08, which is why block B is conditional and nothing here is invented.

### Eisvogel Hoodie Aquarell Bio-Baumwolle · [4456765739](https://www.etsy.com/listing/4456765739)

**Block A (live text today, correct only if Cruiser 2.0 is 100 % organic cotton): paste nothing.**

**Block B (only if Cruiser 2.0 is 85 % / 15 %). Field: description, first sentence.**

Old text:

> Hoodie mit einem Eisvogel im Linolschnitt-Stil, 100 % Baumwolle (aus kontrolliert biologischem Anbau), in Deutschland bedruckt.

New text:

> Hoodie mit einem Eisvogel im Linolschnitt-Stil, 85 % Bio-Baumwolle, 15 % recyceltes Polyester, in Deutschland bedruckt.

Field: description, spec line `Material`.

Old text:

> Material: 100 % Baumwolle (aus kontrolliert biologischem Anbau)

New text:

> Material: 85 % Bio-Baumwolle, 15 % recyceltes Polyester

Earlier feed text, for reference (commit `2a596bd`): opening `100% Bio-Baumwolle`, spec `85% Bio-Baumwolle, 15% recyceltes Polyester`.

### Rotkehlchen Hoodie Aquarell Bio-Baumwolle · [4456776174](https://www.etsy.com/listing/4456776174)

**Block A (live text today, correct only if Cruiser 2.0 is 100 % organic cotton): paste nothing.**

**Block B (only if Cruiser 2.0 is 85 % / 15 %). Field: description, first sentence.**

Old text:

> Hoodie mit einem Rotkehlchen im Aquarell-Stil, 100 % Baumwolle (aus kontrolliert biologischem Anbau), in Deutschland bedruckt.

New text:

> Hoodie mit einem Rotkehlchen im Aquarell-Stil, 85 % Bio-Baumwolle, 15 % recyceltes Polyester, in Deutschland bedruckt.

Field: description, spec line `Material`.

Old text:

> Material: 100 % Baumwolle (aus kontrolliert biologischem Anbau)

New text:

> Material: 85 % Bio-Baumwolle, 15 % recyceltes Polyester

Earlier feed text, for reference (commit `2a596bd`): opening `100% Bio-Baumwolle`, spec `85% Bio-Baumwolle, 15% recyceltes Polyester`.

### Kranich Hoodie Linolschnitt Bio-Baumwolle · [4456775454](https://www.etsy.com/listing/4456775454)

**Block A (live text today, correct only if Cruiser 2.0 is 100 % organic cotton): paste nothing.**

**Block B (only if Cruiser 2.0 is 85 % / 15 %). Field: description, first sentence.**

Old text:

> Hoodie mit einem Kranich im Linolschnitt-Stil, 100 % Baumwolle (aus kontrolliert biologischem Anbau), in Deutschland bedruckt.

New text:

> Hoodie mit einem Kranich im Linolschnitt-Stil, 85 % Bio-Baumwolle, 15 % recyceltes Polyester, in Deutschland bedruckt.

Field: description, spec line `Material`.

Old text:

> Material: 100 % Baumwolle (aus kontrolliert biologischem Anbau)

New text:

> Material: 85 % Bio-Baumwolle, 15 % recyceltes Polyester

Earlier feed text, for reference (commit `2a596bd`): opening `100% Bio-Baumwolle`, spec `85% Bio-Baumwolle, 15% recyceltes Polyester`.

### Eisvogel Hoodie Linolschnitt Bio-Baumwolle · [4456776688](https://www.etsy.com/listing/4456776688)

**Block A (live text today, correct only if Cruiser 2.0 is 100 % organic cotton): paste nothing.**

**Block B (only if Cruiser 2.0 is 85 % / 15 %). Field: description, first sentence.**

Old text:

> Hoodie mit einem Eisvogel im Linolschnitt-Stil, 100 % Baumwolle (aus kontrolliert biologischem Anbau), in Deutschland bedruckt.

New text:

> Hoodie mit einem Eisvogel im Linolschnitt-Stil, 85 % Bio-Baumwolle, 15 % recyceltes Polyester, in Deutschland bedruckt.

Field: description, spec line `Material`.

Old text:

> Material: 100 % Baumwolle (aus kontrolliert biologischem Anbau)

New text:

> Material: 85 % Bio-Baumwolle, 15 % recyceltes Polyester

Earlier feed text, for reference (commit `2a596bd`): opening `100% Bio-Baumwolle`, spec `85% Bio-Baumwolle, 15% recyceltes Polyester`.

## 2. Seven `mit Spruch` mugs outside the 15

The verse is **printed on the mug in the main listing photo of all seven** (verse text in the photo matches the verse in the feed word for word). Verdict for every one: **keep `mit Spruch` in the title.**

The current first line already quotes the verse, so the bet's claim ("says nothing about a verse") no longer holds as such. What the line still does not say is that the verse is printed on the mug. The new text below adds that as one short sentence and changes nothing else. It is an optional improvement, not a correction of a false claim: if Tino is short on time, these seven can wait behind the hoodie check. Field for all: description, first line (the text before `- Material:`).

### Eichelhäher Tasse mit Spruch · [4493994473](https://www.etsy.com/listing/4493994473)

Photo: verse visible on the mug (`„Er vergräbt die Eicheln, und aus dem Vergessen wächst der Wald.“`). Title: keep `mit Spruch`.

Old text:

> Keramiktasse mit einem Eichelhäher im Aquarell-Stil, 330 ml, in Deutschland bedruckt. „Er vergräbt die Eicheln, und aus dem Vergessen wächst der Wald.“

New text:

> Keramiktasse mit einem Eichelhäher im Aquarell-Stil, 330 ml, in Deutschland bedruckt. Auf die Tasse ist der Vers „Er vergräbt die Eicheln, und aus dem Vergessen wächst der Wald.“ gedruckt.

### Kranich Tasse mit Spruch · [4493994277](https://www.etsy.com/listing/4493994277)

Photo: verse visible on the mug (`„Ihr Ruf trägt Herbst und Sehnsucht durch den Morgen.“`). Title: keep `mit Spruch`.

Old text:

> Keramiktasse mit einem Kranich im Aquarell-Stil, 330 ml, in Deutschland bedruckt. „Ihr Ruf trägt Herbst und Sehnsucht durch den Morgen.“

New text:

> Keramiktasse mit einem Kranich im Aquarell-Stil, 330 ml, in Deutschland bedruckt. Auf die Tasse ist der Vers „Ihr Ruf trägt Herbst und Sehnsucht durch den Morgen.“ gedruckt.

### Stieglitz Tasse mit Spruch · [4493994155](https://www.etsy.com/listing/4493994155)

Photo: verse visible on the mug (`„Wo die Distel blüht, singt die Welt in Farbe.“`). Title: keep `mit Spruch`.

Old text:

> Keramiktasse mit einem Stieglitz im Aquarell-Stil, 330 ml, in Deutschland bedruckt. „Wo die Distel blüht, singt die Welt in Farbe.“

New text:

> Keramiktasse mit einem Stieglitz im Aquarell-Stil, 330 ml, in Deutschland bedruckt. Auf die Tasse ist der Vers „Wo die Distel blüht, singt die Welt in Farbe.“ gedruckt.

### Nachtigall Tasse mit Spruch · [4493994241](https://www.etsy.com/listing/4493994241)

Photo: verse visible on the mug (`„Sie singt dem Dunkel, was das Herz nicht sagen kann.“`). Title: keep `mit Spruch`.

Old text:

> Keramiktasse mit einer Nachtigall im Aquarell-Stil, 330 ml, in Deutschland bedruckt. „Sie singt dem Dunkel, was das Herz nicht sagen kann.“

New text:

> Keramiktasse mit einer Nachtigall im Aquarell-Stil, 330 ml, in Deutschland bedruckt. Auf die Tasse ist der Vers „Sie singt dem Dunkel, was das Herz nicht sagen kann.“ gedruckt.

### Dompfaff Tasse mit Spruch · [4493994321](https://www.etsy.com/listing/4493994321)

Photo: verse visible on the mug (`„Rot im Weiß, ein stilles Feuer in der Winterstille.“`). Title: keep `mit Spruch`.

Old text:

> Keramiktasse mit einem Dompfaff im Aquarell-Stil, 330 ml, in Deutschland bedruckt. „Rot im Weiß, ein stilles Feuer in der Winterstille.“

New text:

> Keramiktasse mit einem Dompfaff im Aquarell-Stil, 330 ml, in Deutschland bedruckt. Auf die Tasse ist der Vers „Rot im Weiß, ein stilles Feuer in der Winterstille.“ gedruckt.

### Waldkauz Tasse mit Spruch · [4494001374](https://www.etsy.com/listing/4494001374)

Photo: verse visible on the mug (`„Im Dunkel kennt er jeden Ast.“`). Title: keep `mit Spruch`.

Old text:

> Keramiktasse mit einem Waldkauz im Aquarell-Stil, 330 ml, in Deutschland bedruckt. „Im Dunkel kennt er jeden Ast.“

New text:

> Keramiktasse mit einem Waldkauz im Aquarell-Stil, 330 ml, in Deutschland bedruckt. Auf die Tasse ist der Vers „Im Dunkel kennt er jeden Ast.“ gedruckt.

### Schwalbe Tasse mit Spruch · [4493994357](https://www.etsy.com/listing/4493994357)

Photo: verse visible on the mug (`„Sie kehrt wieder, treu wie der Sommer selbst.“`). Title: keep `mit Spruch`.

Old text:

> Keramiktasse mit einer Rauchschwalbe im Aquarell-Stil, 330 ml, in Deutschland bedruckt. „Sie kehrt wieder, treu wie der Sommer selbst.“

New text:

> Keramiktasse mit einer Rauchschwalbe im Aquarell-Stil, 330 ml, in Deutschland bedruckt. Auf die Tasse ist der Vers „Sie kehrt wieder, treu wie der Sommer selbst.“ gedruckt.

## 3. The two Spruch mugs inside the 15 (drafts 7 and 12)

Neither draft opening mentions the verse in its **first line**. Line 2 of each draft quotes the verse but does not say it is printed, so both need a corrected line 1. The photos confirm that the verse is printed on both mugs. The corrected line 1 also drops two phrases that are in the drafts but not in the current feed: `beidseitig bedruckt` (the feed says nothing about printing on both sides, and the first photo shows one side) and `hochweißer Keramik` (the feed says `weiß glänzend`). Line 2 is kept, minus the verse sentence, which now sits in line 1.

### Draft 7: Eisvogel Tasse mit Spruch Aquarell · [4494001018](https://www.etsy.com/listing/4494001018)

Photo: verse visible on the mug. Field: description, first two lines (replaces the two lines of draft 7; title and tags of the draft stay as they are).

Old text (draft 7):

> Eisvogel Tasse im Aquarell-Stil: Sturzflug aus dem Geäst über klarem Wasser, kobaltblauer Rücken, orangerote Brust, beidseitig bedruckt auf hochweißer Keramik (330 ml).
>
> Spülmaschinen- und mikrowellengeeignet, bedruckt in Deutschland, eine Geschenkidee für Vogel- und Naturliebhaber:innen. „Ein Blitz aus Kobalt, dann Stille, der Fluss hält den Atem an.“

New text:

> Eisvogel Tasse im Aquarell-Stil mit dem gedruckten Vers „Ein Blitz aus Kobalt, dann Stille, der Fluss hält den Atem an.“: kobaltblauer Rücken, orangerote Unterseite, weiß glänzende Keramik (330 ml).
>
> Spülmaschinen- und mikrowellengeeignet, bedruckt in Deutschland, eine Geschenkidee für Vogel- und Naturliebhaber:innen.

### Draft 12: Amsel Tasse mit Spruch Aquarell · [4493994193](https://www.etsy.com/listing/4493994193)

Photo: verse visible on the mug. Field: description, first two lines (replaces the two lines of draft 12; title and tags of the draft stay as they are).

Old text (draft 12):

> Amsel Tasse im Aquarell-Stil: tiefschwarzes Männchen mit goldgelbem Augenring, der erste Sänger im Frühlingsgarten, beidseitig bedruckt auf hochweißer Keramik (330 ml).
>
> Spülmaschinen- und mikrowellengeeignet, bedruckt in Deutschland, eine Geschenkidee für Vogelliebhaber:innen. „Sie singt dem Morgen, bevor das Licht die Welt berührt.“

New text:

> Amsel Tasse im Aquarell-Stil mit dem gedruckten Vers „Sie singt dem Morgen, bevor das Licht die Welt berührt.“: tiefschwarzes Männchen mit goldgelbem Augenring, weiß glänzende Keramik (330 ml).
>
> Spülmaschinen- und mikrowellengeeignet, bedruckt in Deutschland, eine Geschenkidee für Vogelliebhaber:innen.

## 4. New findings from searching all of `feed.tsv` again

The search compared every opening against its own spec list (material, percentage, size) for all 36 rows of `feed.tsv`, and, because it turned something up, also opening against title for the motif style.

**Material, percentage and size: no row contradicts its own spec list any more.** All 36 openings agree with their `Material` line (mugs 330 ml, posters A2, shirts and hoodies 100 % Baumwolle aus kontrolliert biologischem Anbau). The only open point is the hoodie composition against the old 85/15 text (section 1).

**Style words: the two Eisvogel hoodies have swapped motifs.** Tino decides which side is right, since the feed cannot tell a wrong text from a wrong photo.

| Listing | Title says | Opening says | Photos show |
|---|---|---|---|
| [4456765739](https://www.etsy.com/listing/4456765739) | `Aquarell` | `Linolschnitt-Stil` | a linocut print (teal and orange kingfisher on a branch between willow leaves) |
| [4456776688](https://www.etsy.com/listing/4456776688) | `Linolschnitt` | `Linolschnitt-Stil` | a botanical illustration (kingfisher with ferns and forget-me-nots, caption `Alcedo atthis`) |

If the photos show what is actually printed, the suggested fixes are:

- **4456765739**, field title. Old: `Eisvogel Hoodie Aquarell Bio-Baumwolle, Vogel Sweater Geschenk, Kingfisher Bird Hoodie`. New: `Eisvogel Hoodie Linolschnitt Bio-Baumwolle, Vogel Sweater Geschenk, Kingfisher Bird Hoodie`. The description opening is already right.
- **4456776688**, field title. Old: `Eisvogel Hoodie Linolschnitt Bio-Baumwolle, Vogel Sweater Geschenk, Kingfisher Bird Hoodie`. New: `Eisvogel Hoodie Botanische Illustration Bio-Baumwolle, Vogel Sweater Geschenk, Kingfisher Bird Hoodie`. Field description, first sentence. Old: `Hoodie mit einem Eisvogel im Linolschnitt-Stil`. New: `Hoodie mit einem Eisvogel im Stil klassischer botanischer Illustration` (the phrase the Eisvogel poster 4456776576 already uses). The same applies to draft 3's `kraftvollem Linolschnitt-Motiv`, and to the title word `Bio-Baumwolle` in both titles if the composition check in section 1 goes the other way.

Without this, two hoodies would carry the same style word in the title while looking completely different.

## 5. Smaller findings, no paste text

- **Stieglitz bag 4456775774** is active in `data/listing_stats.csv` (63 views on 2026-12-09), now titled `Stieglitz Stoffbeutel Aquarell, Distelfink Tragetasche Geschenk, Goldfinch Tote Bag`, but has **no row in `feed.tsv`**, so its description and spec list could not be compared. The likely cause is in `PRODUCT_RULES` in `scripts/pinterest_feed.py`: the bag rule matches the title keyword `Jutebeutel`, and the new title says `Stoffbeutel ... Tragetasche ... Tote Bag`, so the listing matches no rule and is silently skipped (`no rule`) from the Pinterest feed. Not confirmed from a build log. Tino should know the bag has dropped out of the Pinterest feed since the retitle. Changing code is out of scope.
- **Eisvogel mug 4567201669** has a spec list without `Volumen` (the other 15 mugs list `ca. 330 ml (11 oz), Höhe 96 mm, Durchmesser 80 mm`). This is a gap, not a contradiction.
- **Blaumeise 4493994073, Rotkehlchen 4493994115 and Zaunkönig 4493994437 `Spruch` mugs** (the three the 2026-11-25 list called fine) now use the same template as the other nine: verse quoted in the first line, no wording about it being printed. Nothing to fix, and the same optional sentence from section 2 would apply if Tino wants all twelve consistent.
