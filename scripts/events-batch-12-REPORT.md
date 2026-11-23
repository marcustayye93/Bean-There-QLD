# PUBLISH PACKET — Events Batch 12

**Queensland Adventure — weekly discovery curation, Monday 2026-11-23 (Australia/Brisbane)**
**File:** `scripts/events-batch-12.json` — 37 records (4 Brisbane City Council Trumba, 33 Eventbrite)
**Status:** Verified batch for live publishing under Marcus's standing auto-publish rule (2026-09-14). Merge and push follow this packet.

---

## TIME-SENSITIVE — starts within 7 days, before 2026-11-30 (9 of 37)

Publish promptly or these lose value:

| Date | Event | Suburb | Price |
|---|---|---|---|
| Mon 2026-11-23 | Artist in Residence: Renee Kire | Brisbane City | Free |
| Mon 2026-11-23 | The Enchanted Garden | Brisbane City | From A$7.50 |
| Tue 2026-11-24 | Bush Kindy: Wild Play (Downfall Creek) | Chermside West | Free |
| Tue 2026-11-24 | Lord Mayor's City Hall Concerts - Tribute to the Heart of Scotland | Brisbane City | Free |
| Sat 2026-11-28 | Celebrate Christmas at Élan | Warner | Free |
| Sat 2026-11-28 | Echidna Workshop Sunshine Coast - Ewan Maddock Dam | Landsborough | Free |
| Sat 2026-11-28 | Kids' Movie at Kawana | Buddina | A$5 + fee |
| Sun 2026-11-29 | Kids Collage Workshop | Mermaid Waters | Free |
| Sun 2026-11-29 | Turn Your Child's Art into Ready-to Hang Art | Mermaid Waters | A$15 |

Later keepers (2026-12-04 to 2026-12-14, plus the Art Cart run to 23 Jan): Let's Get Arty for Preschoolers (Logan Central), Frozen (2013) (Brisbane City), Bush Buddies - Sensory Nature Play (Chermside West), Christmas Night @ Crocs Playcentre (North Lakes), Community Connect Christmas Moreton (Rothwell), DIY Craftmas Workshops (BNE Northside) (Hendra), Drop-in Art Cart (Logan Central), Eats 4 The Streets Christmas: Movie in the Park (Caboolture), Gold Coast Baby Market (Varsity Lakes), Movies Under the Stars: Elf (Burleigh Heads), Movies Under the Stars: The Grinch (Pimpama), Multicultural Christmas Celebration 2026 (Mermaid Waters), Redcliffe Christmas Twilight Market (Redcliffe), Riverstone Springs Santa Photos & Sundaes (Flagstone), Russian New Year Party for Kids (Southport), Sensitive Santa Storytime at Upper Coomera (Upper Coomera), Surfers Paradise Christmas Twilight Markets (Surfers Paradise), Swim Up Movie and Pool Party (Carina), Breakfast with Santa at Capalaba Central (Capalaba), Celebrate the Christmas Story in Flagstone (Flagstone), Tram 47 Celebrates 125 Years (Ferny Grove), 2-Day STEM Summer Holiday Workshop (Peregian Beach), Children's Bike Skills (Palm Beach) (Palm Beach), Jumping Elf Puppets at Elanora (Elanora), Kids Cartoon Workshop: Christmas Cards at Runaway Bay (Runaway Bay), Make AI Movies: December School Holiday AI Filmmaking Program (Surfers Paradise), Spiral Christmas Tree at Burleigh Heads (Burleigh Heads), Training Wheels to Two Wheels (Palm Beach) - Session 1 (Palm Beach).

---

## Funnel

| Stage | Count |
|---|---:|
| Listings pipeline new candidates (`fetch-listings.py --all`) | 0 |
| Events pipeline new candidates (`fetch-events.py --all`) | 723 |
| **Combined new candidates this run** | **723** |
| Full proposal queue after both sequential runs | 8,078 |
| Date screen: start date on/after 2026-11-23 | 723 |
| Past-dated dropped at date screen | 0 |
| Unique titles after folding daily occurrences | 565 |
| Kid-signal shortlist after bulk-drop and fit screening | 40 (4 Trumba, 36 Eventbrite) |
| **Final keepers** | **37 (4 Trumba, 33 Eventbrite)** |

Pipelines ran sequentially, as required; no overwrite race. The listings run was clean: Ticketmaster 2 candidates (0 new from 88 unique events), The Urban List 0 candidates (HTTP 403 Forbidden, source-only error), WeekendNotes 0 candidates. The events run was clean: 296 new Trumba candidates from 2,000 BCC feed rows and 427 new Eventbrite candidates across Brisbane, Gold Coast and Sunshine Coast (919 candidates read, 36 pages).

## Drop reasons

Bulk manual drops from the 723 future-dated new candidates, following the batch 1-11 pattern:

| Reason | Basis |
|---|---|
| Adult fitness and Active & Healthy sessions (yoga, Pilates, Tai Chi, aqua classes, HIIT, line dancing, martial arts terms) | large share, keyword screen of the chronological list |
| Seniors (50 Plus Centre program) and adult craft workshops (macramé, resin, pottery, candle and lamp making, wreath and cupcake classes) | large share, keyword screen |
| Recurring library and kids programs (First 5 Forever storytimes, rhyme time, toddler time, generic Bush Kindy, Music Beat kids groups, Create it library sessions, Family STEAM, kids sports and term classes, Fun soccer, Kick start kids, Creative Play fortnightly class, Robina Town Centre sensory play, Take it to the Streets, Woolloongabba Playgroup) | large share, keyword screen; the special themed sessions were shortlisted instead |
| Adult-only, business, health, civic and support sessions (networking, carer and peer support, immunisation clinics, singles and speed dating, comedy clubs, professional courses, parent seminars, Christmas Classical by Candlelight, A Very Potter Christmas Trivia) | large share, keyword screen |
| Already live in the app | 10 titles with an exact live name match (Brisbane Kids Track and Field Athletics, Christmas Ornaments, Clock Tower Tour, Family Zumba, Illusions Magic Show - Surfers Paradise, Kids Art - Puppet Making, Little Artist's Eye Spy, NDIS Capoeira class - Kids, Stories You Wear: Magpie Goose, Training Wheels to Two Wheels (Palm Beach) - Session 1) |
| Repeat dates of live events (Illusions Magic Show 27 Nov, Christmas Ornaments 9 Dec, Family Zumba 30 Nov) | same event, later date; one record per event per batch 1-11 precedent |
| Past-dated at date screen | 0 |
| Verification failures at page level | 3, listed below |
| Shortlist fit drops after verification | 4, listed below |

### Shortlist drops after verification (fit, duplicate or scope)

The Good Feed Carols and Christmas Meal (Springwood, 2026-12-13, free): listed under verification failures below — no Google Places record for the venue. Baby Bunting Baringa: Grand Reopening Celebration Weekend (2026-12-05): a retail spend-and-save promo with face painting as a sideshow, dropped before page verification. Kids Creative (Laidley, 2026-11-26) and Kids Open Studio 10-16 years (Laidley, 2026-12-14): Laidley (Lockyer Valley) is outside the app's Brisbane / Gold Coast / Sunshine Coast footprint, following the batch 11 Kids Creative precedent. The forgotten horses of Fraser (K'gari) Movie (Gympie, 2026-11-29): Gympie is outside the footprint. Discover Brisbane with a fun scavenger hunt by World City Trail (2026-11-24): an evergreen self-guided tour product, not a dated event. Christmas Movies: Last Christmas (Mudgeeraba, 2026-12-09): a romcom screening for an adult audience, following the batch 11 Shrek (kids film) distinction. Youth Athletics Clinic – Brisbane (Nathan, 2026-11-28): a coaching clinic, not a family outing. Fuji Family Fun Open Day (Robina, 2026-12-13) and Free Open Day with Living Tapestry (2026-11-27): promotional enrolment open days, not public outings. Kindy Graduation Night (Strathpine, 2026-11-27) and Little Scholars Burleigh Christmas Party (2026-12-11): enrolled families only. Festive bunting (2026-12-01, A$55): the page carries no venue record or coordinates, same as batch 11. SociABILITY: An Inclusive Social Group for Under 18s (2026-11-19): a teen drop-in social group with no activity detail, following the batch 10 Youth Night precedent. The Birds and the Bees - A story of pollination (2026-11-25): ages 16+. Diverse abilities: Fun and games (New Farm Library, 2026-11-24): an adult audience per the listing. Christmas with the NH Co (2026-11-25): a pilates session. DIY Resin Christmas Gift Workshop (Oxenford, 2026-12-08), Christmas Cupcake Wreath Classes (2026-12-12), Christmas wreath workshops (2026-12-12/13), Christmas Craft Party for adult carers (2026-12-12): adult craft. Hoops & Hangout (Burleigh, 2026-11-26): a weekly community session. Mythological Guardians' Night Walk (Logan Central, 2026-12-12): an adult art event. The Christmas - Make & Metal Experience (West End, 2026-12-12): an adult maker workshop. After School Sewing Club - Term 4, French classes for your kids and you (Paddington/Bulimba), Living Laboratory STEM Club, Youth Sewing: Beenleigh: term classes and recurring series. Second venues/sessions of touring specials, one session recorded per batch 1-11 precedent: Jumping Elf Puppets at Robina, Echidna Workshop Glass House Mountains District, Training Wheels to Two Wheels (Palm Beach) - Session 2, Kids Collage Workshop PM session, Turn Your Child's Art PM session / Mini Masterpiece listing.

## Verification method

- **BCC Trumba (4 keepers):** verified against a fresh OpenDataSoft CSV downloaded 2026-11-23 (2,000 rows). Every keeper was matched by subject, date, venue, cost, age text and geolocation in the fresh feed. Coordinates come from the feed geolocation column. The Enchanted Garden price comes from its official site (enchantedgarden.com.au): A$7.50 ages 3-12, A$9.50 ages 13+, under-2s free, family bundles A$32/$38.
- **Eventbrite (33 keepers):** all 36 shortlisted pages were fetched with a Chrome browser user agent and saved. Eventbrite's JSON-LD Event block is present on only some current pages, so where it was absent the page's embedded __NEXT_DATA__ record was used instead, with the same bar: event status live/EventScheduled, sales status on_sale, a start date in Australia/Brisbane matching the expected date, and a venue record with coordinates. Prices come from the JSON-LD AggregateOffer lowPrice/highPrice or the __NEXT_DATA__ seo.offersSchema lowPrice/highPrice (AUD, fee-inclusive low price per batch 1-10 convention). The words "sold out", "sales ended" and "event ended" in page text were not trusted: they appear in the page boilerplate on every Eventbrite page, so only the structured availability/sales field decided.
- **Google Places:** every Eventbrite keeper venue was searched and confirmed OPERATIONAL (Event Cinemas Kawana, Downfall Creek Bushland Centre, Peregian Digital Hub, Broadbeach Cultural Centre, Capalaba Central, Élan by AVID Property Group, Flagstone Parklands Community Hub, Mallawa Sports Complex, Crocs Playcentre North Lakes, Northern Suburbs Bridge Club, Centenary Lakes Park, The Star Brisbane, Varsity Lakes Community Resource Centre, Elanora Library, Runaway Bay Library, Logan Art Gallery, Kube College, Burleigh Heads Mowbray Park SLSC, Pimpama Sports Hub, Redcliffe Markets, Riverstone Springs, Upper Coomera Library, Burleigh Heads Library, Surfers Paradise Beachfront Markets, Clem Jones Centre, Brisbane Tramway Museum, Southport State High School, Hope Centre Moreton). Ewan Maddock Dam is listed on Places as "Ewen Maddock Dam", a lake with a 4.6 rating; natural features carry no businessStatus, so the place record itself is the confirmation.
- **Prices:** 26 of 37 are free (price_aud 0). Paid keepers are taken honestly from the source: Kids' Movie at Kawana A$5 per ticket plus booking fee (A$6.61 total), Frozen from A$5 (BYO picnic rug; bean bags A$24, cafe table A$15), Enchanted Garden from A$7.50, Tram 47 from A$10, Russian New Year Party for Kids from A$11.90, Turn Your Child's Art A$15, Breakfast with Santa A$16, Swim Up Movie and Pool Party from A$16.13, DIY Craftmas Workshops (BNE Northside) A$36, 2-Day STEM Summer Holiday Workshop A$125, Make AI Movies A$295 (five-day program).
- **Dates, venues, prices, coordinates, business details:** nothing invented. Australian English, AUD, Australia/Brisbane throughout.

## Per-event verification

| Event | Date(s) | Venue check | Price | Status |
|---|---|---|---|---|
| Artist in Residence: Renee Kire | 2026-11-23 to 2026-12-14 | Museum of Brisbane, feed-confirmed | Free, feed-confirmed, all ages | ✅ |
| The Enchanted Garden | 2026-11-23 to 2026-12-19 | Roma Street Parkland, feed-confirmed | From A$7.50, official site, all ages | ✅ |
| Bush Kindy: Wild Play (Downfall Creek) | 2026-11-24 | Downfall Creek Bushland Centre, feed-confirmed | Free, feed-confirmed, ages 3-5 | ✅ |
| Lord Mayor's City Hall Concerts - Tribute to the Heart of Scotland | 2026-11-24 | Brisbane City Hall, feed-confirmed | Free, feed-confirmed, all ages | ✅ |
| Celebrate Christmas at Élan | 2026-11-28 | Élan Parklands, Warner — OPERATIONAL | Free, on_sale | ✅ |
| Echidna Workshop Sunshine Coast - Ewan Maddock Dam | 2026-11-28 | Ewen Maddock Dam — place record, 4.6 rating | Free, on_sale | ✅ |
| Kids' Movie at Kawana | 2026-11-28 | Event Cinemas Kawana — OPERATIONAL | A$5 + fee (A$6.61 total), on_sale, Hexed (PG) | ✅ |
| Kids Collage Workshop | 2026-11-29 | Broadbeach Cultural Centre — OPERATIONAL | Free, on_sale | ✅ |
| Turn Your Child's Art into Ready-to Hang Art | 2026-11-29 | Broadbeach Cultural Centre — OPERATIONAL | A$15, on_sale | ✅ |
| Let's Get Arty for Preschoolers | 2026-12-04 | Logan Art Gallery — OPERATIONAL | Free, on_sale, ages 3+ | ✅ |
| Frozen (2013) \| 9 December | 2026-12-09 | The Star Brisbane, Leisure Deck — OPERATIONAL | From A$5, on_sale | ✅ |
| 12 Days of Christmas - Bush Buddies - Sensory Nature Play | 2026-12-10 | Downfall Creek Bushland Centre — OPERATIONAL | Free, ages 1-3, registration not yet open | ✅ |
| Christmas Night @ Crocs Playcentre | 2026-12-10 | Crocs Playcentre North Lakes — OPERATIONAL | Free (donations welcome), on_sale | ✅ |
| Community Connect Christmas Moreton | 2026-12-11 | Hope Centre, Rothwell — OPERATIONAL | Free, on_sale | ✅ |
| DIY Craftmas Workshops (BNE Northside) | 2026-12-12 | Northern Suburbs Bridge Club — OPERATIONAL | A$36, on_sale | ✅ |
| Drop-in Art Cart | 2026-12-12 to 2027-01-23 | Logan Art Gallery — OPERATIONAL | Free, on_sale, Saturdays | ✅ |
| Eats 4 The Streets Christmas: Movie in the Park | 2026-12-12 | Centenary Lakes Park — OPERATIONAL | Free, on_sale, Grinch (2000) | ✅ |
| Gold Coast Baby Market | 2026-12-12 | Varsity Lakes Community Resource Centre — OPERATIONAL | Free, on_sale | ✅ |
| Movies Under the Stars: Elf, Burleigh Heads | 2026-12-12 | Burleigh Beach (in front of SLSC) — OPERATIONAL | Free, on_sale, no tickets required | ✅ |
| Movies Under the Stars: The Grinch, Pimpama | 2026-12-12 | Pimpama Sports Hub — OPERATIONAL | Free, on_sale, no tickets required | ✅ |
| Multicultural Christmas Celebration 2026 | 2026-12-12 | Broadbeach Cultural Centre — OPERATIONAL | Free, on_sale | ✅ |
| Redcliffe Christmas Twilight Market | 2026-12-12 | Redcliffe Markets — OPERATIONAL | Free, on_sale | ✅ |
| Riverstone Springs Santa Photos & Sundaes | 2026-12-12 | Riverstone Springs, Flagstone — OPERATIONAL | Free, on_sale | ✅ |
| Russian New Year Party for Kids | 2026-12-12 | Southport State High School, Creative Arts Theatre — OPERATIONAL | From A$11.90, on_sale | ✅ |
| Sensitive Santa Storytime at Upper Coomera | 2026-12-12 | Upper Coomera Library — OPERATIONAL | Free, on_sale | ✅ |
| Surfers Paradise Christmas Twilight Markets | 2026-12-12 | Surfers Paradise Beachfront Markets — OPERATIONAL | Free, on_sale | ✅ |
| Swim Up Movie and Pool Party | 2026-12-12 | Clem Jones Centre — OPERATIONAL | From A$16.13, on_sale, Home Alone | ✅ |
| Breakfast with Santa at Capalaba Central | 2026-12-13 | Capalaba Central — OPERATIONAL | A$16, on_sale | ✅ |
| Celebrate the Christmas Story in Flagstone: An Evening of Carols | 2026-12-13 | Flagstone Parklands Community Hub — OPERATIONAL | Free, on_sale | ✅ |
| Tram 47 Celebrates 125 Years | 2026-12-13 | Brisbane Tramway Museum — OPERATIONAL | From A$10, on_sale | ✅ |
| 2-Day STEM Summer Holiday Workshop | 2026-12-14 to 2026-12-15 | Peregian Digital Hub — OPERATIONAL | A$125, on_sale, ages 11-17 | ✅ |
| Children's Bike Skills (Palm Beach) | 2026-12-14 | Mallawa Netball Courts — OPERATIONAL | Free, on_sale, ages 6+ | ✅ |
| Jumping Elf Puppets at Elanora | 2026-12-14 | Elanora Library — OPERATIONAL | Free, on_sale, ages 6-12 | ✅ |
| Kids Cartoon Workshop: Christmas Cards at Runaway Bay | 2026-12-14 | Runaway Bay Library — OPERATIONAL | Free, on_sale, ages 7-14 | ✅ |
| Make AI Movies: December School Holiday AI Filmmaking Program | 2026-12-14 to 2026-12-18 | Kube College — OPERATIONAL | A$295, on_sale, five-day program | ✅ |
| Spiral Christmas Tree at Burleigh Heads | 2026-12-14 | Burleigh Heads Library — OPERATIONAL | Free, on_sale, ages 6-12 | ✅ |
| Training Wheels to Two Wheels (Palm Beach) - Session 1 | 2026-12-14 | Mallawa Netball Courts — OPERATIONAL | Free, on_sale, ages 4+ | ✅ |

## Verification failures (dropped)

| Candidate | Date | Failure |
|---|---|---|
| Kids Art - Chrissy Baubles (Wynnum) | 2026-12-14 | Structured sales status `sold_out`, offers availability `SoldOut` |
| Sensory friendly sessions (South Bank) | 2026-11-29 | Structured sales status `sales_ended`, offers availability `SoldOut` — sixth week running |
| The Good Feed Carols and Christmas Meal (Slacks Creek) | 2026-12-13 | No Google Places record for The Good Feed at 3357 Pacific Hwy; only the bare address premise exists, so the venue cannot be verified OPERATIONAL |

## Caveats

1. **9 of 37 records start within 7 days**, on Mon 2026-11-23 (x2), Tue 2026-11-24 (x2), Sat 2026-11-28 (x3) and Sun 2026-11-29 (x2). Merge promptly; the two Monday keepers start today.
2. **12 Days of Christmas - Bush Buddies** (10 Dec) shows sales status `not_yet_on_sale` on Eventbrite: the free event is live with InStock availability but registration had not opened when checked on 23 November. The record says so in its description.
3. **The Enchanted Garden** runs 20 November to 19 December; this record covers 23 November to 19 December (the first date in the discovery window). Low-sensory Tuesday/Wednesday 6:30pm sessions are sold out.
4. **Artist in Residence: Renee Kire** runs daily; this record covers 23 November to 14 December (the feed window).
5. **Drop-in Art Cart** runs each Saturday 12 December to 23 January; Logan Art Gallery is closed 23 December to 4 January.
6. **Make AI Movies** is a five-day program, 14-18 December, A$295 for the week (individual days can also be booked). No age range is stated on the page, so the record uses the app's 0-16 family default.
7. **2-Day STEM Summer Holiday Workshop** runs 14-15 December, 9am-1pm each day, ages 11-17, A$125 for the two days.
8. **Turn Your Child's Art** and **Kids Collage Workshop** each also run a PM session on Sunday 29 November; the AM sessions are recorded.
9. **Jumping Elf Puppets** also runs at Robina Library the same day; the Elanora session is recorded. **Echidna Workshop** also runs in the Glass House Mountains district the same day; the Ewan Maddock Dam session is recorded. **Training Wheels to Two Wheels** session 2 runs 9-10am the same day; session 1 is recorded.
10. **Ewan Maddock Dam** is spelled "Ewen Maddock Dam" on Google Places; the event title uses "Ewan".
11. **Broadbeach Cultural Centre** sits at 61 Sunshine Boulevard, Mermaid Waters; the suburb is recorded as Mermaid Waters per its address.
12. **Riverstone Springs** resolves to 401 Bushman Drive, Flagstone; the suburb is recorded as Flagstone.
13. **Flagstone records** fall in the app's "Queensland" zone (outside the metro zone rectangles), the same as existing Logan/Ipswich records.
14. **$5 Kids' Movie at Kawana** is a Minis members screening of Hexed (PG); the A$5 ticket plus booking fee totals A$6.61.
15. **Frozen** pricing: BYO picnic rug A$5, cafe table and chair A$15, bean bag A$24 (includes popcorn and a soft drink).
16. **Sensory friendly sessions** is sold out for the sixth week running.
17. Eventbrite raw-text sold-out markers appear in page boilerplate on every page and were not trusted; only the structured availability/sales status decided.

## Files

- `scripts/events-batch-12.json` — 37 records, batch 1-11 schema (26 fields), unique IDs, no overlap with the 386 records in `data/activities.json` before merge (423 after).
- Evidence (internal, under the goal workspace): fresh BCC CSV, 36 Eventbrite page dumps with a JSON-LD/__NEXT_DATA__ verification summary, Google Places results, the chronological review lists, the funnel scripts and the batch builder, all in `~/workspace/goals/the-queensland-adventure-app/hidden_files/batch12-2026-11-23/`.
