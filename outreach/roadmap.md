# English Services Outreach — Roadmap

Ongoing outreach to English-speaking businesses near U.S. bases in Germany,
inviting them to a free listing on European Living's Services Directory.
Started 2026-08-21. Since 2026-08-28 each run also does a lightweight
**still-in-business verification** pass — every new lead is web-checked
before it gets an email, and a few existing directory listings are
re-checked per run — so the directory doesn't accumulate dead listings.
Paced deliberately (3-5 emails/run, weekdays only) to
avoid spam flags on a brand-new sending account, while still working
toward full coverage: every real English-speaking business findable for
each base, in each of the 9 categories — not just one token lead per
gap. Updated 2026-08-25: cadence raised from 1-2/day to 3-5/day, and
scoped to Mon-Fri only (the routine's cron no longer fires on
weekends).

**Owner mailbox:** european.living.live@gmail.com (Gmail MCP connector)
**Target form:** https://www.european-living.live/submit-business (handles
its own consent-confirmation step — nothing goes live without the business
confirming, so this outreach only needs to get them to click through)

## The 9 service categories

automotive, healthcare, restaurants, shopping, home-services, real-estate,
legal-business, education, hbb (business services)

## Base area priority order

1. **Stuttgart** (USAG Stuttgart — Patch, Panzer, Kelley, Robinson) — in progress
2. **Kaiserslautern Military Community** (Ramstein, Vogelweh, Landstuhl) — largest U.S. population in Germany, do next
3. **Wiesbaden** (USAG Wiesbaden / Clay Kaserne)
4. **Bavaria bases** (Grafenwöhr, Vilseck, Ansbach, Illesheim) — more spread out
5. **Spangdahlem / Trier** (Spangdahlem AB, Bitburg, Trier, Wittlich) — opened 2026-11-12, 1 send as of 2026-12-01, still 1 send after a 4th dry research day 2026-12-04 (genuinely sparse area, see Status by base)
6. **Frankfurt** (the Wiesbaden–Frankfurt corridor: Frankfurt, Offenbach, Mainz, Darmstadt) — opened 2026-11-12, 5 sends as of 2026-12-02. Leads already parked as "Frankfurt-based, not a fit" for Stuttgart/Wiesbaden (e.g. americanfoodclub.de in Offenbach, RelaxStay24) now live here
7. **Garmisch** (Garmisch-Partenkirchen — Edelweiss Lodge and Resort, George C. Marshall Center) — opened 2026-11-13, 5 sends as of 2026-11-17, hit its 2nd consecutive zero-send day 2026-11-19 (1st was 2026-11-18) — per the rotation rule, parked for now
8. **Baumholder** (USAG Rheinland-Pfalz — Baumholder, a small ~4,200-resident town) — opened 2026-11-19, 2 sends so far across 2 categories (restaurants, real-estate) as of 2026-11-20
9. **Hohenfels** (USAG Bavaria — Hohenfels Training Area / JMRC) — opened 2026-11-27 after Baumholder hit its 2nd consecutive zero-send day (11-25, 11-26), triggering the rotation rule. 1 send so far (legal-business). Terry, 2026-11-11: "You can also reach Spangdahlem - Trier, Grafenwöhr, Vilseck, Ansbach, Garmisch, Wiesbaden-Frankfurt, etc."

**Rotation rule (added 2026-11-11).** Bavaria and Wiesbaden's remaining
categories produced zero sends every run from 2026-10-29 to 2026-11-11.
Coverage there is not "done", but the findable leads have run out, so
don't keep grinding them. **If a base area produces zero sends on 2
runs in a row, move on to the next open area in the list above.** Come
back later only to follow up on that area's `researched` rows. Base-area
keys for `log.csv`: `spangdahlem`, `frankfurt`, `garmisch` (plus
`baumholder` / `hohenfels` if used). Each new area starts from the
snapshot. The Used Car Guys - Spangdahlem is already listed, so
automotive there isn't empty. **Update 2026-11-13:** Spangdahlem and
Frankfurt each hit 2 consecutive zero-send days (2026-11-12, 2026-11-13)
— per this rule, Garmisch was opened the same run rather than waiting for
a 3rd dry day on either.

## Status by base

### Stuttgart
Already had before outreach started: automotive, restaurants, hbb, healthcare
(12 listings total, see live DB).

| Category | Status |
|---|---|
| real-estate | ✅ 4 contacted (myLodge 2026-08-21; Stuttgart Furnished Apartments/stuttgart-apts.com, Executive Suites Stuttgart, Stephan Immobilien — all 2026-08-26). 2 still no email (Downtown Apartments Stuttgart, Moehringen Apartments — both near Kelley/Patch, contact-form only, searched again 2026-08-26, still nothing published) |
| legal-business | ✅ 2 contacted (Schlun & Elseven 2026-08-21; vpmk Legal Services 2026-08-25) |
| education | ✅ 2 contacted (ISS 2026-08-21; German-American Center/DAZ 2026-08-25) |
| shopping | ✅ 4 contacted (Modefriseur Mühlbauer 2026-08-21; Piccadilly English Shop, American Store Stuttgart, World of Candy Stuttgart/Milaneo — all 2026-08-27). americanfoodclub.de confirmed Frankfurt-based (Offenbach), not a Stuttgart fit — leave for a future Frankfurt/Wiesbaden run. 3 more found with no published email (English Books Handwerkstr. 50, US-Shop Vaihinger Markt 14, Patch Thrift Shop — base-access-only nonprofit, poor directory fit regardless) |
| home-services | ✅ 2 contacted (Stuttgart Sparkle Services 2026-08-25; SPIC AND SPAN 2026-08-26). 2 still no email (Stuttgart Expats Handyman, Move Clean Pros — searched again 2026-08-26, still nothing published) |

**Next for Stuttgart:** shopping now has 4 real contacts — every category has
genuine depth (automotive/healthcare/restaurants/hbb already solid pre-outreach;
real-estate 4; legal-business 2; education 2; shopping 4; home-services 2).
Stuttgart coverage is solid enough to move on. **Starting next run, shift
focus to Kaiserslautern Military Community (KMC)** — Stuttgart's two
still-no-email leads (Stuttgart Expats Handyman, Move Clean Pros in
home-services) can get one more follow-up search opportunistically but
shouldn't block moving on.

### Kaiserslautern Military Community — in progress (started 2026-08-28 run)
Already had before outreach started: automotive only (The Used Car Guys - Kaiserslautern,
The Used Car Guys - Ramstein, American Business Center — all pre-existing listings,
see snapshot). All other 8 categories start from zero.

| Category | Status |
|---|---|
| real-estate | ✅ 10 contacted (ImmoHauf, Premium Realestate/David Baker, Prime TLA, Stay Eden — all 2026-08-28; Roth TLA, TLA Office, TLA Ramstein/DODSC — all 2026-09-01, re-verified still active before sending). ✅ +3 2026-09-22: Piscione Immobilien/Jana (dedicated 2026 PCS-to-Ramstein housing guide, English listings built for the US military network), TLA Rentals (Weilerbach/Rodenbach, distinct small operator with its own domain/phone), HousingOffice.com/Sylvia (full-service KMC housing network since 2004, TLA through real-estate sale) — now 10 sent total, ties education for deepest KMC category. 2 no-email (Immobilien-4-You — WhatsApp-only contact, worth a direct-site look if a fetch-capable path opens; TDY Ramstein/tdyramstein.com — search kept attributing a different domain's email (info@kmc-tla.com / info@tla-ramstein.com, the latter already sent 2026-09-01 as TLA Ramstein/DODSC) to its FAQ page — too much cross-domain ambiguity in this crowded TLA-brand space to trust without a direct-site read). ✅ +3 2026-10-01: United Sponsor Service/Maria Kaulfuss (PCS sponsorship + TLA/shuttle/admin/cleaning, Ramstein-Miesenbach, previously researched 2026-09-23), TDYHOMES (original 20-year TLA/TDY company, founded 2005 by a Ramstein-stationed USAF Reserve pilot, 65+ properties plus own hotel, Landstuhl), Insight Living GmbH (TLA/TLF/TDY + long-term rentals + property management, Ramstein-Miesenbach, 5.0/35 Google reviews) — now 13 sent total, KMC's deepest category tied with restaurants-adjacent depth. 1 more no-email (Hassanzadeh Immobilien-Management/Homburg — two search passes returned two conflicting emails, same false-positive pattern as Hager Dental/Roadhouse Ktown, not used; also a weaker base-area fit at ~30km from Landstuhl). 1 researched (KMC Rentals/kmc-rentals.com — contact info too ambiguous/oddly formatted to trust, cross-contaminated with an unrelated Florida LLC of the same name, worth a direct-site read next run) |
| automotive | Pre-existing (3 listings) — solid, no action needed yet |
| healthcare | ✅ +3 2026-09-15: Chiropractic White Ramstein (Dr. Renee & Dr. Erik White), American Ramstein Chiropractic (Dr. Tim Holmes), EO-Chiropractic (Erin Odgers) — now 8 sent total. ✅ +1 2026-09-18: Chiropraxis White Kaiserslautern (Ingrid & Eva White) — distinct 35+-year practice in central Kaiserslautern, same family as the Ramstein practice but a different location; email found on its own Impressum page — now 9 sent total. ✅ +3 2026-09-24: Landstuhl American Dentistry (dedicated American-population dental practice since 2016), Pediatric Castle/Ritterdoc's (20+-year English-speaking pediatrics, Ramstein-Miesenbach), Praxis Schmalhofer (native English-speaking clinical psychologist, no referral required) — now 12 sent total. 12 contacted (Flynn Family Medicine, Dillon Orthodontic Care, Lutrina Practice & Clinic, Counseling Germany — all 2026-08-31; Dr. Michelle Ferrell/East to West Counseling 2026-09-01; the 3 chiropractic practices above 2026-09-15; Chiropraxis White Kaiserslautern 2026-09-18; the 3 above 2026-09-24). 2 no-email (Elite Group Therapy — Cloudflare-obfuscated address, use contact form/Setmore booking; Knospe-Lerncenter Ramstein — phone/contact-form only). +1 no-email 2026-09-15: Family Dental Practice/Dr. Tam Hager — no genuinely published email found (a search-tool-suggested contact@hagerdental.com does not actually appear anywhere; don't reuse it). +2 no-email 2026-09-24: Augenzentrum Westpfalz Landstuhl (Cloudflare-obfuscated), DOCS Dental (inside Ramstein AB exchange, likely base-access-only). 1 researched 2026-09-24: Dr. Knauss OB/GYN — English-fluent per Yelp, no site/email found yet. ✅ +5 2026-10-05: Hautarztpraxis Dr. Karin Claren (dermatologist, Landstuhl, dedicated English site + English-praising reviews), VetCare Veterinary Clinic Kaiserslautern (first KMC vet lead — vet clinics count as healthcare per the Stuttgart snapshot precedent of Kleintierpraxis Sindelfingen/Mobipet; dedicated English site, English-speaking team per reviews), Erlebte Paarberatung/Doris & Bernd Nickel (military-couples counseling, Carlsberg, dedicated English KMC page, Doris was married to a US Army officer 15 years), American Speech Therapy/Praxis für Logopädie im DLZ Ramstein (English speech/language/swallowing therapy, DLZ Ramstein), Psychotherapy Practice Shirlene Oduber (Hütschenhausen, English/German/Dutch) — now 17 sent total, pulls healthcare ahead of home-services/shopping as KMC's 4th-deepest category behind restaurants/legal-business/education (14 each) and real-estate (13). Dr. Knauss resolved: actually Mannheim-based (~100km away), a location-mismatch false lead like taxpatation, not pursued further. 2 more researched (Tierarztpraxis Rahimi — email found but English fluency only weakly corroborated vs. German-heavy reviews, held back pending stronger confirmation; Podologische Fusspflege Schumacher — email found but no English-service evidence, not pursued) |
| home-services | ✅ 6 contacted (Mr. Perfect Services 2026-09-01; Clean Team Ramstein 2026-09-02; Thompson Cleaning Service KMC, G&G International Movers, Möbelspedition Sander, Teppichreinigung24 — all 2026-09-09). 3 no-email (Mike & Mike Cleaning Services — Cloudflare/redacted email, use WhatsApp/phone; Mr. Prosper Express Services — no published email, worth another look; Karakoc Gebäudeservice — German-only site, phone only, lower-priority fit). 1 explicitly NOT recommended: Move Clean Perfect (movecleanperfect.com) — logged 'researched' with a trust/safety flag, its only findable email (princeabiola1000@gmail.com) matches a known PCS-moving-scam pattern, do not email or list without the site owner's own diligence |
| restaurants | ✅ NEW category opened 2026-09-02: 4 contacted (The Parlour/Landstuhl, Fiesta Mexicana/Mackenbach, KIKO Sushi & Grill/Kaiserslautern, Termeh Persian Restaurant/Kaiserslautern — all 2026-09-02). ✅ +1 2026-09-10: Military Services Germany/Käsemann Catering — 5 sent. ✅ +4 2026-09-16: Burgschänke Nanstein (English menu+staff, Landstuhl castle restaurant), Cockpit Lounge (aviation-themed, #1 of 41 in Landstuhl, right by Ramstein AB), The Big Emma (huge Ramstein-Miesenbach brewhouse, 1,173 FB reviews), Chacarero Steakhouse (dedicated English page for reservations) — now 9 sent total, ties shopping for deepest KMC category. ✅ +5 2026-09-28: Trattoria da Salvatore (Italian, Landstuhl, own online ordering site), Tida Thai Restaurant (dedicated English menu, Kaiserslautern, 2023 Stars and Stripes feature), Restaurant Akropolis (Greek, Landstuhl, family-run since 1992), Glockencafe (K-Town cafe/bar institution since 1981), Weberstuebchen (#1 of 44 Ramstein-Miesenbach restaurants on Tripadvisor) — now 14 sent total, deepest KMC category. 1 skipped_closed (Pizzeria Ristorante Pico Bello — confirmed permanently closed). 7 no-email (The Alamo, Sascha's Grill/Ali's Landstuhl Grill, Roadhouse Ktown — a suggested gmail address didn't actually appear on any indexed page, same false-positive pattern as the 2026-09-15 Hager Dental case, so treated as unpublished — Memory Burger Ramstein, Mr. Lian both locations, Restaurant Alexandros, Thai Thai Orchidee). 1 no-email/worth a follow-up (JaMaMaSi Foodtruck — Instagram/phone only) |
| shopping | ✅ NEW category opened 2026-09-03: 5 contacted (United Furniture Landstuhl, Tailor Shop Kaiserslautern, Alpha Buchhandlung Landstuhl, Lachmann's/Mackenbach, Goldschmiede Nikl Ramstein-Miesenbach — all 2026-09-03). 2 base-access-only nonprofit thrift shops found (RESA, KLSA) logged as researched but not recommended — same poor-fit call as Patch Thrift Shop in Stuttgart |
| legal-business | ✅ 11 contacted (RFP Tax Advice/RFP Steuerberatung Ramstein-Miesenbach & Kaiserslautern, Kanzlei Albrecht/US military tax disputes Kaiserslautern, Rechtsanwalt Wolfgang Frisch/U.S. Consulate referral list Kaiserslautern, Kanzlei Christin Lehné/family law Landstuhl — all 2026-09-04; Notar Dr. David Siegel/Landstuhl notary, Top Gun Tax Solutions/Kaiserslautern US tax prep, Walsh Agency/Kaiserslautern insurance broker, Winter Agency/Ramstein-Miesenbach military insurance — all 2026-09-11). ✅ +3 2026-09-23: MIRASCON Insurance Agency (30+ yr US Military/NATO insurance specialist, Ramstein office inside MAS, USO Kaiserslautern/EMEA sponsor), Salusso Translations/Andrea Salusso (court-authorized German-English-Spanish translator, Kaiserslautern), Fachübersetzungsdienst Kaiserslautern (certified/sworn translation agency, 70+ languages, 4.9/5 rating) — now 11 sent total, ties real-estate/education for deepest KMC category. ✅ +3 2026-10-02: Rechtsanwältin Annette Göbelsmann-Schweitzer (family/tenancy law attorney, central Kaiserslautern, practicing since 1989, fluent English with American clients), Kanzlei Schaumlöffel/Rolf A. Schaumlöffel (general-practice attorney, German/English/French, Lutrinastrasse), RAAC/Ramstein Accident Assistance Center (bilingual accident-claim/insurance coordination for US military, Ramstein-Miesenbach, 18+ years, 4.8/5 across 127 reviews) — now 14 sent total, ties restaurants/education for deepest KMC category. 3 no-email (Law Office of Will M. Helixon — Cloudflare-obfuscated contact email, use contact form/phone; Stephen F. Mitchell CPA — re-checked 2026-09-18, still only a masked/redacted placeholder on stephenmitchellcpa.net/contact-us, and third-party aggregators (RocketReach) surfaced an inconsistent, not-own-site address not used per the never-fabricate/aggregator guardrail; taxpatation — inquiry-form-only, also location mismatch/Parsberg-Bavaria-registered). 1 researched (Milinsure — re-checked 2026-09-18, own site confirms phone/email/WhatsApp contact exists but the address itself still never surfaces in search results; still worth a direct-site visit if a WebFetch-capable path ever opens up). 1 phone-only/not-a-fit (Certified Interpreter & Translator — Privacy Act, no email by design). Also found but NOT recommended 2026-10-02: GACO/German-American Community Office — a joint military/city government liaison office, not a private business, same poor directory fit as the base-access nonprofit precedents |
| education | ✅ NEW category opened 2026-09-07: 4 contacted (Mathe Coach/DoDEA math tutoring, International School Westpfalz/Landstuhl Cambridge school, Agape International Academy/Ramstein West Gate K-6, Faith Baptist School/Kaiserslautern Pre-K-6 — all 2026-09-07). ✅ +1 2026-09-10: StimmWerkstatt (German lessons for English speakers + piano/singing). ✅ +2 2026-09-18: C & K Children's House (Montessori preschool/kindergarten, Ramstein-Miesenbach, DODEA before/after-school care), Musikschule Abt (English-language piano/guitar school, Landstuhl) — now 7 sent total. 2 no-email (St David's School — British international school, contact form/phone only; Children's Learning Academy/Kids Learning Center Mackenbach — Facebook/phone only) |
| hbb | ✅ NEW category opened 2026-09-08: 5 contacted (Sarah Havens Photography/family+motherhood portraits, Lena Jones Doula & Birth Photography, Studio MS Photography/Maud Schoenmaekers, Gerardini Photo/Pete Gerardini, Porscha Herron Personal Training — all Kaiserslautern/Ramstein-area, all 2026-09-08). ✅ +1 2026-09-10: Marta Sobczak Photography (newborn/family/maternity, comes to the client's home on or off base) — now 6 sent. Still no email found for Cravings Corner Co, Sparky's Cheesecake (baking), KlaudiAlmonteFitness (fitness/nutrition), or Sophia's Makeup Artist Services (mobile makeup) despite repeated searches — all Facebook/Instagram/contact-form only. 2026-09-14: tried KlaudiAlmonteFitness's contact page directly again and searched for new home-based leads (pet-sitting, tutoring, personal chef/catering) — still nothing with a publicly published email; the KMC military-spouse-HBB space genuinely seems to run almost entirely on Facebook/Instagram/Hotplate, still 6 sent |
| shopping | ✅ +3 2026-09-14: Benny's Doggy Depot (pet grooming, English site section for Kaiserslautern/Landstuhl/Ramstein), eBike Store Kaiserslautern (dedicated page for US customers), Gärtnerei Hanns (English-speaking staff for US military customers, Landstuhl) — now 9 sent total. Gear Up Sports Store found but NOT recommended (on-base only, Ramstein AB Building 2113, same base-access-fit issue as the thrift shops). ✅ +3 2026-09-29: SecondPlus (largest off-base second-hand/vintage store in the region, Stripes Europe names it popular with Ramstein Americans), KFI Kaufhaus für Import (one of Germany's largest USA-import grocery stores, Merkurstrasse/Vogelweh), Delker Optik (Landstuhl optical + hearing-aid shop, explicitly marked English-spoken by a military-community listing) — now 12 sent total, ties real-estate/education for deepest KMC category not counting restaurants. 1 researched (Candy-Shop GmbH/Ramstein-Miesenbach — went through a 2014 insolvency, no current site/contact found, status genuinely unclear, held back from sending). ✅ +3 2026-10-06: Ramstein Flowers/ramsteinflowers.com (florist explicitly serving Landstuhl/Ramstein/KMC since 2003), Stützel Buchhandlung (Landstuhl bookstore keeping an English-book selection for American customers), American Nail Spa (Natascha Morgan, 30+ years in the beauty industry, two KMC locations) — now 15 sent total, KMC's new deepest category excluding restaurants/legal-business/education/healthcare. Marcus Herbst Bäckerei was researched but found permanently closed (Dec 2025 Facebook post) and logged skipped_closed before any email was sent. 2 more researched/held back: French Nails Ramstein (English-speaking, but Impressum lists a Munich legal address ~400km away — same location-mismatch concern as taxpatation/Dr. Knauss) and Barbarossa Bäckerei's Landstuhl branch (English-praised in reviews but its only published email reaches the parent chain's central contact, not the branch) |
| home-services | ✅ +1 2026-09-14: J. Blaze (Stevo John) — moving/cleaning/lawn-care/trash-removal, founded 2017 specifically for KMC military families — now 7 sent total; checked for the Move Clean Perfect-style trust flag and found none. ✅ +1 2026-09-21: K&M Computer Kaiserslautern (PC/notebook sales+repair, Merkurstrasse 49) — now 8 sent total. 1 no-email (Eva's Express housekeeping, Ramstein-Miesenbach — phone/Find-It Guide contact form only). 2026-09-23: searched pest control + IT/computer repair for more depth, found no new email (Patriot Laptops/Landstuhl, pestcontrol24.de/DLK Company — both logged skipped_no_email, phone/Yelp/Google Business only); still 8 sent. ✅ +4 2026-09-25: opened three new home-services sub-niches — Rainbow Farm/Tierpension (pet boarding, Landstuhl, dedicated English site), Wash To Go Kaiserslautern (mobile car detailing + PCS vehicle-inspection cleaning), Inas Umzüge & Transporte (moving, dedicated US-military-Ramstein page, 5.0/36 Google reviews), iPhone Sales and Repair (American Veteran Owned, Landstuhl) — now 12 sent total, tied with legal-business for deepest KMC category. 1 held back (Farm Kennel/Pet Holiday Kennel — email found on own Impressum but evidence too stale to send on confidently, see log.csv). 1 not recommended (KMC Movers and Transport — Bookoo classified ad with personal Yahoo emails, same trust-flag pattern as Move Clean Perfect) |
| education | ✅ +3 2026-09-21: Grace Studio/Ballettschule Kaiserslautern (English-language dance school), Sweeney Irish Dance/Irish Dance Germany (30+-year Irish dance school explicitly welcoming US military children, Landstuhl/Ramstein AB), Loveless Academy of Karate & Kobudo (Okinawa Goju Ryu karate/kobudo since 1982, Kaiserslautern American-featured) — 10 sent. ✅ +3 2026-09-30: Study Rooms (Math/English/German/SAT-LSAT-ACT tutoring, Landstuhl), TanzSportVerein Ramstein e.V. (children's dance club, no German required), Lernstudio Barbarossa Kaiserslautern (tutoring franchise since 1988) — now 13 sent total, second only to restaurants (14). 1 verified-but-not-sent (Sprachschule Aktiv Kaiserslautern — Gmail send failed mid-run, queued to retry first) |
| hbb | 2026-09-21: another full research pass (tutoring, virtual assistant, crafts/Etsy, event planning/balloons, DJ, lactation/doula, pet sitting, cake baking) found nothing new with a genuinely published email — 1 more no-email (KMC Healing Hearts/The SBD Doula). Still 6 sent, confirms this category is at or very near its real ceiling for now (see below) |

2026-10-07: a genuine research-heavy, zero-send day — targeted KMC's
weakest actionable category (home-services, 12 sent) per the 2026-10-06
note, then fell back to real-estate (13 sent) when home-services ran
dry, then spot-checked healthcare/legal-business for any easy wins. Over
50 WebSearch calls across handyman, electrician, gardener/landscaper,
locksmith, self-storage, dry-cleaner, window-cleaner, chimney-sweep,
mover, pet-sitter, physiotherapy, real-estate-broker, and insurance/tax
niches turned up zero leads meeting the publish-own-email bar. Notable
near-misses, all logged (see log.csv for full detail per lead): LBS
Cargo GmbH (moving/assembly, Kaiserslautern) — a search-suggested
info@lbscargo.de failed a direct quoted-string verification (same
false-positive pattern as Hager Dental/Roadhouse Ktown), not used; ITO
Möbeltransport GmbH (75+-year Germany/USA furniture-transport company
with a real Ramstein-Miesenbach branch) — two conflicting emails
surfaced for two different branches, neither clearly Ramstein's own,
held back; K9s in Camo Dog Care (American-owned pet-sitting business
explicitly serving KMC, first pet-sitting lead found) and ImmoTeam Jakob
(Weilerbach real-estate broker explicitly specializing in renting to
Americans) and Meliva Physio Rehab Ramstein (English-language physio
clinic explicitly serving American patients) — all three are strong
fits with zero published email, phone/booking-widget only. Also found
and explicitly NOT recommended: MOVECLEANFIX (Bookoo classified ad,
same trust-flag pattern as Move Clean Perfect/KMC Movers) and a
3-domain Beiladung-Kaiserslautern/Erfolg-Umzug/Kaiserslautern-Umzugsfirma
cluster that looks like a templated SEO moving-broker network rather
than genuine distinct local businesses (same template structure recurs
under "beiladung-kiel" for an unrelated city). Per the never-fabricate
guardrail, **0 emails were sent today** rather than force a send on an
unverified or low-trust address — this is a research-coverage gap, not
an infrastructure failure (WebSearch, Gmail, and GitHub push all worked
normally). Several of today's no-email leads (K9s in Camo, ImmoTeam
Jakob, Meliva Physio Rehab, ITO Möbeltransport) are strong enough fits
to be worth a direct-site/Facebook-page follow-up next run rather than
re-researching from scratch. home-services and real-estate remain KMC's
two weakest categories (12 and 13 sent respectively) — next run should
try a follow-up pass on today's near-misses before opening new ground,
or pivot to another category if those stay dry.
**Next for KMC:** all 9 categories now have real outreach depth —
shopping (15 sent as of 2026-10-06, pushed up from 12 — now tied for
deepest alongside healthcare), healthcare (17 sent as of 2026-10-05,
pushed up from 12), restaurants (14 sent), legal-business (14 sent),
education (14 sent), real-estate (13 sent), home-services (12 sent, now
KMC's weakest actionable category), and hbb (6 sent, shallowest, at/near
its real research ceiling), plus pre-existing automotive.
2026-10-08: a second consecutive zero-send research day, and a more
thorough one than 2026-10-07 — roughly 30 WebSearch calls across
appliance repair, HVAC/heating, tree care/landscaping, roofing,
self-storage, property management/Hausverwaltung, locksmiths, pest
control, bakeries (a Marcus Herbst replacement), dry cleaners/tailors,
pharmacies, childcare/nanny agencies, English-capable driving schools,
and yoga/Pilates studios — found real local businesses in several of
these (K&U Bäckerei, Lambrecht/Stärz heating, CleanTeam Ramstein already
sent) but none with independent evidence of English service AND a
published own-site email; most niches simply returned no matching
business at all. Also followed up directly on 2026-10-07's three
strongest near-misses (K9s in Camo Dog Care, ImmoTeam Jakob, Meliva
Physio Rehab Ramstein) with targeted re-searches — no new email surfaced
for any of them, 2026-10-07's skipped_no_email status stands for all
three. Found one new real-estate lead (Sabrina Hermann, Engel & Völkers
Kaiserslautern/Zweibrücken — English/German/Russian, handles rentals and
sales) and two new education leads (Studienkreis Kaiserslautern,
Schülerhilfe Kaiserslautern) but none publish an email, logged
skipped_no_email. Took another look at French Nails Ramstein (held back
2026-10-06 on a Munich-address location-mismatch concern) — today's
search surfaces the operator as Ina Fritzler at a Kaiserslautern-Erlenbach
studio address, different again from the Munich Impressum name/address,
with no official page to reconcile the two — concern not resolved, still
held back. **0 emails sent today, same as 2026-10-07** — per the
never-fabricate guardrail, this is a genuine two-day research-coverage
gap in home-services/real-estate specifically (WebSearch/Gmail/GitHub all
worked normally both days), not an infrastructure failure. Given two dry
days running in a row on the same two categories, the next run should
seriously consider pivoting away from home-services/real-estate for a
while — e.g. a fresh restaurants pass (2026-09-28 still has unresolved
no-email leads: Restaurant Alexandros, Thai Thai Orchidee, JaMaMaSi
Foodtruck) or an opportunistic healthcare/legal-business/shopping look —
rather than a third day of the same dead-end niches.
2026-10-06 pushed shopping from 12 to 15 (Ramstein Flowers, Stützel
Buchhandlung, American Nail Spa) — shopping was tied for weakest
actionable category (with home-services), and this run's verification
step also caught a real closure (Marcus Herbst Bäckerei, see Known
Issues-style note in the table above) before any email went out, plus two
leads held back on a location/ownership-mismatch concern rather than sent
on weak confidence. **home-services (12) is now KMC's single weakest
actionable category** — the most productive next target, alongside an
opportunistic look at real-estate (13) if it runs dry.
2026-10-05 pushed healthcare from 12 to 17 (Hautarztpraxis Dr. Karin
Claren/dermatology, VetCare Veterinary Clinic Kaiserslautern/first KMC vet
lead, Erlebte Paarberatung/military-couples counseling, American Speech
Therapy/DLZ Ramstein, Psychotherapy Practice Shirlene Oduber) — healthcare
was tied for weakest actionable category (with home-services/shopping),
and after that run was ahead of every other category, including the
restaurants/legal-business/education tie at 14. hbb (6) remains at/near
its documented research ceiling.
2026-10-02 pushed legal-business from 11 to 14 (Rechtsanwältin
Göbelsmann-Schweitzer/family+tenancy law, Kanzlei Schaumlöffel/general
practice, RAAC/accident-insurance coordination) — legal-business was the
weakest actionable category (hbb is lower but near its documented
ceiling), and is now tied with restaurants/education for deepest.
2026-10-01: first action was retrying the 2026-09-30 Sprachschule Aktiv
Kaiserslautern send that failed transiently last run — it went through
cleanly this time with no Gmail errors, confirming Known Issues #4 really
was a one-off blip, not a broken pipe (now 14 education sent total).
Then pushed real-estate from 10 to 13 (United Sponsor Service, TDYHOMES,
Insight Living) — real-estate was the weakest actionable category per the
prior run's note, and is now tied with education for deepest.
2026-09-30 pushed education from 10 to 13 (Study Rooms tutoring/test-prep,
TanzSportVerein Ramstein children's dance club, Lernstudio Barbarossa
tutoring franchise).
2026-09-25 opened three new home-services sub-niches (pet boarding, mobile
car detailing/PCS vehicle cleaning, phone/device repair) beyond the
cleaning/moving/lawn-care/computer-repair wave — see table above for the
4 sent. 2026-09-28 pushed restaurants from 9 to 14 (Italian, Thai, Greek,
a 1981 K-Town cafe institution, and Ramstein-Miesenbach's #1-ranked
restaurant) — restaurants is now KMC's deepest category. 2026-09-29 pushed
shopping from 9 to 12 (an off-base thrift/vintage store, a large American
import grocery store, and an English-spoken optical shop in Landstuhl),
closing most of the gap the 2026-09-28 note flagged. hbb (6) remains at
or very near its real ceiling for this base without a different research
approach (e.g. asking the site owner if any HBB owners have reached out
directly, since that community skews mobile-first and under-indexed on
the open web) — future runs should check it opportunistically but default
to building out education or legal-business (or a fresh restaurants pass,
since 2026-09-28's research still found unresolved leads like
JaMaMaSi/Alexandros/Thai Thai Orchidee worth a follow-up look) rather than
re-running the same dead-end hbb searches. Candy-Shop GmbH
(Ramstein-Miesenbach) is queued as `researched` — its 2014 insolvency
record makes current operating status genuinely unclear, worth a
direct-site/Maps check next run before emailing.
Family Dental Practice/Dr. Hager's own site is still worth a direct look
for a real contact email (search results keep conflating it with an
unrelated Konstanz dentist of the same surname) — not resolved today.
United Sponsor Service (real-estate, Ramstein PCS relocation/sponsorship +
TLA housing) was found 2026-09-23 but not pursued since real-estate is
already deep — still worth a look if that category needs a future refresh.
Dr. Knauss OB/GYN (healthcare, researched 2026-09-24) and Farm Kennel/Pet
Holiday Kennel (home-services, researched 2026-09-25) are both still
queued — worth a dedicated follow-up search/direct-site check next run.
Full coverage is still a long way off, this base needs many more runs.

### Wiesbaden — in progress (started 2026-10-12 run)
Already had before outreach started: nothing (zero Wiesbaden entries in
businesses-snapshot.json — all 17 pre-existing snapshot listings are
Stuttgart/KMC). All 9 categories start from zero.

| Category | Status |
|---|---|
| healthcare | ✅ 1 contacted (Tierdermatologie Dr. Wildermuth — veterinary dermatology, Wiesbaden-Nordenstadt, named on Ramstein AB's own June 2026 Welcome Packet as English-speaking, 4.90/216 reviews — 2026-10-12). 3 no-email (Tiergesundheitszentrum Wiesbaden-Bierstadt — English per reviews; felmo Mobiler Tierarzt — English listed on directory; Lisa Rae Francis MSW LICSW — American English-speaking therapist, strong fit, no contact found). 1 more researched 2026-10-15 (Zahnarztpraxis Dr. Deitermann & Dr. De Sanctis — English-listed dentist, but registered under postal code 55246/Mainz-Kostheim despite one directory mislabeling it Wiesbaden — same location-mismatch pattern as taxpatation/Dr. Knauss, not pursued). ✅ +4 2026-10-28: Cranbury Counseling/Sarah Cranbury LCSW (Army Reserve captain + LCSW running a private practice explicitly for military-connected Americans in Wiesbaden since 2014 — resolves the 2026-10-21 no-email entry via her own site's Contact page, cranburycounseling.org, not a third party), Engemann & Wüst Logopädische Praxisgemeinschaft (speech therapy, two Wiesbaden locations, own English page states real experience with English-speaking patients + therapy in English on request), Chiropraktik Zentrum Wiesbaden/Hanna Fröhlich (Goldgasse, full English-language site including its own /en/contact page), Andrea Hillenbrand Psychologische Psychotherapeutin (Wiesbaden-Nordenstadt, English listed as an offered language on the official Hessen psychotherapist-chamber directory, TRICARE historically accepted per therapie.de) — now 5 sent total, Wiesbaden's new deepest category, ahead of education/hbb (3 each). All 4 found via a broader English-speaking-provider sweep (therapist/counselor, chiropractor niches) rather than the four already-exhausted stuck categories. 1 more no-email (BaseResidences — furnished apartments explicitly marketed to U.S. military near Clay Kaserne, replies in English within one business day per its own site, but no email found anywhere, contact-form only; real-estate, worth a follow-up) |
| hbb | ✅ +1 2026-10-13: Stacey Brenner Photography (newborn/wedding/family, American photographer based in Wiesbaden, own live site + active Facebook/Instagram independently confirmed beyond the directory source) — now 3 sent total. 1 held back (Four Twigs Photography/Hillary & Nick Chopp — same official HBB directory source, but a conflicting blog mention suggests the family may have relocated to Honolulu, HI since the directory was published; logged `researched`, worth a direct-site check next run before sending). 3 more held back 2026-10-14 (Homemade by Gia, Ksal Beauty and Spa, Angel Face Beauty Studio — directory-only, no independent corroboration). Re-checked 2026-10-15: still no Facebook/site for Homemade by Gia; Ksal's directory-listed Wix site (ksalbeautyandspa.wixsite.com) could not be independently confirmed either — both remain held back. 3 further directory entries found 2026-10-15 (Humble Lion Leather, LiNi Jewelry, The Bread Library — handicrafts/baking categories) have the same uncorroborated-directory-only gap, also held back |
| real-estate | ✅ NEW send 2026-10-13: AS Immobilien Wiesbaden (Arthur Schultek) — operating since 2012, explicit focus renting to US citizens/expats in Wiesbaden/Mainz/Rheingau, email resolved from the 2026-10-12 no-email entry via the owner's own signed Trustpilot reply, 4.5/5 across 13 reviews. 1 no-email remains (Engel & Völkers Wiesbaden — English listed, contact-form only). 1 strong-English-evidence near-miss found 2026-11-26 (Wagner Immobilien, Hauberrisserstr. 15A — multiple reviews explicitly call it "your specialist for rentals to Americans in Wiesbaden", 4.79/5 across 476 reviews — but its only email, info@makler-wiesbaden.de, surfaces only on a company-branded JotForm and a direct site: search of makler-wiesbaden.de itself returns zero indexed pages, so held back pending a direct browser confirmation of that domain) |
| education | ✅ 3 contacted (Obermayr Europa-Schule Campus Stauferland — bilingual German/English/Spanish immersion primary school, ~44-50% of lessons in English, officially listed on the City of Wiesbaden's own school guide, email on the school's own obermayr.com domain — 2026-10-13; Frankfurt International School/Wiesbaden Campus — established English-medium Preschool-Grade 8 international school in Naurod, ~215-220 students, confirmed current via a Feb 2026 principal-search brief, email on the school's own fis.edu domain — 2026-10-15; Rosenkindergarten (Obermayr) — distinct kita/preschool unit of the same Obermayr organization as Europa-Schule but a different address/age-group/registration contact, bilingual-English focus since 1992, email kita@obermayr.com — 2026-10-16), still Wiesbaden's deepest category |
| restaurants | 6 no-email found (Hacienda, Casa Azteca, Indian Palace, Thai Banyan, Chillers American Diner & Bar, Street Burger — all real, findable, several with Stars and Stripes coverage, none with a published email/working site found yet) plus the 2 found 2026-10-09 (Chateau Kefraya, Baeckerbrunnen) — 8 total no-email leads logged, strongest category by lead count but zero sent so far. Dedicated email-finding follow-up 2026-10-15 found Chateau Kefraya's own domain (chateau-kefraya.de) but still no email on it; no new email for any of the other 7 either — all 8 remain no-email. 2 more found 2026-10-19 (Daeli's Pizzeria To Go — explicitly described as English-customer-friendly, no contact at all found; Pizza Punto IT — weaker evidence, one reviewer's incidental English-menu mention, no contact found) — now 10 no-email leads, still zero sent |
| legal-business | ✅ NEW send 2026-10-19: KERN Global Language Services (Wiesbaden office) — certified/sworn translation agency at Wilhelmstrasse 18, operating since 2001, part of the nationwide ISO-certified KERN AG network, own-site email (kern.wiesbaden@e-kern.com) — same translator-agency fit as KMC's Salusso Translations/Fachübersetzungsdienst Kaiserslautern, opens Wiesbaden's legal-business category. 1 researched (Desch Thorsten Rechtsanwalt — has a published email but English-service fit unconfirmed, held back; re-checked 2026-10-15, still unconfirmed either way), 1 more researched 2026-10-13 (MTR Legal Wiesbaden — dedicated English-language/German Desk page for Wiesbaden, general firm email found but no Wiesbaden-specific address/email and reads as a larger corporate-client firm, held back pending a clearer fit), 1 no-email (Bechstein Versicherungsmakler — explicitly multilingual incl. English). 4 more no-email 2026-10-19 (Jessica Schwerdt and Ursula Weddig — both Wiesbaden family-law attorneys with English listed, no email/own site found; Smarter Finance 24 GmbH/Smarter Investment — US-citizen-focused financial broker with a dedicated Wiesbaden marketing page but no real company site/contact found; Erik M. Eisenberg/Kanzlei Eisenberg — traffic-law attorney, email only ever surfaced on a 2022 Army referral-list PDF, never his own site, and English service unconfirmed, so not used on two separate guardrails). 1 more researched (Mirascon Insurance Agency — already sent in KMC, no distinct Wiesbaden-office contact found despite the company's own claim of agencies at every major German base). ✅ +3 2026-12-04: Notar Dr. Ioannis Lymperidis (Abeggstrasse 30, English confirmed via the official Bundesnotarkammer registry, own-domain email sekretariat@lymperidis.de), Sascha Mertes/Mertes & Lauff Rechtsanwälte + Notare (Frankfurter Strasse 17g, same registry-English standard, info@mertes-lauff.de), Alphatrad Wiesbaden (Klingholzstrasse 7, certified English-German sworn-translator agency, wiesbaden@alphatrad.de) — now 4 sent total, Wiesbaden's 2nd-deepest category behind healthcare (5), ahead of education/hbb (3 each). 1 no-email (Notar Jens Bornemann — same registry-English standard, Frankfurter Strasse 8, no email found anywhere). |
| automotive | Not literally at zero: 3 of the pre-existing snapshot listings (The Used Car Guys - Ramstein, The Used Car Guys - Kaiserslautern, American Business Center) already list Wiesbaden among their served base areas, so Wiesbaden automotive has baseline coverage from multi-base businesses even with no Wiesbaden-specific send yet. 2 no-email leads (Autohaus Haese GmbH — Volvo/Lotus/Nissan dealer across 3 Wiesbaden/Mainz-Kastel sites, found 2026-10-13; its info@autohaus-haese.de surfaced 2026-10-14 but only on AutoScout24 mirrors, never its own site, so still not used. Military AutoSource/MAS Wiesbaden — found 2026-10-14, explicit US-military-market dealer with a multi-year Stars and Stripes "Best of Germany" award history, but no Wiesbaden-specific contact found and a weaker small-business fit as a large pan-European franchise) — still no viable Wiesbaden-specific send |
| shopping | NEW: dedicated research pass 2026-10-14 — 3 no-email/unresolved leads (The American Store/theamericanstore.de — apparent Nuernberg location mismatch, not pursued; KFI Store/kfi-store.de — Wiesbaden location unconfirmed, possibly the same brand as KMC's already-sent KFI Kaufhaus fuer Import under a different domain; City-Bike Wiesbaden — 2017 review confirms English-language service but no email found). Zero sends — see 2026-10-14 verification-log note for the full account of niches tried (grocery import, bookstore, tailor, pet store/vet, nail salon, optician, furniture, bike, computer repair, secondhand/vintage). 1 more no-email 2026-10-19 (Optik Litsch — independent optician since 1974, English+French explicitly listed, no email/own site found) |
| home-services | 2 no-email found 2026-10-13 (Transport Klose GmbH — 75+-year Wiesbaden mover explicitly listing English, email only ever found on third-party directories, never on transport-klose.de itself, so not used per the never-fabricate guardrail — re-confirmed via a different third-party directory 2026-10-14, still not used; I.D Handyman — strong English-speaking PCS-fit handyman/removals crew per its findenglish.de directory profile, no own-site/email found, re-checked 2026-10-14 with no new result). 1 more researched 2026-10-15 (RelaxStay24 GmbH — furnished Wiesbaden/Mainz short-/long-term apartments with a published booking@relaxstay24.com email, but Frankfurt-headquartered and marketed mainly to construction/trade corporate housing, not a military-family-specific fit — held back). 2 more no-email 2026-10-19 (Zapf Umzüge AG — nationwide mover advertising English coordinators, but no Wiesbaden branch confirmed at all; AJK Cleaning — PCS-fit move-in/move-out cleaning, but only English-language CTA buttons on an otherwise German site, weak English-service evidence, and no email found) |

**2026-10-19:** opened Wiesbaden's legal-business category (previously 0
sent, the same as automotive/home-services/restaurants/shopping) after
~25 WebSearch calls across Steuerberater, Rechtsanwalt, Versicherungsmakler,
and translator/notary niches: KERN Global Language Services' Wiesbaden
office — a certified-translation agency with its own published email on
its own domain, the same business type that already succeeded twice in
KMC (Salusso Translations, Fachübersetzungsdienst Kaiserslautern) — cleared
the bar and was sent. Everything else tried today (2 family-law attorneys,
a US-focused financial broker, a traffic-law attorney whose email only
ever surfaced on a 2022 Army referral PDF never his own site, a nationwide
mover with no confirmed Wiesbaden branch, an optician, a dental practice,
2 pizzerias, and a cleaning service) turned up real, named businesses but
no genuinely published own-site email or (for the cleaning service) strong
enough English-service evidence — see log.csv for the full list. This is
the same research-depth-gap pattern documented repeatedly since
2026-10-07/08/09 (KMC) and 2026-10-14/15/16 (Wiesbaden), not an
infrastructure failure — WebSearch and Gmail both worked normally, and the
one lead that did clear the bar was sent without issue. automotive,
home-services, restaurants, and shopping all remain at 0 Wiesbaden-specific
sends (automotive has baseline coverage only via 3 pre-existing multi-base
listings) — this now spans six runs (10-13 through 10-19) where those four
categories keep surfacing real businesses but essentially never a published
email. Worth escalating to the site owner per the standing recommendation:
ask whether any Wiesbaden business owners have reached out directly to
list themselves, since search-only methodology appears to be at or near
its practical ceiling for automotive/home-services/restaurants/shopping
simultaneously, the same conclusion already reached for KMC's hbb category.
**Next for Wiesbaden:** 2026-10-15 pushed education from 1 to 2 (Frankfurt
International School/Wiesbaden Campus) after a wide, mostly-dry research
pass across restaurants (the no-email backlog), real-estate, legal-business,
automotive, home-services, healthcare, and hbb — roughly 20 WebSearch calls
turned up real, named businesses in nearly every niche tried (Wagner
Immobilien explicitly serving US military families, RelaxStay24's furnished
apartments, a Mainz-Kostheim dentist, several more HBB-directory entries)
but only FIS Wiesbaden cleared the publish-own-email-plus-fit bar; see
log.csv for the full held-back/no-email list. education is now Wiesbaden's
deepest category (2), ahead of hbb (3 sent, but research-ceiling-adjacent
like KMC's hbb) and healthcare (1). restaurants still has the deepest
no-email backlog (8 leads; today's follow-up found Chateau Kefraya's own
domain but still no email on it) and remains worth a renewed attempt if a
fetch-capable path ever opens, since search alone keeps finding the
businesses but not their contact pages. real-estate (1 sent) gained two
strong-fit-but-no-email entries today (Wagner Immobilien, RelaxStay24) worth
revisiting. Four Twigs Photography (hbb) is still worth a direct
fourtwigs.com read to resolve the Wiesbaden-vs-Honolulu location conflict.
Next run: either a direct-site-read follow-up on today's strongest
no-email near-misses (Wagner Immobilien, Chateau Kefraya, Autohaus Haese)
if a fetch-capable path opens, or a fresh pass on a not-yet-tried
Wiesbaden niche (e.g. English-speaking physiotherapy, dry cleaners,
or a second real-estate agent) given shopping/automotive/home-services
have now run dry across three runs in a row.
**2026-10-16:** another wide, mostly-dry research pass (~45 WebSearch
calls) across physiotherapy, dry cleaners/tailors, a second real-estate
agent, legal-business/tax, automotive, restaurants (direct follow-ups on
Chateau Kefraya/Chillers/Street Burger), hairdressers, driving schools,
preschools, computer repair, music schools, orthodontists, tutoring,
personal training, and pet grooming — one send cleared the bar:
Rosenkindergarten (Obermayr), a distinct bilingual kita/preschool unit of
the same Obermayr organization already sending Europa-Schule Campus
Stauferland, but at a different address with its own registration contact
and age group (same multi-location-same-brand precedent as KMC's
Chiropractic/Chiropraxis White) — pushes education to 3 sent, still
Wiesbaden's deepest category. Two directory-sourced hbb leads (LiNi
Jewelry, Humble Lion Leather) and one shopping lead with a found-but-
weak-fit email (Juwelenkind, a general designer-jewelry brand with no
English/American-customer signal) were held back rather than sent on
thin confidence — see log.csv. Follow-ups on 2026-10-12's Wagner
Immobilien near-miss and the Autohaus Haese/Chateau Kefraya near-misses
again found only third-party-directory or no contact at all, status
unchanged. automotive, home-services, legal-business, restaurants, and
shopping all remain at 0 sent despite real, named businesses turning up
in nearly every niche tried — this now spans four runs (10-13 through
10-16) where those categories keep surfacing real businesses but not
published emails. Worth considering next run: asking the site owner
whether any Wiesbaden business owners have reached out directly (same
question already raised for KMC's hbb ceiling), since search-only
methodology may be close to its practical limit for several Wiesbaden
categories simultaneously.
**2026-10-20: a fifth dry run for Wiesbaden's four weakest categories,
and the first day this base went a full run with zero sends.** ~18
WebSearch calls deliberately tried niches not yet exhausted in prior
runs — automotive (Fahrschule/driving school, Kfz-Werkstatt/auto repair),
home-services (pest control, HVAC, gardening/landscaping, handyman,
self-storage, locksmith), restaurants (sushi, a dedicated Stripes Europe
search), shopping (florist, toy store), healthcare (physiotherapy,
dentist), real-estate (a second agent beyond Wagner/AS Immobilien), and
legal-business (a Steuerberater/tax-advisor pass) — plus tried an
official-directory angle (findenglish.de, a USAG Wiesbaden off-post
business list) that worked well for hbb, which turned up nothing new for
Wiesbaden specifically. Every niche either found no business at all or
found one with no genuinely published own-site email; the three
closest near-misses (Mr. Smart Repair — first Wiesbaden automotive lead
with actual English-service evidence, but phone-only; a possible
English-speaking agent "Nessler" at an address only confirmable as
Koppenhoefer Immobilien GmbH; Dr. Stefan Gerhardt, a dentist who'd be an
exceptional fit — former US Army dentist, ADA member — but who could not
be independently confirmed to still exist via two separate searches) are
logged in log.csv for a follow-up rather than acted on. Per the
never-fabricate/never-send-on-weak-confidence guardrails, **0 emails
were sent today** — a research-coverage gap, not an infrastructure
failure (WebSearch, Gmail, and GitHub push all worked normally; Gmail and
GitHub were simply never reached because nothing cleared the bar to
send). This is now five runs (10-13, 10-14, 10-16, 10-19 partially, and
10-20 fully) where automotive/home-services/restaurants/shopping have
stayed at 0 Wiesbaden-specific sends despite wide, varied search effort.
**Recommendation, now stronger than before:** search-only methodology
appears to have hit a genuine ceiling for these four Wiesbaden categories
specifically (vs. education/hbb/healthcare/real-estate/legal-business,
which have all found at least one sendable lead) — the next run should
strongly consider either (a) asking the site owner whether any Wiesbaden
business owners have reached out directly to list themselves, since the
same recommendation has now been raised three times without action, or
(b) pivoting primary effort to a not-yet-tried Wiesbaden niche entirely
outside what's been tried (e.g. driving instructors via a different
search angle, a second translator/notary, or furniture/moving-adjacent
PCS services), or (c) opening Bavaria (next in priority order, fully
unstarted) in parallel rather than a sixth consecutive dry day on the
same four categories.

**2026-10-30: an 8th consecutive Bavaria zero-send day, and Wiesbaden's
hardest four categories now span roughly 13 run-days dry.** ~28 WebSearch
calls in two parts, each deliberately trying angles not yet exhausted.
Part one (Bavaria) tried a franchise-branch angle — large German tutoring
and music-school chains (Schülerhilfe, Studienkreis, Lernstudio Barbarossa,
a generic Musikschule Ansbach search) that have hundreds of branches
nationwide, on the theory that one might have an Ansbach location the way
Lernstudio Barbarossa Kaiserslautern worked for KMC (2026-09-30) — found no
Ansbach/Grafenwöhr/Vilseck branch for any of them. Also re-tried
English-speaking dentists (Ansbach/Grafenwöhr/Vilseck — none confirmed),
Von Poll/Engel & Völkers Ansbach (same redacted-contact status as
2026-10-22), and a USAG Ansbach MWR personal-trainer roster / military-spouse
fitness-coach search (no current Ansbach-based match, only a decade-old
article about a different spouse). Part two (Wiesbaden) tried a
German-law-Impressum angle on 4 of the restaurant no-email backlog's
strongest leads (Chillers, Chateau Kefraya, Street Burger, Thai Banyan) —
no Impressum/email surfaced for any of them — plus fresh niches (tailor,
American import grocery, doula/midwife, osteopath/physiotherapist, American
bakery/cafe, vet, florist, driving school, German-for-English-speakers
tutor, notary). Three concrete near-misses were found and held back rather
than sent: Blumenhaus Inge (Erbenheim florist, genuine own-domain email, but
the only English signal is a templated delivery-platform page shared by
many florists — not independent evidence of English-speaking staff, same
guardrail as Theodora's Beauty Experts); Wellness in Practice (a reviewer
explicitly calls practitioner Benjamin an English speaker — the strongest
English-evidence signal found all day — but Setmore-booking-only, no email);
and a September-2023 US Army Wiesbaden notary list (Delia Reinders, a
genuine own-domain email, but the list is 3 years stale and never states
English service, same guardrail as the May-2020 Ansbach sworn-translator
list). **0 emails sent today, across all three base areas worked** — a
continuation of the documented research-coverage gap, not an infrastructure
failure (WebSearch, Gmail, and GitHub all would have worked normally;
Gmail/GitHub were never reached because nothing cleared the bar to send).
This run independently re-confirms, via its own ~28 fresh queries across
genuinely new angles (franchise branches, Impressum pages, several
niches untried until today), the same ceiling flagged repeatedly since
2026-10-07 — the standing recommendation to the site owner (ask whether any
Bavaria/Wiesbaden business owners have reached out directly to list
themselves, and/or whether a fetch-capable research path could be opened to
resolve the now-substantial pile of near-misses blocked only by an
own-site-indexing gap) is repeated here with the full weight of today's
independent confirmation behind it. Verification sweep: skipped again
today — every one of the 17 snapshot businesses has a verification-log
check dated 2026-08-28 through 2026-09-02, all still well under the ~90-day
re-check window (oldest is ~63 days old as of today); none are due until
late November at the earliest.

**2026-10-27: a fifth consecutive Bavaria zero-send day, and Wiesbaden's
hardest four categories remain at 0 sends too.** ~27 WebSearch calls in
two parts. Part one targeted Wiesbaden's four stuck categories
(automotive, home-services, restaurants, shopping) with niches not yet
exhausted — Kfz-Werkstatt/Autowerkstatt, tire shops, electricians,
gardeners/Landschaftsbau, a fresh English-menu restaurant search, bakeries,
phone/computer repair, and driving schools/license-conversion — every
query returned either generic job-listing/directory noise with no named
business, or named businesses (several Wiesbaden phone-repair shops, 2
driving schools) with no English-service evidence and no email anywhere;
the closest-to-useful find, a 2016 Stars and Stripes piece on the AAFES
Mainz-Kastel garage closure, is a decade stale. Part two tried a new
angle for Bavaria — looking for a KMC-style dedicated TLA/TDY furnished-housing
operator (found only Airbnb/monteurzimmer-style rooms, not a dedicated
agency), checking the "Welcome to the Bavarian Military Community"
advertiser guide and a Mission:Milspouse Ansbach page for a ready-made
English-speaking business list (the guide is a plain advertiser index with
no language tags; Mission:Milspouse named two new Ansbach restaurants,
Maharaja and China Thai Wok, but neither has an email or website), and
followed up directly on four of the standing near-misses across both bases
(HomeRent Ansbach, Tierarztpraxis Dr. Landgraf Ansbach, ExpatTax LLC
Wiesbaden, Tierarztpraxis Dr. Birgit Weigl Vilseck) plus three Wiesbaden
HBB-directory photographers (Amyleanna's, Four Twigs, Belle Vie) — every
one resolved to the exact same third-party-only-contact or
no-independent-corroboration outcome as its last check, no new information
either way. **0 emails sent today** — a continuation of the
research-coverage gap flagged and escalated on 2026-10-26, not an
infrastructure failure (WebSearch, Gmail, and GitHub all would have worked
normally; Gmail/GitHub were never reached because nothing cleared the bar
to send). This is now a 5th consecutive dry day for Bavaria and roughly an
11th day where Wiesbaden's automotive/home-services/restaurants/shopping
categories have stayed at 0 sends despite wide, varied search effort
across two base areas. The 2026-10-26 recommendation to the site owner
(ask whether any Bavaria/Wiesbaden business owners have reached out
directly, and/or whether a fetch-capable research path could be opened)
stands unchanged and unactioned — worth repeating clearly in today's
run summary rather than silently re-trying the same search-only ceiling a
sixth time.

**2026-11-02: a 9th consecutive Bavaria zero-send day, and Wiesbaden's
hardest four categories remain dry too — no infrastructure change to
report.** Re-confirmed Known Issues #1 still applies via a direct WebFetch
test to ansbach-maharaja.de (failed with `getaddrinfo ENOTFOUND`, same
result as 2026-10-23's dr-landgraf.de test) before researching. ~28
WebSearch calls in two parts. Part one tried Bavaria niches not yet
exhausted: Steuerberater/tax advisor, optician/optometrist, pet grooming,
IT/computer repair, English-speaking driving schools, hairdressers
(surfaced a reportedly-English "Stroell's Hairteam" in Vilseck per a
military-spouse guide, but no trace of the business under that name in
any directory — likely a misremembered name, not resolved), bilingual
preschools, a military-spouse photographer, music tutors, and American
bakery/cafe/catering — every query found either no named business at all
or a real one with no English-service evidence and no published email.
Also found a third-party-only candidate email for the standing Maharaja
Restaurant (Ansbach) near-miss (maharajansbach.fleksa@outlook.com via
Ortsdienst) but its claimed own domain, ansbach-maharaja.de, is
unreachable from this sandbox and the email was never independently
confirmed as published there — held back on the same guardrail as
Hager Dental/dr-landgraf.de. Part two pivoted to KMC's two weakest
categories (home-services 12, real-estate 13) and Wiesbaden's four
stuck categories with fresh niches (nanny/babysitting, mobile pet
grooming, furniture-assembly handyman, corporate furnished housing,
window/gutter cleaning for KMC; dry cleaner/tailor, computer/phone
repair, pet store/grooming, American diner/sports-bar for Wiesbaden).
One genuine new strong-fit near-miss surfaced: Delorme Goldberg
Tierarztpraxis (Landstuhl + Kaiserslautern), a multilingual veterinary
practice with its own English-language site section — but no email
found anywhere despite repeated targeted searches, logged
`skipped_no_email`. Apartmenthaus Kaiserslautern (explicitly
English/German/Russian-language furnished apartments) was also found
but has no own site or email, only booking-platform listings. **0 emails
sent today, across all three base areas worked** — a continuation of the
long-documented research-coverage gap, not an infrastructure failure
(WebSearch worked normally for all ~28 calls; the one direct WebFetch
test failed exactly as Known Issues #1 predicts; Gmail/GitHub were never
reached because nothing cleared the publish-own-email bar). This is now
a 9th consecutive Bavaria dry day and extends Wiesbaden's
automotive/home-services/restaurants/shopping dry streak further. The
standing recommendation to the site owner — ask whether any
Bavaria/Wiesbaden business owners have reached out directly to list
themselves, and/or whether a fetch-capable research path could be opened
to resolve the now-large pile of near-misses blocked only by an
own-site-indexing gap (dr-landgraf.de, tierarztpraxis-weigl.de,
ansbach-maharaja.de, delorme-goldberg.de, ruempelmeister.de, among
others) — stands unchanged and is repeated here rather than re-running
the same search-only ceiling indefinitely.

**2026-12-04: 3 Wiesbaden legal-business sends, after a dry 4th Spangdahlem/Trier
research day redirected the day's budget.** Started on Spangdahlem/Trier (the base
with the least cumulative research of any open area) — ~13 WebSearch calls across
education (Studienkreis Bitburg, Schülerhilfe Trier, Lernstudio Barbarossa Trier —
the last also flagged for negative contract-dispute reviews, a trust concern on top
of the missing email), healthcare (3 Bitburg/Trier vet practices, none with English
evidence or an email), and home-services (Die Putzameisen Trier, Move-in
Umzug/Transport) all came back dry — the same own-site-email/English-evidence gap
documented for this base since 2026-11-12. Pivoted to Wiesbaden's legal-business
category (1 sent before today) and found 2 more English-confirmed notaries via the
same official-Bundesnotarkammer-registry evidence standard already used successfully
for KMC/Hohenfels/Spangdahlem: Notar Dr. Ioannis Lymperidis (sekretariat@lymperidis.de)
and Sascha Mertes/Mertes & Lauff (info@mertes-lauff.de) — a third notary, Jens
Bornemann, has the same registry-confirmed English but no findable email, held back.
Also sent Alphatrad Wiesbaden (wiesbaden@alphatrad.de), a certified English-German
sworn-translation agency, the same category fit already successful for KERN/
Fachübersetzungsdienst/Trusted Translations elsewhere. Elena Lisle/Engel & Völkers
Wiesbaden (real-estate) and Simone Schmidt Steuerberaterin (legal-business) were
tried and held back — same standing E&V contact-form-only pattern, and no English
confirmation for Schmidt respectively. legal-business is now Wiesbaden's 2nd-deepest
category (4 sent) behind healthcare (5). Verification sweep: skipped today — the
snapshot's 2nd full 90-day rotation finished 2026-12-02, so all 17 entries are still
fresh (9-79 days old), nowhere near due again until ~2027-02-24. **Next for
Wiesbaden:** real-estate (1 sent) and automotive/home-services/restaurants/shopping
(0 Wiesbaden-specific sends each, the long-documented 4-category ceiling) remain the
weakest; **next for Spangdahlem:** home-services, healthcare, restaurants, shopping,
automotive, education, and hbb all remain at 0 Spangdahlem-specific sends after 4
research days — worth trying a direct-site-read follow-up on today's near-misses if
a fetch-capable path ever opens, otherwise this base may be approaching the same
documented ceiling as Baumholder/Garmisch.

### Bavaria bases — first exploratory pass 2026-10-21
Already had before outreach started: automotive baseline via pre-existing
multi-base snapshot listings (The Used Car Guys - Grafenwöhr, plus Spangdahlem/
Ramstein/Kaiserslautern/Stuttgart sister locations that don't specifically
cover Ansbach/Vilseck/Illesheim). All 9 categories otherwise start from zero.

**2026-10-21:** opened Bavaria (Grafenwöhr, Vilseck, Ansbach, Illesheim) after
a sixth Wiesbaden run (healthcare/real-estate/legal-business niches not yet
tried: pediatrician, pharmacy, dermatologist, psychiatrist/psychologist,
Engel & Völkers, notary, PCS relocation agency, Steuerberater) again found
real businesses but no genuinely sendable lead — see the Wiesbaden table
above for the full list. ~15 more WebSearch calls across Bavaria (TLA/rental
agencies, restaurants, vets, translators, physiotherapy, tax advisors,
American import stores, HBB directory) found several strong-fit near-misses
(HomeRent Immobilien Ansbach's explicit multi-language English-speaking
staff; Hotel-Restaurant Böhm literally gate-adjacent to Grafenwöhr Training
Area and Stripes-covered as catering to Americans; three English-speaking
vets sourced from USAG Bavaria's own host-nation vet list; two sworn
translators from USAG Ansbach's own certified-translator list) but none
cleared the publish-own-email-plus-current-operation bar — see log.csv for
the full account of why each was held back (third-party-only email, no
indexed own domain, or a 5-6-year-old source with no current confirmation).
**0 emails sent today, across either base area** — a genuine, unusually
deep research-coverage gap (WebSearch/Gmail/GitHub all worked normally;
Gmail/GitHub were never reached because nothing cleared the bar to send),
not an infrastructure failure. This is now a 6th consecutive dry day for
Wiesbaden's hardest categories and a 1st dry day for Bavaria.
**Next for Bavaria:** several of today's near-misses are worth a direct
follow-up before researching fresh ground — HomeRent's own homerent.de site
(to see if a non-monteurzimmer contact email exists), Tierarztpraxis Weigl's
own domain (tierarztpraxis-weigl.de, unexpectedly not indexed at all today),
and a phone-based ask to ExpatTax LLC Wiesbaden/Karin Bauerfeind/Eva Vasel
for a current email. Also worth trying: Illesheim specifically (not yet
searched at all today), a USAG Ansbach-specific HBB directory (none found
today, unlike Wiesbaden's), and English-speaking real-estate/insurance
agents via a direct Von Poll/Engel & Völkers Ansbach-office query.

**2026-10-22: a second consecutive zero-send day for Bavaria, and the
deepest single-day research effort yet (~40 WebSearch calls).** Followed up
on every one of 2026-10-21's recommendations plus opened fresh ground:
Illesheim itself turned up no businesses at all beyond Wikipedia/Army
background (its practical draw area is Ansbach, ~15 miles away); the USAG
Ansbach HBB directory does not exist (confirmed only an application-form
process, unlike Wiesbaden's published PDF directory); HomeRent's own
homerent.de still never surfaces an email beyond the third-party
monteurzimmer.de-only address; Tierarztpraxis Weigl's own domain was
unindexed for a second run in a row. Fresh niches tried today — Ansbach
Steuerberater/tax advisors, auto repair shops, American import/grocery
stores, movers/cleaners, tailors, hair salons, chiropractors/physio,
Engel & Völkers and Von Poll Ansbach (the latter has an English-language
site and a named managing partner, Florian Wittmann, but every email is
redacted across von-poll.com and directory mirrors), a sworn-translator
database check (no current Ansbach/Illesheim-area entry found, only the
same stale May-2020 list already logged), and 3 more English-speaking
restaurant candidates sourced from Stars and Stripes/Wanderlog (Mama's
Fresh Streetfood Co., Zum Stich'n, Zum Südlager Burger Bar) — all turned up
real, named businesses but not one genuinely published own-site email that
would clear the bar to send. A side pass on Tierarztpraxis Dr. Landgraf
(Ansbach) looked promising at first (English listed, a plausible own-domain
email) but the email traces only to a third-party directory, never
dr-landgraf.de itself, so it was declined on the same never-confirmed-
on-own-site guardrail used for Hager Dental/Roadhouse Ktown/Transport
Klose/Autohaus Haese. A few Wiesbaden near-misses were also re-tried
(Jessica Schwerdt, AllDent Zahnzentrum, Mr. Smart Repair) with no change in
outcome. **0 emails sent today, same as 2026-10-21** — WebSearch, Gmail, and
GitHub all worked normally; Gmail/GitHub were simply never reached because
nothing cleared the publish-own-email-plus-current-operation bar. See
log.csv for the full per-lead account.
**Recommendation, now spanning all three non-Stuttgart base areas
simultaneously:** Bavaria (2 dry days), Wiesbaden (6+ dry days across its
4 hardest categories), and even KMC's last few categories have all reached
a point where search-only methodology keeps finding real, named businesses
but only rarely a genuinely published own-site email. Several near-misses
across all three base areas now depend on a direct site visit or a phone
call to resolve (dr-landgraf.de, tierarztpraxis-weigl.de, Von Poll Ansbach's
contact form, ExpatTax LLC Wiesbaden) rather than another round of the same
search queries. Worth raising with the site owner: (a) whether a
fetch-capable research path could ever be opened for this sandbox, since a
growing list of leads are blocked only by an indexing/third-party-directory
gap rather than a real absence of a published email, and (b) whether any
business owners in Bavaria/Wiesbaden have reached out directly to list
themselves, since that would unblock categories search alone cannot reach.

**2026-10-23: a third consecutive zero-send day for Bavaria, and a
re-confirmed WebFetch test.** Before researching, this run tested whether
a fetch-capable path had opened (the standing blocker behind dr-landgraf.de,
tierarztpraxis-weigl.de, and roughly a dozen other near-misses across all
three base areas) by attempting a direct WebFetch to www.dr-landgraf.de -
it failed with `getaddrinfo ENOTFOUND`, confirming the sandbox's egress
allowlist still blocks arbitrary external domains exactly as Known Issues
#1 describes. Treat that constraint as still fully in force. Research then
deliberately targeted Bavaria's four still-untouched categories
(home-services, shopping, education, hbb) via ~15 WebSearch calls -
confirmed no USAG Ansbach HBB directory or welcome-packet business list
exists (consistent with 2026-10-22's finding) and found no single named
Bavaria business in any of the four categories with a genuinely published
own-site email. Shifted to Wiesbaden's hardest categories next (~15 more
calls: dentists/physiotherapy for healthcare depth, automotive, home-services
movers/cleaners, a findenglish.de-style directory check, and direct
Facebook/Instagram-specific follow-ups on the restaurants no-email backlog
and three held-back HBB Directory leads) - two new named dental practices
surfaced (Zahnarztpraxis Dr. Frank Thoese, Praxis Dr. Petra Achenbach, both
explicitly English-listed) but neither publishes an email anywhere found,
and every follow-up (Wagner Immobilien, ABC Travel Service, K9s in Camo Dog
Care, Amyleanna's/Belle Vie/LiNi Jewelry corroboration) reconfirmed its
prior status rather than resolving it. **0 emails sent today across any
base area** - WebSearch, Gmail, and GitHub all worked normally; Gmail/GitHub
were simply never reached because nothing cleared the publish-own-email bar.
This is now an 8th+ day across the three non-Stuttgart base areas combined
where search-only methodology is hitting the same wall - the (a)/(b)
recommendation above is now strong enough to put directly to the site
owner rather than keep re-raising it in this file.

**2026-10-26: a fourth consecutive zero-send day for Bavaria, and
continuation of Wiesbaden's dry streak — escalated to the site owner this
run per 2026-10-23's note.** ~19 WebSearch calls targeted niches genuinely
not yet tried in either base: for Wiesbaden, English-speaking driving
schools, dry cleaners, hair salons/barbers, locksmiths, movers (a Zapf
Umzüge Wiesbaden-branch follow-up — only Berlin/Mannheim branch emails
found, no Wiesbaden branch confirmed), and physiotherapy (Andreas Rohde
Praxis — rare case of an own-domain+email practice, but zero English-service
evidence found, held back on that guardrail alone); for Bavaria, bakeries,
pharmacies, chiropractors, handymen, a USAG Ansbach welcome-packet/business-
list re-check (confirmed a third time none exists), and branch follow-ups
on three chains already sending elsewhere (KERN Global Language Services —
Nuremberg listed among locations but no branch-level contact; MIRASCON —
confirms "an agency at every major base" claim but no Grafenwöhr/Ansbach/
Vilseck address surfaced; Military AutoSource — a Vilseck On Base listing
exists but its email/phone are masked in every directory result, logged
`skipped_no_email`). Also confirmed findenglish.de's own directory does not
cover Wiesbaden or Ansbach at all. Every niche either found no business or
found one without a genuinely published own-site email plus confirmed
English service — a research-coverage gap, not an infrastructure failure
(WebSearch worked normally for all 19 calls; Gmail/GitHub were never
reached because nothing cleared the bar to send). **0 emails sent today.**
Per 2026-10-23's own recommendation, this run is flagging the (a)/(b)
question to the site owner directly in its summary rather than opening a
5th/9th consecutive dry-research day blind — see the run summary for the
actual ask.

**2026-10-29: a 7th consecutive Bavaria zero-send day, and Wiesbaden's/KMC's
pivot targets also came up dry.** Ran two dedicated research passes
(~56 WebSearch calls total) after Bavaria's standing recommendation to try
the niche that just worked for Wiesbaden. Pass one targeted Bavaria
specifically: English-speaking counselors/therapists near Ansbach/
Grafenwöhr/Vilseck/Illesheim (the exact angle that broke Wiesbaden's streak
on 2026-10-28) — it did not reproduce; Bavaria's English-tagged independent
practices cluster in Munich/Nuremberg/Regensburg, not these small towns.
Also tried Illesheim-specific businesses directly (confirmed again it has
almost no independent off-base footprint online — the one restaurant found,
Gasthaus Schmidt, is flagged temporarily closed; the other, a "Flight Line
Cafe/Warrior Restaurant," reads as an on-post DFAC) and a second real-estate/
insurance pass (AARON Immobilien, K&K Immobilien, Engel & Völkers Ansbach,
R+V/Eyrisch — none clear the email+English-evidence bar). Pass two pivoted
to Wiesbaden healthcare (pediatricians/OB-GYN/psychiatrists/nutritionists/
GPs/ophthalmologists — all directory-sourced with no own-site email found)
and KMC home-services fresh niches (driving schools, appliance repair,
pool/spa, home security, dry cleaners, mail-forwarding) — the only three
concrete near-misses were SPIC AND SPAN's Kaiserslautern landing page
(same company/email already sent under Stuttgart 2026-08-26, logged
`skipped_duplicate`), Rümpel Meister D.A.CH GmbH's KMC clearance-cleaning
page (candidate email never confirmed on its own domain), and Bablon
Alterations (on-base, no contact at all). One multi-base near-miss, Joy
Center Family Institute (explicitly serves US-military-connected families
in Stuttgart/Wiesbaden/Kaiserslautern), had its only email surface
exclusively on third-party job boards, never its own site — not used.
**0 emails sent today, across all three base areas worked** — a research-
coverage gap, not an infrastructure failure (WebSearch, Gmail, and GitHub
all would have worked normally; Gmail/GitHub were never reached because
nothing cleared the publish-own-email-plus-English-evidence-plus-
still-operating bar). This is now the widest single-day research effort to
come up fully empty — the standing recommendation to the site owner (ask
whether any Bavaria/Wiesbaden/KMC business owners have reached out directly
to list themselves, and/or whether a fetch-capable research path could be
opened to resolve the now-large pile of near-misses blocked only by an
own-site-indexing gap — dr-landgraf.de, tierarztpraxis-weigl.de,
ruempelmeister.de, joycenterfamily.com, kmc-rentals.com, Immobilien-4-You,
engelvoelkers.com/.../ansbach, among others) is repeated here with added
urgency, since search-only methodology appears to be approaching its
practical ceiling simultaneously across Bavaria, Wiesbaden's hardest
categories, and now even KMC's weakest category (home-services).
Verification sweep: skipped again today — every one of the 17 snapshot
businesses has a verification-log check dated 2026-08-28 through
2026-09-02, all still well under the ~90-day re-check window (oldest is
~62 days old as of today); none are due until late November at the
earliest.

**2026-10-28: a 6th consecutive Bavaria zero-send day, but the first
genuine break in Wiesbaden's research-coverage gap in two weeks.** ~26
WebSearch calls in two parts. Part one stayed on Bavaria (Ansbach/
Grafenwöhr/Vilseck/Illesheim) via niches not yet fully exhausted —
bilingual/international schools, American import grocery stores, HBB
photographers (San Nguyen Tran Photography/Grafenwöhr-Vilseck and
Quesenberry Photography/Vilseck, both real but with no findable contact),
tailors, a direct Ansbach real-estate-agent search, hairdressers/barbers
(including Theodora's Beauty Experts near Grafenwöhr/Vilseck — a Facebook-
listed email exists but with zero independent English-service evidence,
held back), pharmacies, a USAG Bavaria welcome-guide/advertiser-list
re-check (still none), and a dermatology/OB-GYN pass (the closest-fit
dermatologist, Dr. Zajitschek, turned out to be Nürnberg-based, ~65km
away — too far a location mismatch, same guardrail as prior holds) — every
query again found either nothing or a real business with no genuinely
published own-site email. Part two pivoted Wiesbaden away from its four
exhausted categories (automotive/home-services/restaurants/shopping,
still untouched today) toward a fresh angle: English-speaking
counselors/therapists and chiropractors. This broke the streak —
**4 emails sent**, all healthcare: Cranbury Counseling/Sarah Cranbury LCSW
(an Army Reserve captain's own private practice for military-connected
Americans, resolving the 2026-10-21 no-email entry via her own site's
Contact page rather than a third party), Engemann & Wüst Logopädische
Praxisgemeinschaft, Chiropraktik Zentrum Wiesbaden/Hanna Fröhlich, and
Andrea Hillenbrand Psychologische Psychotherapeutin (English listed on
the official Hessen psychotherapist-chamber directory, TRICARE history
per therapie.de) — see the Wiesbaden table above for full detail. This
pushes Wiesbaden healthcare from 1 to 5, now the base's deepest category,
and shows the standing recommendation (pivot to a not-yet-tried niche
rather than re-running the same four dead ends) works when actually
followed. One strong near-miss held back: BaseResidences (furnished
apartments explicitly for U.S. military near Clay Kaserne, replies in
English, but no email found anywhere). Verification sweep: skipped today
— all 16 businesses in `businesses-snapshot.json` were already checked
within the last ~90 days (most recently 2026-09-02, so none are yet due
for re-verification); this is expected to start coming due again in
early December. **Bavaria remains at 0 sends across all 9 categories
after 6 consecutive run-days** — the standing recommendation to the site
owner (ask whether any Bavaria business owners have reached out directly,
and/or whether a fetch-capable research path could be opened to resolve
the growing list of own-site-indexing near-misses like dr-landgraf.de and
tierarztpraxis-weigl.de) stands, now demonstrated to be solvable for
Wiesbaden simply by trying new niches — Bavaria may need the same
treatment (untried niches: Illesheim-specific businesses, a second
real-estate/insurance pass, English-speaking counselors/therapists the
same way that worked for Wiesbaden today) rather than another repeat of
exhausted ground.

**2026-11-03: a 10th consecutive Bavaria zero-send day, and Wiesbaden's
hardest four categories now span roughly 16 run-days dry — 0 emails sent
anywhere today, across ~24 WebSearch calls in three parts.** Part one
targeted KMC's two weakest actionable categories (home-services 12,
real-estate 13) with niches not yet tried — massage therapist/spa,
property management companies, mortgage brokers/financial advisors, key
cutting/upholstery/mattress shops, dog trainers/driving instructors,
serviced-apartment/corporate-housing operators, and private chefs/caterers
— every query found either nothing or a real option with no genuinely
published own-site email. The closest near-miss, Engel & Völkers
Kaiserslautern's residential shop (explicitly covering
Kaiserslautern/Landstuhl/Zweibrücken/Ramstein-Miesenbach with several
English-speaking advisors), turned out to publish only a commercial-branch
email (Kaiserslauterncommercial@engelvoelkers.com) — a different
department, not a fit for residential military-family housing, so not
used; the residential shop itself offers only a "Contact me" form per
advisor. RentYourNest's Grafenwöhr/Vilseck furnished-apartment listings
explicitly target military families but publish no contact email and flag
some listing text as AI-generated, the same genuine-business-vs-templated-
platform doubt raised for the 2026-10-07 beiladung-Kaiserslautern cluster
— held back. Part two tried fresh Wiesbaden angles (an off-post
business-guide/PDF check — none exists beyond the HBB application
process — and Clay Kaserne car wash/detailing/tire shop, which turned up
only the MWR Auto Skills Center itself) plus a direct Impressum/email
follow-up on three of the restaurants no-email backlog's strongest fits
(Chillers American Diner and Bar, Street Burger, Hacienda) — no Impressum
or email surfaced for any of the three. Part three re-tried Bavaria (dog
groomer/pet store, English tutoring/music lessons, American food import
grocery, notary/Steuerberater/sworn translator) — every niche again found
either no named business or one with no English-service evidence and no
published email; the sworn-translator search re-surfaced only the same
stale May-2020 USAG Ansbach list already logged 2026-10-21. **This is a
research-coverage gap, not an infrastructure failure** — WebSearch worked
normally for all ~24 calls today; Gmail and GitHub were simply never
reached because nothing cleared the publish-own-email-plus-English-
evidence-plus-still-operating bar. Verification sweep: skipped again
today — every one of the 17 snapshot businesses has a verification-log
check dated 2026-08-28 through 2026-09-02 (62-67 days old), still under
the ~90-day re-check window; the oldest won't come due until roughly
2026-11-26. **The standing recommendation to the site owner is repeated
here for the fourth time with no indication it has been acted on**: (a)
ask whether any Bavaria/Wiesbaden business owners have reached out
directly to list themselves, since search-only methodology has now gone
10 straight Bavaria run-days and ~16 Wiesbaden run-days without a single
sendable lead in their hardest categories, and (b) whether a
fetch-capable research path could ever be opened for this sandbox, since
a growing, specifically-named list of near-misses (Engel & Völkers
Kaiserslautern, RentYourNest, dr-landgraf.de, tierarztpraxis-weigl.de,
ansbach-maharaja.de, ruempelmeister.de, delorme-goldberg.de, among others)
are blocked only by an own-site-indexing/contact-form gap, not a genuine
absence of a real, English-friendly business.

**2026-11-05: a 12th consecutive Bavaria zero-send day, and Wiesbaden's
hardest four categories now span roughly 18 run-days dry — 0 emails sent
anywhere today, across ~10 WebSearch calls in three parts.** Part one
tried Bavaria angles not yet tried: a direct check for a current (not
archived/decade-old) USAG Bavaria off-post vendor list or Find-It Guide
edition (none found, same negative result as 2026-10-22/23), an
English-speaking pediatrician/OB-GYN search for Ansbach specifically (only
a hospital OB-GYN department with no language info, nothing off-post with
English confirmed), an English-language Fahrschule/driving-school search
(nothing beyond ACS's free ESL classes, which aren't a commercial driving
school), a military-spouse Facebook/HBB-recommendation angle (only
USO/ACS/SBA entrepreneurship-support pages, no named local business
surfaced), a Steuerberater/tax-advisor search (a Rödl & Partner Ansbach
branch exists but with no confirmed English service; RFP Steuerberatung,
already sent under KMC, has no distinct Ansbach presence), and a dry
cleaner/laundromat/alterations search (only a decade-old archived AAFES
Grafenwöhr Exchange listing, not usable). Part two tried two fresh
Wiesbaden angles for its four stuck categories: auto repair/garage English
reviews (found only the Wiesbaden Auto Skills Center, an MWR facility, and
AHG BMW/MINI's English-service page with no confirmed Wiesbaden location)
and an American Legion/VFW local-business-recommendation angle (found only
a passing VFW Post 27 community-involvement mention, no actual
recommendations). Part three tried two fresh KMC angles for its weakest
categories: English-speaking notary/sworn translator (no current
Kaiserslautern-area own-site/email found) and key-cutting/locksmith/shoe
repair (only Ramstein AB's own government-facility locksmith shop, not a
private business, and no shoe-repair business at all). **This is a
research-coverage gap, not an infrastructure failure** — WebSearch worked
normally for all ~10 calls today; Gmail and GitHub were never reached
because nothing cleared the publish-own-email-plus-English-evidence-plus-
still-operating bar. **The standing recommendation to the site owner is
repeated again, now a sixth time, with no indication it has been acted
on**: (a) ask whether any Bavaria/Wiesbaden business owners have reached
out directly to list themselves, since search-only methodology has now
gone 12 straight Bavaria run-days and ~18 Wiesbaden run-days without a
single sendable lead in their hardest categories, and (b) whether a
fetch-capable research path could ever be opened for this sandbox to
resolve the growing, specifically-named pile of near-misses that keep
surfacing a real, named, English-friendly business with no contact info
indexable by web search alone.

**2026-11-04: an 11th consecutive Bavaria zero-send day, and Wiesbaden's
hardest four categories now span roughly 17 run-days dry — 0 emails sent
anywhere today, across ~25 WebSearch calls in three parts.** Part one
tried Bavaria niches not yet fully exhausted: English-speaking
osteopath/physiotherapist (found a few named practices, incl. Physiotherapie
Uwe Fröhlich with its own domain, but zero English-service evidence for
any of them), doula/midwife near Grafenwöhr/Vilseck (nothing found beyond
general base health-clinic resources), an Ansbach insurance-broker search
(Timo Haas/Württembergische — a genuine English-evidence hit, his own
agent profile page lists English as an offered advice language, but no
individual email surfaced anywhere, only the parent company's general
info@wuerttembergische.de mailbox — wrong-department fit, same guardrail
as Engel & Völkers Kaiserslautern-commercial), nail salon/massage therapist
(only the same stale Nov-2020 Stroell's Hairteam reference already logged
2026-11-02), a moving-company search, a Reddit/milspouse-forum angle
looking for direct business recommendations (found none specific enough to
act on), a military-spouse Etsy/crafts angle (US-general results only,
nothing Ansbach-specific), and a fresh English-speaking dentist/vet pass
(nothing new). Part two tried Wiesbaden's four stuck categories with fresh
niches: mobile car detailing (no English-speaking provider found), Vietnamese/
Korean/BBQ restaurants (two genuine English-evidence hits via reviews — Non
La Vietnam Imbiss and Hoang Minh — but no own-site/email/phone beyond a
reservation-only number found for either), pest control (MARNI-Hygiene-Dienst
GmbH — email sourced only from a city-government pest-controller PDF list,
never confirmed on the company's own site, and zero English-service
evidence either way, so held back on two separate guardrails), a Mr. Smart
Repair follow-up (still no site/email, only directory profiles), and a toy
store/jeweler search (nothing found at all). Part three tried KMC's two
weakest categories with fresh niches: a furnished-apartment/TLA operator
search surfaced a strong-looking new lead, "Hindi TLA Lodging" (likely a
Google Business listing-name quirk) at Spesbacher Str. 45b,
Ramstein-Miesenbach — 5.0/21 reviews, a named host (Josef) repeatedly
praised for going above and beyond — but no phone, email, or website
surfaced anywhere; a property-management search found Immoplan (Otterbach)
listing English among its languages on a JACASA directory profile, but no
email on its own site; and a Grafenwoehr Furnished Apartments / window-
cleaning pass found only the same standing Rümpel Meister/RentYourNest
near-misses already logged. **This is a research-coverage gap, not an
infrastructure failure** — WebSearch worked normally for all ~25 calls
today; Gmail and GitHub were never reached because nothing cleared the
publish-own-email-plus-English-evidence-plus-still-operating bar. This is
now an 11th consecutive Bavaria dry day and roughly a 17th Wiesbaden
stuck-category dry day. **The standing recommendation to the site owner
is repeated again, now a fifth time**: (a) ask whether any Bavaria/
Wiesbaden business owners have reached out directly to list themselves,
and (b) whether a fetch-capable research path could ever be opened for
this sandbox to resolve the growing, specifically-named pile of near-misses
that keep surfacing a real, named, English-friendly business with no
contact info indexable by web search alone (Hindi TLA Lodging/Josef, Timo
Haas/Württembergische, Non La Vietnam Imbiss, Hoang Minh, Immoplan
Otterbach, dr-landgraf.de, tierarztpraxis-weigl.de, ansbach-maharaja.de,
ruempelmeister.de, delorme-goldberg.de, among others).

**2026-11-06: a 13th consecutive Bavaria zero-send day, and Wiesbaden's
hardest four categories now span roughly 19 run-days dry — 0 emails sent
anywhere today, across ~21 WebSearch calls in three parts.** Part one
targeted KMC's two weakest categories (home-services 12, real-estate 13)
with fresh niches: furniture rental (found only the government LQA
program and TDYHOMES' furnished-housing option, not standalone rental),
a vehicle-registration/Zulassungsdienst-for-Americans angle (found only
the USAG Rheinland-Pfalz/Ramstein military registration office itself,
not a private business), roofing/paving contractors (real local roofers,
no English evidence), and a direct follow-up on Engel & Völkers
Kaiserslautern's residential shop (re-confirmed the 2026-11-03 finding —
still no email for the shop or for English-speaking advisors Guy
Hendriks/Eduard Max, only the wrong-department commercial/Zweibrücken
addresses). Part two tried fresh Wiesbaden angles for its four stuck
categories: an automatic-transmission/English-language driving-school
search surfaced **Fahrschule Next Drive** (Dotzheim) — the first
Wiesbaden automotive lead with a genuine own-listed English-language tag
(German/English/Pashto) plus an automatic-transmission option, a strong
fit for American students, but no email anywhere, only a phone number
and directory request form, logged `skipped_no_email` as a fresh
near-miss worth a follow-up call; car detailing, American diner/pub
(Yours American Sports Bar remains the strongest standing no-email
match), and thrift store (only the base-access Spouses' Club shop) all
reconfirmed prior status with no new contact. Part three opened a 13th
Bavaria research day: automatic/English Fahrschule (Ansbach), American
import grocery, karate dojo/dance school, English yoga/Pilates, a
family-photographer search that surfaced Tapia-Calderon Photography
(Grafenwöhr-based since 2022, Pixieset site, no findable email — a
direct WebFetch to confirm its contact page reconfirmed Known Issues #1,
`getaddrinfo ENOTFOUND`, rather than finding a new regression), and a
Stripes Europe/Mission:Milspouse restaurant-guide check (only a paid,
unreadable food-guide product and one out-of-area steakhouse). **This is
a research-coverage gap, not an infrastructure failure** — WebSearch
worked normally for all ~21 calls today; Gmail and GitHub were never
reached because nothing cleared the publish-own-email-plus-English-
evidence-plus-still-operating bar. **The standing recommendation to the
site owner is repeated again, now a seventh time, with no indication it
has been acted on**: (a) ask whether any Bavaria/Wiesbaden business
owners have reached out directly to list themselves, since search-only
methodology has now gone 13 straight Bavaria run-days and ~19 Wiesbaden
run-days without a single sendable lead in their hardest categories, and
(b) whether a fetch-capable research path could ever be opened for this
sandbox to resolve the growing, specifically-named pile of near-misses
that keep surfacing a real, named, English-friendly business with no
contact info indexable by web search alone (Fahrschule Next Drive,
Tapia-Calderon Photography, Engel & Völkers Kaiserslautern residential
advisors, dr-landgraf.de, tierarztpraxis-weigl.de, ansbach-maharaja.de,
ruempelmeister.de, delorme-goldberg.de, among others).

**2026-11-09: a 14th consecutive Bavaria zero-send day, and Wiesbaden's
hardest four categories now span roughly 20 run-days dry — 0 emails sent
anywhere today, across ~30 WebSearch calls in three parts.** Part one
targeted Bavaria niches not yet tried: English-speaking chiropractor
(found only the on-post US Army Health Clinic Vilseck, not a private
business), Logopädie/speech therapy (no English-confirmed Ansbach
practice), a military-focused barbershop (nothing specific to
Ansbach/Grafenwöhr beyond generic AAFES/MWR barbershop-pricing pages),
a military-spouse personal trainer (only official on-post MWR trainers
and remote/unlocated coaches), two Ansbach real-estate agencies that
list English per directory profiles (TK-Immobilienwelt, RE/MAX — both
logged separately, neither publishes an email anywhere), an SAT/ACT math
tutor and an English yoga instructor (nothing found within range), a
direct follow-up on two 2026-10-28 HBB photographer near-misses (San
Nguyen Tran Photography, Quesenberry Photography — still no contact for
either), a sworn-translator/notary recheck (same stale May-2020 USAG
Ansbach list), and a Facebook/community-directory angle plus a check for
a still-live grafenwoehr.com business directory referenced in a 2007
Stars and Stripes article (neither turned up anything current). Part two
tried fresh Wiesbaden angles for its four stuck categories: Irish/English
pub (Scotch 'n Soda, Murphys Pub — standing no-email venues, reconfirmed),
English bookstore/American gift shop (none found in Wiesbaden at all),
car rental agencies (only large franchises, poor small-business fit
regardless), furniture-assembly handymen (I.D Handyman and a new
Fixando-platform find, MRMOBELMONTAGE — neither has an own-site contact),
and a genuine new healthcare near-miss, Dr. Barbara Gellrich
(orthopedics/osteopathy, Sonnenberger Str. 66 — English+Dutch listed on
arzt-auskunft.de, but no practice website/email found anywhere, logged
separately). Part three tried KMC's weakest actionable category
(home-services) with self-storage and dog-walker/pet-sitter niches —
found one genuinely English-speaking pet sitter, Olena L. (Ramstein, via
Rover.com, explicitly serves the US base community), logged separately,
but Rover is a booking-platform marketplace with no published email.
**This is a research-coverage gap, not an infrastructure failure** —
WebSearch worked normally for all ~30 calls today; Gmail and GitHub were
never reached because nothing cleared the publish-own-email-plus-English-
evidence-plus-still-operating bar. This is now a 14th consecutive Bavaria
dry day and roughly a 20th Wiesbaden stuck-category dry day. **The
standing recommendation to the site owner is repeated again, now an
eighth time, with no indication it has been acted on**: (a) ask whether
any Bavaria/Wiesbaden business owners have reached out directly to list
themselves, since search-only methodology has now gone 14 straight
Bavaria run-days and ~20 Wiesbaden run-days without a single sendable
lead in their hardest categories, and (b) whether a fetch-capable
research path could ever be opened for this sandbox to resolve the
growing, specifically-named pile of near-misses that keep surfacing a
real, named, English-friendly business with no contact info indexable by
web search alone (TK-Immobilienwelt Ansbach, RE/MAX Immobilien Ansbach,
Dr. Barbara Gellrich, Olena L./Ramstein, Fahrschule Next Drive,
dr-landgraf.de, tierarztpraxis-weigl.de, ansbach-maharaja.de,
ruempelmeister.de, delorme-goldberg.de, among others).

**2026-11-10: a 15th consecutive Bavaria zero-send day, and Wiesbaden's
hardest four categories now span roughly 21 run-days dry — 0 emails sent
anywhere today, across ~17 WebSearch calls in three parts.** Part one
tried fresh Bavaria angles: a sworn-translator re-check (re-surfaced only
the same stale May-2020 USAG Ansbach list), an English-speaking-attorney
search (found a genuine new lead, Graf von Seckendorff und Kollegen,
Ansbach, established 1947, English listed per a legal directory — but no
email found anywhere and its own domain isn't indexed, logged separately),
an insurance-broker search (only nationwide expat brokers with no
Ansbach/Grafenwöhr/Vilseck presence), and a Steuerberater/US-tax search
(only Rödl & Partner's Ansbach branch, no confirmed English service).
Part two tried Wiesbaden's four stuck categories: a direct Impressum
follow-up on Chillers American Diner (still nothing beyond
OpenTable/Lieferando/Bahnhof.de phone listings), a Steuerberater/US-tax
search (only German-language local firms plus non-local US-tax
specialists), and a Kfz-Werkstatt English-speaking-mechanic search
(re-confirmed Mr. Smart Repair as the only hit, still no email). Part
three tried KMC's weakest categories: an English-speaking financial
advisor search (only the already-flagged templated us-germany-navi
SEO network), a furnished-apartment/TLA operator search (found a genuine
new lead, Mumo's Inn — a furnished TLA/TQSA apartment in Landstuhl near
Ramstein AB/LRMC with a free loaner car, logged separately — but its site
exposes only an Email/WhatsApp button, no address visible in search
results), and an English-speaking physical-therapy search (only
staffing-agency job postings, no clinic-level contact). **This is a
research-coverage gap, not an infrastructure failure** — WebSearch
worked normally for all ~17 calls today; Gmail and GitHub were never
reached because nothing cleared the publish-own-email-plus-English-
evidence-plus-still-operating bar. Also worth flagging: this run's first
`git checkout -B main origin/main` was run *before* `git fetch`, using a
stale local tracking ref and briefly rewinding the working tree to the
prior commit (e41adc4) before the mistake was caught via a lower-than-
expected line count and fixed with a fetch + fast-forward + stash-pop —
no data was lost (the only pending change was today's own log.csv
append), but this is exactly the failure mode Known Issues #3's
"always fetch before trusting origin/main" note warns about; future runs
should double down on that order. **The standing recommendation to the
site owner is repeated again, now a ninth time, with no indication it
has been acted on**: (a) ask whether any Bavaria/Wiesbaden business
owners have reached out directly to list themselves, since search-only
methodology has now gone 15 straight Bavaria run-days and ~21 Wiesbaden
run-days without a single sendable lead in their hardest categories, and
(b) whether a fetch-capable research path could ever be opened for this
sandbox to resolve the growing, specifically-named pile of near-misses
that keep surfacing a real, named, English-friendly business with no
contact info indexable by web search alone (Graf von Seckendorff und
Kollegen, Mumo's Inn, TK-Immobilienwelt Ansbach, RE/MAX Immobilien
Ansbach, dr-landgraf.de, tierarztpraxis-weigl.de, ansbach-maharaja.de,
ruempelmeister.de, delorme-goldberg.de, among others).

**2026-11-11: a 16th consecutive Bavaria zero-send day, and Wiesbaden's
hardest four categories now span roughly 23 run-days dry — 0 emails sent
anywhere today, across ~40 WebSearch calls, the most thorough single-day
effort in several weeks.** Tried several genuinely new angles rather than
repeating exhausted niches. Part one (Bavaria): checked for a "Bavarian
News"/Bavarian Times classifieds or business-directory page (confirmed
none exists for Ansbach/Grafenwöhr/Vilseck specifically — Bavarian Times
is a print-only area magazine), a bilingual-kindergarten search (nothing
found beyond DoDEA/on-post options), the Ansbach Spouses & Civilians Club
site (no business-recommendation page), and an English orthodontist/
dermatologist search (nothing confirmed). A Mission Milspouse Ansbach
dining list (same Jan-2021 source as 2026-10-27's Maharaja/China Thai Wok)
named three more restaurants — Sai-Thai, Rossano Boutique Hotel &
Ristorante, Pizzeria da Enzo — none with an email; Sai-Thai also carries a
single weak, undated third-party closure signal (not a Maps flag), logged
as unconfirmed rather than acted on. Part two (Wiesbaden): tried the AIWC
(American International Women's Club Rhein-Main) and Wiesbaden's own
German-American women's club as a business-recommendation source (AIWC's
finder tool is members-facing, not publicly indexed), re-checked Wagner
Immobilien and two individual Engel & Völkers Wiesbaden advisors with
published English tags (Pascal Bender, Ana-Maria Klisic — both
contact-form-only, no direct email, same wrong-department pattern as
Engel & Völkers Kaiserslautern), and ran a physiotherapist/dentist/
nutritionist/acupuncturist/osteopath sweep that surfaced one new
genuine-English-evidence lead, Dr. Sera Krieger (GP, arzt-auskunft.de
lists English/Croatian/Serbian independently of self-report, has her own
domain dr-sera-krieger.de) — but no email found on it. A follow-up on the
2026-10-14 held-back Homemade by Gia hbb lead surfaced the owner's name
(Giannina Sirois) via an older USAG Wiesbaden HBB document but still no
email. Part three (KMC): tried automatic-transmission English driving
schools, opticians, massage therapists, and hairdressers/barbers (the
latter two turning up only on-base Ramstein AB mall shops, same
base-access poor fit as prior precedent), plus direct follow-ups on three
standing near-misses (Delorme Goldberg Tierarztpraxis, Tierarztpraxis
Rahimi, Hassanzadeh Immobilien-Management) — none resolved. **This is a
research-coverage gap, not an infrastructure failure** — WebSearch worked
normally for all ~40 calls; Gmail and GitHub were never reached because
nothing cleared the publish-own-email-plus-English-evidence-plus-
still-operating bar. **The standing recommendation to the site owner is
repeated again, now a tenth time, with no indication it has been acted
on**: search-only methodology has now gone 16 straight Bavaria run-days
and ~23 Wiesbaden run-days without a single sendable lead in their hardest
categories, despite today's deliberately wide, fresh-angle effort — this
looks less like an exhaustible research gap and more like a genuine
ceiling on what search-only methodology can surface for these
specific categories/bases. Worth the site owner's input on whether to
(a) ask Bavaria/Wiesbaden business owners to self-list directly, (b) open
a fetch-capable research path to resolve the large, specifically-named
pile of near-misses blocked only by an own-site-indexing gap (now including
Dr. Sera Krieger, Delorme Goldberg Tierarztpraxis, Wagner Immobilien,
Hassanzadeh Immobilien-Management, among many others logged across the
last month), or (c) accept these categories/bases as at-ceiling for now and
focus future runs on maintaining existing coverage (still-in-business
verification) rather than continued daily re-search of the same ground.

### Spangdahlem / Trier — opened 2026-11-12
Already had before outreach started: automotive baseline only (The Used
Car Guys - Spangdahlem, pre-existing snapshot listing). All 9 categories
otherwise start from zero.

**2026-11-12:** opened this base per the 2026-11-11 rotation rule (Bavaria
16 consecutive zero-send days, Wiesbaden's hardest categories ~23 dry
run-days — both well past the "2 zero-send runs in a row, move on"
threshold). ~20 WebSearch calls across all 9 categories. This turned out
to be a genuinely sparse area — Spangdahlem itself is a ~900-person
village, Bitburg ~12,500, and the practical draw area leans on Trier
(~110k) for anything beyond base-adjacent services. Found real, often
English-evidence-confirmed businesses in restaurants (Zur Steipe and
Burgeramt Trier both explicitly advertise English service; Masons Trier
has reviewer-praised English-speaking staff), automotive (Fahrschule
Sauer & Team Trier, 3 independent reviews praising English-speaking
instructors), real-estate (6 Bitburg agencies via jacasa.de, several
listing English), and home-services (Rümpel Meister D.A.CH GmbH's
Spangdahlem-specific landing page) — but none publishes an email that
clears the bar. Rümpel Meister is the same standing templated
multi-base near-miss already held back for KMC/Bavaria/Wiesbaden (its
email has never been independently confirmed off its own promotional
pages). A 2017 Spangdahlem AB JAG list of English-speaking Trier
attorneys (Sieglinde Marx, Bettina Hein, Annekatrin Metz) is too stale to
trust — none of the three turned up in any current Trier attorney
directory, suggesting none is still practicing. **0 emails sent** — see
log.csv for the full per-lead account. **Next for Spangdahlem:** Fahrschule
Sauer & Team, Burgeramt Trier, and Masons Trier are the strongest
near-misses worth a direct-site follow-up; otherwise try shopping/hbb/
education niches not yet attempted (American import grocery, HBB
photographers/doulas, bilingual kindergarten).

**2026-11-13: a 2nd consecutive zero-send day, triggering the rotation
rule.** Followed up directly on all three 2026-11-12 near-misses (Fahrschule
Sauer & Team, Burgeramt Trier, Masons Trier) — none resolved, see log.csv.
Fresh niches (English-speaking counselor/therapist, American import
grocery, bilingual kindergarten, English-speaking dentist) all came up dry
for Bitburg/Trier specifically. One new lead, Natalie Crammer Photography
(hbb) — a military-spouse photographer actually based in Spangdahlem —
surfaced via a cross-search, but publishes no email, only a booking-request
form. **0 emails sent**, 2nd dry day in a row for this base area. Per the
2026-11-11 rotation rule, next run should move on to Garmisch (opened this
same run, see below) rather than a 3rd Spangdahlem day.

**2026-12-01: first Spangdahlem/Trier send, 18 days after the base was parked.**
Opened legal-business with Notarin Daniela Schmied-Kovarik (Kurfuerstenstrasse 9,
54516 Wittlich — Wittlich is explicitly in this base's own catchment description),
sourced via the official Bundesnotarkammer Notarverzeichnis (current as of
2026-11-03), English/French/Italian confirmed, own-name-domain email
(notarin@schmied-kovarik.de) — same official-registry evidence standard already
used for KMC's Notar Dr. David Siegel and Hohenfels' Notar Dr. Christian Mickisch.
One near-miss found and held back: VON POLL IMMOBILIEN Trier (Jakobstrasse 6,
real-estate) — an initial search claimed trier@von-poll.com appears on multiple
von-poll.com listings, but two follow-up quoted-string verification searches found
zero pages mentioning that address at all, the same false-positive pattern already
flagged for Hager Dental/Roadhouse Ktown/LBS Cargo, so it was not used. Engel &
Voelkers' own-named "Wittlich-Land" coverage area was also tried — routes only to a
generic advisor-contact form, no named agent or email. This run's research budget
was split across Hohenfels/Wiesbaden/Spangdahlem/Frankfurt once Hohenfels (the
day's original focus) ran dry for a 2nd consecutive day — see the Hohenfels section
and log.csv for the full account. **Next for Spangdahlem:** VON POLL Trier is worth
a direct Contact-page read if a fetch-capable path ever opens; home-services,
healthcare, restaurants, shopping, automotive, education, and hbb all remain at 0
Spangdahlem-specific sends.

### Frankfurt corridor — opened 2026-11-12
Already had before outreach started: nothing (zero Frankfurt/Offenbach/
Mainz/Darmstadt entries in businesses-snapshot.json). Two leads carried
over from Stuttgart/Wiesbaden research (americanfoodclub.de, RelaxStay24)
now belong here. All 9 categories start from zero.

**2026-11-12:** opened this base the same run as Spangdahlem, splitting
today's research effort between the two new areas. ~20 WebSearch calls.
Despite being a much larger metro than Spangdahlem, hit the same
own-site-email gap: real, named restaurants (Alex, Chicago Williams BBQ,
StadtBalkon Mainz) with no email; Strothoff International School
(Dreieich, a genuinely strong IB-school fit for the Rhein-Main American
community) and StB Anton Braun (an English-speaking Frankfurt tax
advisor) both have a conflicting-email problem — two directories give two
different addresses for the same listing, with no way to confirm which is
current without a direct site read, so both were held back rather than
guessed. americanfoodclub.de (parked since 2026-08-25) still has no
findable email or confirmable live site. RelaxStay24 (Frankfurt-HQ'd,
previously logged under Wiesbaden) keeps its standing held-back status —
markets to corporate/trade housing, not military families. **0 emails
sent** — see log.csv. **Next for Frankfurt:** a direct-site read on
Strothoff/Anton Braun to resolve the conflicting emails would unlock two
strong leads at once if a fetch-capable path ever opens; otherwise try
real-estate (English-speaking agents explicitly serving American
relocations), legal-business (US-tax specialists), and hbb (the USAG
Wiesbaden HBB directory likely has more Frankfurt-serving entries worth a
closer read).

**2026-11-13: a 2nd consecutive zero-send day, triggering the rotation
rule.** Tried the English-speaking-counselor/therapist angle that broke
Wiesbaden's streak on 2026-10-28 — found two real candidates (Michael
Röder/Praxis Gestalt & Psyche, Centers for Counseling and Wellness
International) but neither has an email confirmable on its own site; a
direct WebFetch test to www.michaelroeder.de failed with
`getaddrinfo ENOTFOUND`, reconfirming Known Issues #1 (sandbox egress
still blocked for arbitrary domains) rather than resolving the gap. The
iamexpat.de Frankfurt real-estate-agent directory page exists but its
list didn't surface in search snippets — worth a direct read if a
fetch-capable path ever opens. **0 emails sent**, 2nd dry day in a row.
Per the 2026-11-11 rotation rule, next run should move on to Garmisch
rather than a 3rd Frankfurt day.

**2026-12-01: first Frankfurt sends, 18 days after the base was parked, opening two
categories at once.** Legal-business: KERN AG Frankfurt Headquarters
(Kurfuerstenstrasse 1, 60486 Frankfurt am Main, kern.frankfurt@e-kern.com) — a
distinct office from the already-sent KERN Wiesbaden branch (2026-10-19), same
multi-location-same-brand precedent as Obermayr Europa-Schule/Rosenkindergarten and
KMC's Chiropractic White sends; the email is confirmed directly on e-kern.com's own
Frankfurt-headquarters location page (both EN and US-locale versions) after an
initial search summary had only inferred the address from KERN's other-office
naming pattern rather than citing it — resolved with a second, more specific search
rather than used on the inference. Education: Phorms Frankfurt Taunus/PhorMinis
Steinbach (Waldstrasse 91, 61449 Steinbach/Taunus, frankfurt-taunus@phorms.de) — a
bilingual German-English kindergarten-through-secondary campus, same category fit
as Obermayr Europa-Schule (Wiesbaden); the email is confirmed on the school's own
current Legal Notice and Contact pages, not the stale 2019 flyer address that
surfaced first. Two near-misses held back: Strothoff International School
(Dreieich) — still has the same conflicting-email problem flagged 2026-11-12/13,
unresolved; U.S. Tax & Legal (Bockenheimer Landstrasse, Frankfurt) and Prinz.tax —
both real US-tax firms serving Frankfurt, neither with a findable email. See the
Hohenfels section for why today's research pivoted here. **Next for Frankfurt:**
Strothoff is worth a direct-site read if a fetch-capable path ever opens;
real-estate, restaurants, home-services, automotive, shopping, healthcare, and hbb
all remain at 0 Frankfurt-specific sends.

**2026-12-03: 1 more Frankfurt send (legal-business' 4th), after a genuinely
exhaustive ~60-WebSearch-call sweep of every category still at 0 that came back
otherwise dry.** Sent tes rechtsanwälte steuerberater ("tes legal" / Tietze Enders
& Partner mbB) — erstkontakt@tes-partner.de, confirmed directly on teslegal.de's
own cluster/article pages (own-domain contact block repeated across the firm's own
English-speaking-expat-tax content), not a third-party aggregator; personalized on
the firm's own "why Frankfurt/Bad Soden expats struggle to find an English-speaking
tax advisor" article series. Everything else tried today across automotive,
healthcare, restaurants, shopping, home-services, and hbb (the six categories still
at 0) found real, named, often genuinely English-evidence-confirmed businesses but
hit the same own-site-email gap documented everywhere else in this project:
A.V.U.S.-Automobile (Hanau, explicit Volvo Diplomat/Expat/Military sales for the
Frankfurt Rhein-Main region — exceptionally strong fit, but its only email
surfaces only on Volvo's own page, never avus-automobile.com itself); Fahrschule
Brauer (Frankfurt-Sindlingen, English-language license-conversion specialist since
1982, no email anywhere); filu Veterinary Frankfurt Nordend (own FAQ confirms an
English-speaking team, but only a careers-address email exists, not a
patient-contact one); MTL Moving (Frankfurt RheinMain, explicit English service,
no contact found); Cheryl Koenig Relocation Services Group and two Engel &
Völkers Frankfurt advisors (David Dolbniak, Erika Banks — both "Contact me"-form
only, the same standing E&V pattern already declined for
Wiesbaden/Baumholder/Garmisch/Idar-Oberstein); Headlines Haircutting (Westend,
self-described leading English-speaking salon, phone-only); Taxmain
(findenglish.de-listed English-speaking Frankfurt tax/audit firm, no email found);
three English-unconfirmed Darmstadt vets. Re-checked StB Anton Braun's standing
conflicting-email problem (first flagged 2026-11-12) — still unresolved, a
third-party Qonto listing gives a different address for the English vs. German
version of the same profile, neither ever confirmed on abraun.tax itself. Also
re-confirmed MAIN MEDIC ALL and Chicago Meatpackers (2026-12-02 near-misses) still
have no findable email. **Next for Frankfurt:** automotive, healthcare,
restaurants, shopping, home-services, and hbb all remain at 0 Frankfurt-specific
sends despite now three dedicated research days (12-01, 12-02, 12-03) —
A.V.U.S.-Automobile and Fahrschule Brauer are automotive's strongest near-misses,
MTL Moving opens a home-services near-miss, all blocked only by no findable
own-site email; worth a direct-site-read follow-up on any of them if a
fetch-capable path ever opens.

**2026-12-02: 3 more Frankfurt sends, pushing legal-business to 2 and opening
real-estate.** Legal-business: Fachübersetzungsdienst Frankfurt
(frankfurt@fachuebersetzungsdienst.com) — same multi-location translation-agency
brand already successful for Fachübersetzungsdienst Kaiserslautern (KMC), email
confirmed via quoted-string search directly on fachuebersetzungsdienst.com's own
Frankfurt page; and Trusted Translations Frankfurt
(frankfurt@trustedtranslations.eu) — explicitly offers certified translations for
USCIS/U.S. government agencies, email confirmed on trustedtranslations.com's own
Frankfurt contact page. Real-estate: Fidelio Relocation (info@fidelio-relocation.de)
— relocation-services firm founded 1997, Frankfurt office, opens this category
(0 sent since the base opened 2026-11-12); email published on the firm's own site
in the standard German anti-spam-obfuscated form (info(bittekeinspam)fidelio-
relocation.de), decoded per the standard convention rather than inferred. All 3
confirmed still-operating before sending (live sites, no closure signal) — see
log.csv notes. Near-misses held back/no-email, logged for a future pass: AWAFS/
American Food Club (shopping, conflicting emails across 3 sources, same
never-use-conflicting-email guardrail as Strothoff); Centers for Counseling and
Wellness International, Ruven Hanohov, MAIN MEDIC ALL/Dr. Jenifer Blythe, Dr.
Stracke & Kollegen (all healthcare, no own-site email found); Chicago
Meatpackers (restaurants, best English-staff evidence found but no email/site).
Strothoff International School re-checked, still unresolved (conflicting emails
persist). **Next for Frankfurt:** home-services, restaurants, automotive,
shopping, healthcare, and hbb all remain at 0 Frankfurt-specific sends; the
healthcare near-misses above (especially MAIN MEDIC ALL) are worth a direct-site
follow-up if a fetch-capable path ever opens.

### Garmisch — opened 2026-11-13
Already had before outreach started: nothing (zero Garmisch entries in
businesses-snapshot.json). All 9 categories start from zero.

**2026-11-13:** opened this base the same run as a 2nd dry Spangdahlem/
Frankfurt day, per the 2026-11-11 rotation rule (2 consecutive zero-send
runs → move on), rather than wait for a 3rd dry day on either area. ~12
WebSearch calls across restaurants, real-estate, healthcare,
legal-business/insurance, home-services, shopping, and hbb. Garmisch-
Partenkirchen draws on the Edelweiss Lodge and Resort (DoD recreation
facility) and the George C. Marshall Center/NATO School rather than a
large combat-arms population, and is also a major ski-tourism town with
a correspondingly international service economy — found more
English-evidence-confirmed businesses in one day than Spangdahlem/Trier
managed (Zum Wildschütz and Mukkefukk both have independent
reviewer-confirmed English-speaking service; Engel & Völkers
Garmisch-Partenkirchen's shop page explicitly lists English) — but hit
the exact same own-site-email gap as every other base area: none
publishes a findable email. No USAG Bavaria/Marshall Center off-post
business list exists (same negative result as the Ansbach welcome-guide
checks). Edelweiss Lodge and Resort itself is a DoD facility, not a
private business — same poor fit as the base-access-only precedents
(Patch Thrift Shop, RESA/KLSA). **0 emails sent** on this base's first
day — see log.csv for the full per-lead account. **Next for Garmisch:**
Zum Wildschütz and Mukkefukk are the strongest near-misses worth a
direct-site/Google-Business follow-up; Engel & Völkers Garmisch-
Partenkirchen's named advisors (Uwe Meyer, Samuel Dick) are worth a
follow-up if a fetch-capable path ever opens. Otherwise try education
(an international/bilingual school serving Marshall Center staff),
legal-business (Steuerberater/notary), and automotive (English-speaking
driving school/auto repair) — none tried yet. Verification sweep:
skipped today — all 17 `businesses-snapshot.json` entries still have a
verification-log check dated 2026-08-28 through 2026-09-02 (76-77 days
old as of today), under the ~90-day re-check window; the oldest comes due
around 2026-11-26.

**2026-11-16: first Garmisch sends, ending the base's opening dry streak.**
~24 WebSearch calls, 2nd dedicated Garmisch research day. Tried the
categories flagged as untried last run (education, legal-business/notary/
tax, automotive) plus fresh healthcare/shopping/restaurants niches.
Education: confirmed there is no local bilingual/international school
option — Garmisch ES/MS is DoDEA-restricted and Munich International
School is the only English-medium option, ~90km away; this category looks
genuinely closed off for Garmisch specifically. Two leads cleared the
publish-own-email-plus-fit bar and were sent: VON POLL Immobilien
Garmisch-Partenkirchen (real-estate, garmisch-partenkirchen@von-poll.com —
a genuine own-domain office email appearing consistently across
von-poll.com's property listings including English-language versions,
unlike Engel & Völkers' wrong-channel "Contact me" forms) and Sport Conrad
Garmisch-Partenkirchen (shopping, info@sport-conrad.de — large alpine/
outdoor-gear retailer, own-domain email on its English-language store
page). Found several more real, English-evidence-confirmed businesses
(Dentinic, Medisport, Praxis Zwink dentist, Hobis Backstube, Jerrianne
Ritter Aesthetics) but none publishes an email anywhere — see log.csv. One
near-miss, Notarin Monika Schmid, has a consistently repeated email
(mail@notarin-schmid.de) across the official Bundesnotarkammer notary
directory and a job posting, but it was held back rather than used because
it never surfaces on her own site — same guardrail as Stephen Mitchell
CPA/Milinsure. **Next for Garmisch:** healthcare (3 strong English-evidence
near-misses with no email: Dentinic, Medisport, Praxis Zwink — worth a
direct-site/Google-Business follow-up if a fetch-capable path ever opens),
restaurants (Zum Wildschütz, Mukkefukk, Cafe Thron, Hobis Backstube all
have English evidence but no email), and legal-business (Auren's Garmisch
office has an English site section but no office-specific email found yet,
worth a direct Contact-page check). Automotive and home-services remain
genuinely dry (no English-evidence business found at all in either niche
for Garmisch). Verification sweep: skipped again — oldest verification-log
entries are now ~80 days old, still under the ~90-day window (first
entries come due ~2026-11-26).

**2026-11-17: 3rd dedicated Garmisch research day, pushing total sends to
5.** ~20 WebSearch calls. Resolved the 2026-11-16 Auren no-email entry: a
direct search of auren.com's own Garmisch-Partenkirchen office page (not a
directory) surfaced its own office email, gapa@auren.de — same own-site
pattern that worked for KERN Global Language Services in Wiesbaden — sent,
opening Garmisch's legal-business category. Opened education with
Skischule Zugspitze-Grainau (info@skischule-zugspitze.de) — a DSLV-certified
ski school in Grainau, immediately adjacent to Garmisch-Partenkirchen on the
same Garmisch-Classic ski area, whose own site explicitly lists English
among six languages taught, with current Feb–Apr 2026 reviews; this is an
adult/activity-based education fit (same precedent as KMC/Wiesbaden dance
and karate schools), separate from the K-12 DoDEA/Munich-International-School
question already closed off 2026-11-16. Opened hbb with The Movement
Community (Erin Wilson, erinwilsonyoga@gmail.com) — an American yoga/personal
training instructor with a weekly on-base connection (Mueller Fitness Center)
alongside her Aja Hotel classes, same solo-operator/no-Maps-listing profile
as KMC/Wiesbaden's hbb sends. One near-miss held back: Riedel Immobilien has
current Garmisch-Partenkirchen listings but only a general Munich-office
email, not Garmisch-specific — same location/specificity-mismatch guardrail
as RelaxStay24/Smarter Finance 24, logged `researched` rather than sent.
Everything else tried today (home-services: Handwerker/Umzug/Reinigung sweep
incl. checking whether the nationwide English-speaking Spic and Span
cleaning platform covers Garmisch — it doesn't confirm coverage there;
automotive: Kfz-Werkstatt sweep; a pharmacy and massage/wellness sweep for
healthcare; a personal-trainer/running-coach sweep for hbb; direct-site-email
follow-ups on Mukkefukk/Zum Wildschütz/Hobis Backstube/Dentinic/Medisport/
Engel & Völkers) found no new published email — status unchanged on all of
them, see log.csv. Automotive and home-services remain genuinely dry across
all three Garmisch research days (11-13, 11-16, 11-17). **Next for
Garmisch:** healthcare (Dentinic, Medisport, Praxis Zwink) and restaurants
(Zum Wildschütz, Mukkefukk, Cafe Thron, Hobis Backstube) still have the
strongest standing near-misses, all blocked only by no findable email —
worth a direct-site/Google-Business follow-up if a fetch-capable path ever
opens; otherwise try a second real-estate agent (beyond Von Poll) and a
fresh home-services/automotive angle not yet attempted (e.g. a
ski-equipment-repair shop, a dry cleaner, or an English-speaking
electrician/plumber). Verification sweep: skipped again — oldest
verification-log entries are now ~81 days old, still under the ~90-day
window (first entries come due ~2026-11-26, now 9 days away).

**2026-11-18: 4th dedicated Garmisch research day, and the base's first
zero-send day since opening.** ~40 WebSearch calls, deliberately targeting
automotive and home-services (both genuinely dry across all 3 prior Garmisch
runs) plus direct-site-email follow-ups on every standing healthcare/
restaurant near-miss (Dentinic, Medisport, Praxis Zwink, Cafe Thron, Hobis
Backstube — all unchanged, still no email anywhere) and a second
real-estate agent beyond Von Poll (Engel & Voelkers' Samuel Dick/Uwe Meyer,
still "Contact me"-form only). New English-evidence-confirmed near-misses
surfaced in four categories but none cleared the publish-own-email bar: F.
Lidl Sicherheitstechnik (home-services, locksmith, English listed since
1965 — Garmisch's first home-services English-evidence hit, still no
email), AlpenSport Total and Skischule Sprenzel (education, both
English-confirmed ski schools — Sprenzel's only candidate email was
specifically disproven against its own domain via a direct quoted-string
search, same never-confirmed-on-own-site guardrail as Notarin Monika
Schmid), Skiverleih Garmisch (shopping, reviewer-confirmed English ski
rental, no contact at all found), and Techmers Restaurant Diner / 4Eck
Restaurant & Bar (restaurants, both real with English-service evidence,
both no-email). Also confirmed no bilingual/Montessori preschool exists in
Garmisch-Partenkirchen (extends the 2026-11-16 K-12 finding down to
preschool) and no USAG Bavaria/Edelweiss Lodge off-base vendor list or
military-spouse business-recommendation group exists. A brief opportunistic
refresh of three stale Stuttgart no-email leads (Stuttgart Expats Handyman,
Move Clean Pros, Downtown Apartments Stuttgart) found nothing new, status
unchanged since 2026-08-26. **0 emails sent today** — a research-coverage
gap, not an infrastructure failure (WebSearch worked normally for all ~40
calls; Gmail/GitHub were never reached because nothing cleared the
publish-own-email-plus-English-evidence-plus-still-operating bar). Per the
2026-11-11 rotation rule, this is only Garmisch's **1st** zero-send day in
the current streak (11-16 and 11-17 both had sends) — not yet the 2-in-a-row
trigger to move on, so the next run should keep trying Garmisch before
considering a pivot. **Next for Garmisch:** the four new near-misses above
(F. Lidl Sicherheitstechnik, AlpenSport Total, Skiverleih Garmisch, Techmers/
4Eck) are all blocked only by no findable email, same as the standing
healthcare/restaurant near-misses — worth a direct-site/Google-Business
follow-up if a fetch-capable path ever opens; otherwise try a hairdresser/
barber sweep, a second insurance broker beyond the Allianz Arne Albl
precedent, or an American-import-grocery angle not yet fully exhausted.
Automotive remains completely dry across all 4 Garmisch research days (no
English-evidence business found at all, not just no-email). Verification
sweep: skipped again — oldest verification-log entries are now ~82 days
old, still under the ~90-day window (first entries come due ~2026-11-26,
now 8 days away); the 17-business snapshot shows no new confirmed listings
to rotate in, so there was nothing eligible to re-verify, consistent with
every run since 2026-09-03.

**2026-11-19: 5th dedicated Garmisch research day, and a 2nd consecutive
zero-send day — triggering the 2026-11-11 rotation rule to move on.** ~35
WebSearch calls. Automotive and home-services stayed completely dry (no
new English-evidence business at all). The day's best find was a cluster
of 5 English-speaking GP/Hausarzt practices surfaced via arzt-auskunft.de
(Gemeinschaftspraxis Dr. Stuefer & Dr. Zimmermann, Dr. Tünde Szász-Tóth, Dr.
Kristina Ott/Praxisverbund Werdenfels, Martin Heindl, Dr. Christl
Scheuber-Maurer) — Garmisch's first-ever healthcare GP leads, every one a
genuine English-evidence hit, but not one has a findable email anywhere
(appointments by fax/SMS/platform message form only). Also found Trek
Bicycle Garmisch-Partenkirchen (no store-specific email; Trek's Munich
store email was correctly not substituted in) and Drew B., an American
photographer/tour guide based in Garmisch (ToursByLocals platform-message
contact only, no email). Direct follow-ups on every standing near-miss
(Zum Wildschütz, Mukkefukk, Praxis Zwink, Monika Schmid) found nothing new.
See log.csv for the full list including dead ends (hairdressers, dry
cleaners, American grocery, insurance brokers, EAT HAPPY — a
pay-at-supermarket-checkout sushi kiosk, not an independent business).
**0 emails sent for Garmisch** — per the rotation rule (2 consecutive
zero-send days: 11-18 and 11-19), the next run should hold off on Garmisch
and focus elsewhere; the standing near-misses above are all worth a
follow-up if a fetch-capable path ever opens, since every one is blocked
only by no findable email, not by a lack of real, English-evidence
businesses. Opened Baumholder the same run (see below) per the rotation
rule, and it produced this run's one send.

### Baumholder — opened 2026-11-19
Already had before outreach started: nothing (zero Baumholder entries in
businesses-snapshot.json). All 9 categories start from zero.

**2026-11-19:** opened this base the same run as Garmisch's 2nd consecutive
zero-send day, per the 2026-11-11 rotation rule. ~15 WebSearch calls.
Baumholder (USAG Rheinland-Pfalz) is a small ~4,200-resident town, sparser
even than Spangdahlem/Trier was at opening. The official town site
(baumholder.de/en/commercial) has no business-level directory, only a
pointer to the Yellow Pages — but its English hotels page
(baumholder.de/en/tourism/hotels/) directly publishes **Zum Stadtkrug**'s
(Poststraße 12, steakhouse/barbecue restaurant with an attached 7-room
hotel) own email (zumstadtkrug@t-online.de) and website
(zumstadtkrug.de) — a municipal-government source, not a third-party
aggregator. A Stars and Stripes "After Hours" feature specifically reviewed
its ribs/barbecue for an American readership, giving genuine
American-fit evidence; current (if undated) listings on swipein.restaurant
and hotelscombined.com show posted hours with no Google Maps closure flag
found anywhere, though no recent 2025/2026-dated review surfaced either —
logged and sent transparently with that caveat. This is Baumholder's first
send, opening the restaurants category. Everything else tried today came
up dry: YOMI | Drink&Dine (sushi restaurant, phone/no-email only), Engel &
Völkers Baumholder (real-estate, "contact your personal advisor" form
only, no named local agent), and no chiropractor/pediatrician/
English-speaking dentist found at all. One templated-SEO-network red flag
was found and explicitly **not** used: us-germany-navi.lovable.app
publishes near-identical "US financial advisor" marketing pages
simultaneously for Baumholder, Kaiserslautern/Ramstein, and
Grafenwöhr/Vilseck — the same multi-city-template pattern already flagged
for the Beiladung-Kaiserslautern cluster (2026-10-07) and the standing
Rümpel Meister near-miss, not a genuine distinct local business. **Next
for Baumholder:** try real-estate (a second agent beyond Engel & Völkers),
legal-business/tax, education, and hbb/home-services niches not yet
attempted — none of the 9 categories has had a full dedicated sweep yet,
this was an opening/orientation day split with Garmisch's 5th research day.

**2026-11-26: a 6th dedicated Baumholder research day, 0 sends, plus the
first still-in-business verification sweep since the snapshot's 90-day
window opened.** Two parallel research tracks (~63 combined WebSearch
calls) targeted Baumholder's 4 fully-dry categories (automotive,
home-services, hbb, education) with genuinely fresh angles, re-checked
Studienkreis Nachhilfe Idar-Oberstein directly against studienkreis.de
(no branch page found, status unchanged), and widened to 4 new towns
(Hoppstädten-Weiersbach, Berschweiler bei Baumholder, Fohren-Linden,
Wadern) - all empty or no-fit. Found Baumholder's first automotive
email+operating-confirmed lead, Autohaus Nahetal GmbH & Co. KG
(info@autohaus-nahetal.de, own-domain-confirmed, 4.8-4.89★ across 3
aggregators) - held back for zero English-speaking-staff evidence found
anywhere, the same guardrail already applied to Der Florist. Found
Baumholder's first two hbb leads with explicit area ties (Sydney Snaps,
Danielle Gengenbach Photography, both Pixieset-hosted) - no plain-text
email surfaced for either, contact-form only. A second, opportunistic
research track followed up standing near-misses across Wiesbaden, Stuttgart,
and KMC once Baumholder ran dry: found Wagner Immobilien Wiesbaden
(real-estate) has the strongest English-evidence hit of the day -
multiple reviews explicitly call it "your specialist for rentals to
Americans in Wiesbaden" - but its only email (info@makler-wiesbaden.de)
surfaces only on a company-branded JotForm, and a direct `site:`
search of makler-wiesbaden.de itself returned zero indexed pages from
that domain, so it was held back on the same unresolved-domain concern
as Chateau Kefraya rather than sent on an unconfirmed address. Everything
else followed up (Mr. Smart Repair, Chateau Kefraya, Autohaus Haese,
Wiesbaden dry cleaners/tailors, Stuttgart's two standing no-email leads,
KMC mobile notary/pet-groomer/junk-removal) found nothing new - Rümpel
Meister D.A.CH GmbH re-surfaced yet again and remains the same standing
declined multi-base template. **0 emails sent today, across every base
area touched** - per the never-fabricate/never-send-on-weak-evidence
guardrails, a continuation of the well-documented research-coverage gap
(WebSearch worked normally throughout; Gmail/GitHub were never reached
because nothing cleared the bar to send anywhere). **Verification sweep
resumed today** (see "Still-in-business verification" below) - the
5 oldest snapshot entries (dated 2026-08-28) hit the ~90-day re-check
window exactly today; all 5 re-checked with no closures found. **Next
for Baumholder:** education, home-services, hbb, and automotive all
remain at 0 Baumholder-specific sends after 6 research days against only
3 total sends - worth weighing the standing site-owner-escalation
recommendation seriously now, alongside a possible phone-confirmation
follow-up on Autohaus Nahetal (English evidence) and Wagner Immobilien
Wiesbaden (domain confirmation) if that ever becomes practical.

**2026-11-25: a 5th dedicated Baumholder research day, 2nd Baumholder-specific
zero-send day (1st was 2026-11-23; non-consecutive, since 2026-11-24 had 1
send) — no 2-in-a-row rotation trigger yet.** ~29 WebSearch calls. Widened
past the established Idar-Oberstein/Birkenfeld hub-town radius to Kirn and
Herrstein for the first time — both came up with no named local business at
all, not even directory noise, so not a productive new angle. Re-tried every
fully-dry category (education, home-services, hbb, automotive — all still at
0 Baumholder-specific sends) plus fresh niches in already-open categories
(restaurants, shopping, legal-business, healthcare). Genuine near-misses
found and held back, all logged individually in log.csv: Svenja's Diner and
Eckstein bar & food (Idar-Oberstein, restaurants) both have real American-fit
evidence (1950s-diner styling; a Stars and Stripes "bar with soul" feature)
but no email or own website anywhere; Der Florist/Michael Hartmann
(Idar-Oberstein, shopping) has an own-published email sourced from the City
of Idar-Oberstein's own gift-voucher-acceptance PDF — the same
first-party-municipal-source standard already used for Zum Stadtkrug/Hotel
Berghof — but held back for lacking any independent English-speaking-staff
or American-customer evidence, the same guardrail already applied to
Wiesbaden's Blumenhaus Inge (2026-10-30). Also found and not recommended:
Baumholder Army Health Clinic Physical Therapy (a US Army TRICARE facility,
not a private off-post business, same poor fit as GACO/Rolling Hills Golf
Club); Hundezentrum Kynopolis and Martins Tierpension (pet boarding,
Idar-Oberstein/Baumholder) — neither could be located with any contact info;
DHZ Reinigungs-Service (Idar-Oberstein dry cleaner) and Modern Music School
Idar-Oberstein/Birkenfeld — both phone/address only, no email, no English
evidence. One re-surfaced lead, Dr. Michelle Ferrell PsyD/East to West
Counseling, was confirmed as an already-sent KMC business (2026-09-01) whose
own send note already states she reaches Baumholder — not a new lead, logged
as `skipped_duplicate` so a future run doesn't re-research her.
2026-11-23's near-misses (Notar Collenburg, the two Idar-Oberstein GP
practices) were re-checked and remain unchanged, no new email surfaced for
any of them. **0 emails sent today** — a continuation of the documented
research-coverage gap (WebSearch worked normally for all ~29 calls;
Gmail/GitHub were never reached because nothing cleared the
publish-own-email-plus-English-evidence-plus-still-operating bar).
Verification sweep: skipped again today — all 17 snapshot businesses are
84-89 days past their last check (2026-08-28 through 2026-09-02), still just
under the ~90-day window; the oldest become due 2026-11-26, so the next run
should be able to resume the rolling sweep. **Next for Baumholder:**
education, home-services, hbb, and automotive remain fully unattempted/dry
for both Baumholder and Idar-Oberstein across 5 research days now;
restaurants (2 sent) gained two strong near-misses (Svenja's Diner, Eckstein)
worth a fetch-capable follow-up; shopping has its first
first-party-sourced-but-weak-English-evidence near-miss (Der Florist). Given
5 research days producing only 3 total sends, worth weighing the same
site-owner-escalation recommendation already standing for Wiesbaden's
hardest categories, and/or trying a third ring of towns beyond Kirn/Herrstein
(both empty today), next run.

**2026-11-24: a 4th dedicated Baumholder research day, 1 send (Hotel &
Restaurant Berghof, opening a 2nd restaurants-category contact alongside
Zum Stadtkrug).** ~45 WebSearch calls, the most exhaustive single-day
sweep yet of Baumholder/Idar-Oberstein across every remaining category
(education, home-services, hbb, automotive all still fully dry; legal-
business and healthcare both still blocked on 2026-11-23's same
near-misses - Notar Collenburg's conflicting emails, Anwaltskanzlei Hahn's
no-email status, and the two Idar-Oberstein GP practices all re-checked
with no change). Hotel & Restaurant Berghof (Korngasse 12, downtown
Baumholder, info@berghof-baumholder.de sourced from baumholder.de's own
municipal tourism page - same first-party-source standard already used for
Zum Stadtkrug) cleared the bar: English listed as a spoken language on a
hotel-aggregator profile, restaurant serves international+regional cuisine,
live booking data across 3 aggregators (~362 reviews, 8.6/10, last refresh
March 2025), no Google Maps closure flag found. New near-misses found and
held back, all logged in log.csv: Schmucksteinshop24/BK Gems/Global
Gems/Juchem GmbH (Idar-Oberstein gemstone shops, fitting the town's
"Edelsteinmetropole" identity, but only third-party-eBay-surfaced emails or
phone-only, no own-site-confirmed email); H&R Block Idar-Oberstein/
Baumholder (international tax chain explicitly serving the US military, but
no email found and 2 of 3 locations are base-access/Exchange counters, a
poor directory fit regardless); Engel & Völkers Idar-Oberstein (routes to
the Bad Kreuznach office, no local agent/email); Café Carré (likely 13+
years stale, predates the 1st Armored Division's ~2012-2013 departure, not
pursued); Edinger's Restaurant (genuine 1950-era American-customer history
per Stars and Stripes, still no email). Rolling Hills Golf Club Baumholder
e.V. found and explicitly not recommended - an Army MWR-run program, same
poor off-base-directory fit as GACO/Patch Thrift Shop. Checked the official
USAG Rheinland-Pfalz Welcome Packet directly for a curated off-post
English-speaking-provider list (the approach that worked for Wiesbaden's
Tierdermatologie Dr. Wildermuth) - found only a generic pointer to "host
nation veterinarian specialists," no names. Verification sweep: skipped
again today - all 17 snapshot businesses are ~84 days past their last
check (2026-08-28 through 2026-09-02), still just under the ~90-day
window; the oldest become due around 2026-11-26-28. **Next for
Baumholder:** education, home-services, hbb, and automotive remain fully
unattempted/dry for both Baumholder and Idar-Oberstein despite wide search
effort across 4 dedicated run-days now - worth considering the same
site-owner-outreach escalation already standing for Wiesbaden's hardest
categories, or widening the hub-town radius past Idar-Oberstein/Birkenfeld
(e.g. Idar-Oberstein's Kirn or Herrstein) next run. legal-business and
healthcare each still have a genuine-English-evidence-but-no-email
near-miss (Notar Collenburg; the two Idar-Oberstein GP practices) worth a
phone-confirmed follow-up if that ever becomes practical.

**2026-11-23: a 3rd dedicated Baumholder research day, and the base's 1st
zero-send day since opening (11-19 and 11-20 both had 1 send each, so this
does not yet trigger the 2-in-a-row rotation rule).** ~20 WebSearch calls
widened the 2026-11-20 Idar-Oberstein hub-town approach further (legal-
business, healthcare, home-services, shopping, hbb, automotive) plus tried
Birkenfeld (the Landkreis seat, ~9km from Baumholder, smaller than
Idar-Oberstein) for the first time - Birkenfeld turned up nothing beyond
generic expat-guide noise, no actual local business. Found real,
English-evidence-confirmed near-misses in legal-business (Notar Robin
Collenburg via the official Bundesnotarkammer register - but the
register's own listed email conflicts with a second third-party profile
giving a different address under an older firm name, same
never-use-conflicting-email guardrail as Hager Dental/French Nails
Ramstein, not used; Anwaltskanzlei Hahn, English-speaking per Lawzana, no
email anywhere) and healthcare (two Idar-Oberstein GP practices -
Nahetalpraxis Kaplan & Storz, Praxis Dr. Graf & Dr. Graf - both English-
listed on arzt-auskunft.de, neither with a findable email) - see log.csv
for full detail. Rümpel Meister's Baumholder/Idar-Oberstein page
re-surfaced again, still the same standing declined multi-base template.
Spent the rest of the day's research budget on direct follow-ups across
other active base areas rather than reopening parked Spangdahlem/Frankfurt
blind: Garmisch's 4Eck Restaurant/AlpenSport Total (still no email),
Wiesbaden's tailor/dry-cleaner niche (dry), and fresh KMC niches
(massage therapist, driving school, hair salon) which surfaced one new
genuine English-evidence hit - Selina's Barber & Beauty Shop,
Ramstein-Miesenbach (Planity listing explicitly states English/Spanish/
German/French service) - still blocked on no findable email. **0 emails
sent anywhere today** - a research-coverage-gap day, not an infrastructure
failure (WebSearch worked normally for all ~30+ calls across every base
area touched; Gmail/GitHub were never reached because nothing cleared the
bar to send). Verification sweep: skipped today - every one of the 17
snapshot businesses has a verification-log check dated 2026-08-28 through
2026-09-02 (82-87 days old as of today), still just under the ~90-day
re-check window; the oldest become due in the next few run-days (around
2026-11-26). **Next for Baumholder:** legal-business and healthcare both
now have a strong-fit-but-no-email near-miss each (Notar Collenburg,
pending a phone-confirmed current email; the two GP practices) worth a
direct-site/phone follow-up; home-services, shopping, hbb, education, and
automotive remain fully dry for both Baumholder and Idar-Oberstein -
Birkenfeld did not help. KMC's Selina's Barber & Beauty Shop (shopping) is
also worth a follow-up next run.

**2026-11-20:** 2nd dedicated Baumholder research day, ~40 WebSearch calls.
Confirmed the town itself is as dry as 2026-11-19 found - no business-level
directory anywhere on its own site, and even the municipal English
"health-care" page surfaced only an unrelated senior day-care service, not
a doctor or dentist. Widened the search radius to Idar-Oberstein (the
nearest larger town, ~15-20km away), the same hub-town approach that
already worked for Landstuhl/Ramstein and Grainau/Garmisch - this found
VON POLL IMMOBILIEN's Idar-Oberstein office, which holds its own trade
license from the Baumholder municipal administration and publishes
English-language listing pages, with an own-domain email
(idar-oberstein@von-poll.com) confirmed across multiple von-poll.com
property-expose pages. Sent - opens Baumholder's 2nd category
(real-estate), alongside restaurants (1 sent, 2026-11-19). Everything else
tried in both Baumholder and Idar-Oberstein (tax advisors, attorneys, a
dentist, cleaning/moving - Rumpel Meister's Baumholder/Idar-Oberstein page
re-surfaced but remains the same standing declined multi-base template,
see Known Issues precedent - restaurants, electricians, gardeners,
hairdressers) found real named businesses but no English-service evidence
combined with a genuinely published own-site email. A few spare-capacity
follow-ups on standing near-misses from Garmisch (F. Lidl
Sicherheitstechnik) and KMC (K9s in Camo) and Wiesbaden (Wagner Immobilien)
found nothing new either. **1 email sent today** - a research-coverage
gap beyond that one lead, not an infrastructure failure (WebSearch worked
normally for all ~40 calls, Gmail send succeeded cleanly, GitHub push to
follow). **Next for Baumholder:** legal-business/tax, education, and
healthcare/hbb/home-services/shopping/automotive all remain fully
unattempted or dry - try the Idar-Oberstein-widening approach again for
those categories (a second real-estate agent beyond Von Poll, an
Idar-Oberstein-based tax advisor or insurance broker with explicit English
evidence, an Idar-Oberstein tutor/school) before concluding the base has
hit its ceiling the way Wiesbaden's four hardest categories have.

**2026-11-27: Baumholder's 2nd consecutive zero-send day (11-25, 11-26)
triggered the 2026-11-11 rotation rule — moved on to Hohenfels, the next
open area in the priority list.** Baumholder stands at 3 total sends
(restaurants 2: Zum Stadtkrug, Hotel & Restaurant Berghof; real-estate 1:
VON POLL IMMOBILIEN Idar-Oberstein) after 6 dedicated research days;
education, home-services, hbb, and automotive all remain at 0. Per the
rotation rule this base is now parked — come back only to follow up on its
`researched`/strong-near-miss rows (Autohaus Nahetal's English-evidence
gap, Sydney Snaps/Danielle Gengenbach Photography's Pixieset contact
pages, Svenja's Diner/Eckstein's missing contact info, Notar
Collenburg's conflicting-email gap) rather than re-opening a full sweep.

### Hohenfels — opened 2026-11-27
USAG Bavaria's Hohenfels Training Area / JMRC. Already had before
outreach started: nothing (zero Hohenfels entries in
businesses-snapshot.json, confirmed by grep — the only prior "Hohenfels"
mentions in log.csv are incidental, naming it as a served area for
Milinsure and the Used Car Guys franchise, not a dedicated lead). All 9
categories start from zero.

| Category | Status |
|---|---|
| legal-business | ✅ 1 contacted (Notar Dr. Christian Mickisch, Neumarkt i.d.OPf. — 2026-11-27) |
| automotive, healthcare, restaurants, shopping, home-services, real-estate, education, hbb | 0 sent — see 2026-11-27 research note below |

**2026-11-27 (opening day):** ~37 WebSearch calls (a dedicated research
agent plus direct follow-ups). Hohenfels itself (~2,038 residents) has no
business-level directory of its own (markt-hohenfels.de is a
newsletter/PDF-only site) — widened to the hub towns Neumarkt in der
Oberpfalz (~20km) and Parsberg (~8km), the same hub-town pattern that
already worked for Baumholder→Idar-Oberstein and Garmisch→Grainau. One
sendable lead cleared the bar: Notar Dr. Christian Mickisch (Nürnberger
Str. 2, Neumarkt), English+French confirmed via the official
Bundesnotarkammer notary registry, own-domain email
info@notar-mickisch.de — same notary-category evidence standard already
used for KMC's Notar Dr. David Siegel. Everything else found real, named
businesses (Parsberg restaurants, VON POLL's Altdorf/Nürnberger Land real
estate office, Studienkreis/Schülerhilfe Neumarkt tutoring branches,
Neumarkt auto dealers, a Grafenwöhr-based photographer, no English-tagged
healthcare provider at all) but none combined a genuinely published
own-site email with independent English/American-fit evidence — see
log.csv for the full per-lead detail. This is the same research ceiling
already documented for broader Bavaria (16+ consecutive zero-send days
under the same methodology), not an infrastructure failure — WebSearch
worked normally throughout. Once Hohenfels proved thin, remaining research
budget went to a fresh-niche sweep in KMC/Wiesbaden (pharmacies,
equestrian stables, picture framing, tattoo studios, financial planners,
opticians, a 2nd vet clinic, wine shops, driving schools) looking for 2-4
more sends — also came back with zero candidates clearing the full bar
(near-misses: Diana's Horse Farm, Rubly Stable, Bonanza Ranch, Gabani
Tattoo — see log.csv). Wagner Immobilien Wiesbaden (the standing
real-estate near-miss) was re-checked directly and remains unresolved —
its only email still surfaces only on a third-party JotForm, not an
indexed page of its own domain. **1 email sent today, across every base
area touched** — a research-coverage-gap day rather than a quota miss,
consistent with the never-fabricate/never-send-on-weak-evidence
guardrails. **Next for Hohenfels:** try tax advisors/Steuerberater,
pharmacies, and a second real-estate/property-management search in
Neumarkt; the town is sparse enough that, like Baumholder, it may take
several more dedicated research days before most categories open.

**2026-11-30: Hohenfels research day 2, 0 sends — the exact niches flagged
after opening day (Steuerberater/tax, pharmacy, 2nd real-estate) turned up
dry.** ~40 WebSearch calls across Neumarkt i.d. Oberpfalz and Parsberg.
Real-estate: Rätzer, nm-Immobilien, PFEIFFER, Feldbusch — directory
phone/address only, no own-site email; Gloßner Immobilien has an email
(info@glossner-immo.de) but it only surfaces on Sellwerk (third-party
aggregator), never confirmed on glossner-immo.de itself, plus zero English
evidence — held back on both guardrails. VON POLL Altdorf (standing
near-miss) re-checked, still masked/placeholder-only. Pharmacies
(Löwen-Apotheke ×2, Stadt-Apotheke Parsberg, Paracelsus-Apotheke): no
English evidence for any branch. No English-confirmed dentist in
Neumarkt; the official USAG Bavaria host-nation vet PDF only flags
"some/little English" for the nearest vets (Mantel, Pressath), a
geographic stretch and weak fit either way. Education (Lernstudio
Barbarossa, Studienkreis — both have a Neumarkt branch) and a
long-running photographer (Foto Hailer GmbH, est. 1903) both came up with
no published email. Automotive and home-services found nothing beyond the
already-declined Rümpel Meister template. **0 leads cleared the full bar**
(English/American-fit evidence + own-site published email + confirmed
still-operating) — a continuation of the documented Hohenfels/Bavaria
research ceiling (now a 2nd Hohenfels research day with only 1 total
send), not an infrastructure failure; WebSearch worked normally throughout,
Gmail/GitHub were never reached because nothing cleared the bar to send.
Spare research budget also re-checked standing cross-base near-misses —
Wagner Immobilien Wiesbaden (still unresolved, email only ever surfaces on
a third-party JotForm), Autohaus Nahetal/Baumholder (still zero
English-staff evidence), Danielle Gengenbach Photography/Baumholder (site
confirmed, still no visible email), Sydney Snaps/Baumholder (couldn't
relocate it at all) — none resolved. Found Books R Magic, a Ramstein AB
on-base used bookstore with a published email, but it's base-access-only,
same poor fit as Patch Thrift Shop — not recommended. Per the rotation
rule this is Hohenfels' 1st zero-send day (opening day 2026-11-27 had 1
send), so no rotation trigger yet — one more consecutive zero-send day
would trigger a move to the next open area. Verification sweep: the next
batch (5 entries dated 2026-08-31, hitting 90 days today) was run — see
"Still-in-business verification" below; two results came back `unclear`
(American Business Center, Mobile Tierarztpraxis Mobipet) where the prior
check had found them `open` via direct-site evidence not reproduced by
today's searches — no closure signal found for either, treated as
inconclusive rather than a downgrade per the weak-evidence guardrail, and
flagged for a direct-site/Facebook re-check next pass rather than acted on.

**2026-12-01: Hohenfels research day 3, 0 Hohenfels-specific sends — a 2nd
consecutive zero-send day for this base, but research budget was redirected
mid-run rather than parked on a non-existent "next area."** ~10 WebSearch calls
tried the niches not yet attempted for Neumarkt/Parsberg (English-speaking
optician/physiotherapist/eye doctor, Umzug/Reinigung/Handwerker, Autohaus,
photographer) plus a fresh Steuerberater/Versicherungsmakler pass — every query
found real, named businesses (confirmed one new English-evidence healthcare hit,
Allgemeinarztpraxis Dr. Elisabeth Sturm-Wittl, English+French per
arzt-auskunft.de, but no contact info anywhere) but nothing cleared the
publish-own-email bar. Per the 2026-11-11 rotation rule, 2 consecutive zero-send
days would normally trigger a move to "the next open area in the list" — but
Hohenfels is the last area in the priority order (all 9 are now open), so there
is no next area to open. Interpreting the rule's intent (stop grinding a dry
area, work the accumulated backlog instead), the remaining research budget for
today was redirected to standing near-misses and fresh niches across the other
open base areas — this is what produced today's 3 actual sends, split between
Frankfurt (2) and Spangdahlem/Trier (1), both previously parked at 0 since
mid-November. See the Frankfurt corridor and Spangdahlem/Trier sections above for
the full account. **Next for Hohenfels:** come back to follow up on its own
researched/near-miss rows (Allgemeinarztpraxis Sturm-Wittl's missing contact info,
Gloßner Immobilien's third-party-only email, VON POLL Altdorf) rather than a 4th
full ground-zero sweep; otherwise keep the budget on Frankfurt/Spangdahlem, which
just proved to have room left, or the long-standing Wiesbaden/Bavaria backlogs.

**2026-12-02:** no dedicated Hohenfels research day — per the plan above, budget
stayed on Frankfurt (which produced today's 3 sends, see Frankfurt corridor
section). Gloßner Immobilien was re-checked opportunistically: still unresolved,
its email still surfaces only on the Sellwerk third-party aggregator with zero
English evidence, held back unchanged.

## Known issues (as of 2026-08-25)

Runs from 2026-08-21 through 2026-08-25 sent **zero** emails — not a
pacing problem, an infrastructure one. Status as of the 2026-08-25
afternoon run:

1. **Network egress blocked — WORKED AROUND, not fixed.** The cloud
   sandbox's default egress policy only allows a small fixed set of
   domains (npm, PyPI, Anthropic's own APIs) and there is no
   self-service way to add domains to it (checked — no such setting
   exists in claude.ai's UI as of 2026-08-25). So: **do not attempt to
   curl or WebFetch `pkacbcohrygpyapgtzpq.supabase.co` or
   `european-living.live` — it will fail every time, don't waste turns
   rediscovering this.** Instead, use the committed snapshot at
   `outreach/businesses-snapshot.json` (refreshed periodically from
   outside this sandbox) as the source of truth for what's already
   listed on-site. It won't be perfectly live, but it's close enough
   for duplicate-avoidance — freshness within a week or two beats
   blocking entirely.
2. **GitHub write access — CONFIRMED WORKING as of the 2026-08-25
   afternoon run.** `git push -u origin main` succeeded (commit
   `dcf743b`), resolving the prior 403 ("Claude doesn't have GitHub
   access to TerryL1971/European-Living-Astro for your organization")
   after the site owner installed the Claude GitHub App. One wrinkle
   seen that run: the repo checked out in **detached HEAD** at
   `origin/main`'s tip rather than on a local `main` branch — commit
   directly and `git push` will fail confusingly (no upstream). Fix
   with `git checkout -B main origin/main` before committing. If a
   future run hits a 403 again, treat it as a real regression and
   report it plainly rather than assuming user error.

If item 1 above still says "worked around, not fixed," treat it as a
real constraint, not resolved
history — don't skip the workarounds below on the assumption someone
already fixed everything.

3. **WebSearch tool itself down — occurred 2026-09-17, RESOLVED as of
   2026-09-18.** Item 1 is about the sandbox's network egress
   allowlist (curl/WebFetch to arbitrary domains); WebSearch is a
   separate first-party tool that was previously working fine through
   that same restriction. On 2026-09-17, 6 of 7 WebSearch calls
   returned `Web search error: unavailable` outright, including for
   completely generic, non-business queries (e.g. "weather
   Kaiserslautern Germany"). The one call that didn't hard-fail
   ("Ramstein Air Base news") returned only stale (2023-vintage)
   Wikipedia-type encyclopedic links — no current local-business
   results, no dates newer than 2023 — so even the "working" case was
   useless for finding real, currently-operating businesses or their
   published contact emails. Tried varying query phrasing/topic
   several times; the failure was consistent, not a one-off. Since
   this run's whole job (new-lead research, published-email discovery,
   still-open verification for both new leads and the existing-listing
   sweep) depends entirely on WebSearch, **the 2026-09-17 run sent zero
   emails and added zero new log.csv/verification-log.csv rows** rather
   than guess, reuse a stale/unconfirmed email, or skip the
   verification guardrail. On 2026-09-18, WebSearch worked normally
   again for every query (roughly a dozen calls, no errors) — treat the
   2026-09-17 outage as resolved unless a future run hits it again, in
   which case treat that as a new regression and report it plainly, per
   the same policy as item 2's GitHub-403 case.
   **Also confirmed 2026-09-18: after a `git checkout -B main
   origin/main`, always run `git fetch origin main` first and check
   `git log --oneline -3 origin/main` shows the expected recent
   history before trusting a stale local `origin/main` ref — this run's
   first push attempt was rejected as non-fast-forward because the
   09-17 run's commit had, in fact, reached the real remote (it just
   hadn't been fetched locally yet), which briefly looked like a lost
   commit but wasn't.**

4. **Gmail send_message transient failure — occurred 2026-09-30, RESOLVED
   as of 2026-10-01.** The 2nd of 4 planned sends (Sprachschule Aktiv
   Kaiserslautern) returned "The service is currently unavailable" from
   the Gmail MCP tool. The call immediately before it and the two
   immediately after (sent in the same batch) all succeeded normally, so
   this looked like a one-off blip rather than a broken pipe — but per the
   guardrail ("if Gmail sending fails... stop immediately"), the run did
   not retry that specific send and stopped at 3 successful sends for the
   day instead of pushing to 4. The lead was logged `researched` (not
   `sent`, not `skipped_*`) so a future run retries the actual send
   without re-researching or risking a duplicate email. On 2026-10-01 the
   retry send to the same address succeeded immediately, no errors —
   treat the 2026-09-30 event as resolved unless a future run hits it
   again, in which case treat that as a new regression and report it
   plainly (per the same policy as items 2 and 3).

## Still-in-business verification

Goal: keep the live directory free of businesses that have permanently
closed, moved away from the base area, or lost their English-speaking
service. This runs as part of every outreach run — it is not a separate
routine.

**Two checks per run:**

1. **New leads (blocking) — always.** Before emailing any new lead,
   confirm via web search that it's a real, currently-operating
   business: its own website resolves and isn't parked/expired, and its
   Google Maps / Google Business listing is **not** marked "Permanently
   closed" or "Temporarily closed". If it looks closed, do **not**
   email — log it in `outreach/log.csv` as `skipped_closed` with a note,
   and move to the next lead.

2. **Existing listings (sampling) — 3-5 per run.** Pick 3-5 businesses
   from `outreach/businesses-snapshot.json` (prefer `is_visible: true`,
   `consent_status: confirmed`) that are **not** already in
   `outreach/verification-log.csv` with a check in the last ~90 days.
   Rotate through base areas / categories so coverage stays even. For
   each, do the same web check as above, plus a quick sanity look at
   recent reviews (any from the last 6-12 months = clearly still open).
   **Note (2026-09-03):** the 17-business snapshot has now been fully
   swept — every entry has a check dated within the last ~week except
   one ambiguous duplicate row ("Used Car Guys", spangdahlem, no
   location suffix) that appears to be the same physical business as
   the already-checked "The Used Car Guys - Spangdahlem." Re-checking
   any of them this soon would violate the 90-day spacing / "don't
   batch to catch up" guardrail for no real benefit, so the 2026-09-03
   run did zero new verification-log rows. Resume this sampling once
   entries start aging past ~90 days, or once new confirmed listings
   from this outreach start appearing in a refreshed snapshot.
   **Still true as of 2026-09-04:** re-checked before this run — every
   one of the 17 snapshot entries is still dated within the last ~week,
   so the 2026-09-04 run also did zero new verification-log rows (same
   reasoning, nothing has aged out yet).
   **Still true as of 2026-09-07:** re-checked before this run — the
   oldest verification-log entries (2026-08-21/08-28) are only ~2-3
   weeks old, nowhere near the ~90-day re-check window, so the
   2026-09-07 run also did zero new verification-log rows. Resume this
   sampling once entries start aging past ~90 days (earliest around
   late November 2026) or once a refreshed snapshot adds new confirmed
   listings from this outreach.
   **Still true as of 2026-09-08:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~11 days old, still nowhere
   near the ~90-day window, so the 2026-09-08 run also did zero new
   verification-log rows (same reasoning). Today's outreach leads (Sarah
   Havens Photography, Lena Jones, Studio MS Photography, Gerardini
   Photo, Porscha Herron) are all solo/home-based businesses without
   Google Maps listings to check, so their "still open" check for step
   4 relied on active-site/recent-content evidence instead (see log.csv
   notes) rather than a Maps closure flag.
   **Still true as of 2026-09-09:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~12 days old, still nowhere
   near the ~90-day window, so the 2026-09-09 run also did zero new
   verification-log rows (same reasoning). Today's 4 new home-services
   leads (Thompson Cleaning Service KMC, G&G International Movers,
   Möbelspedition Sander, Teppichreinigung24) were all confirmed
   still-operating via web search (active sites/directory listings, no
   Maps closure flags) before sending — see log.csv notes for evidence
   per lead.
   **Still true as of 2026-09-10:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~13 days old, still nowhere
   near the ~90-day window, so the 2026-09-10 run also did zero new
   verification-log rows (same reasoning). Today's 4 new leads (Trophy
   Center, StimmWerkstatt, Marta Sobczak Photography, Military Services
   Germany/Käsemann Catering) were all confirmed still-operating via web
   search (active sites, current reviews, no closure flags) before
   sending — see log.csv notes for evidence per lead.
   **Still true as of 2026-09-11:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~14 days old, still nowhere
   near the ~90-day window, so the 2026-09-11 run also did zero new
   verification-log rows (same reasoning). Today's 4 new legal-business
   leads (Notar Dr. David Siegel, Top Gun Tax Solutions, Walsh Agency,
   Winter Agency) were all confirmed still-operating via web search
   (active sites/local news/current reviews, no closure flags) before
   sending — see log.csv notes for evidence per lead.
   **Still true as of 2026-09-14:** re-checked before this run (skipped
   the weekend per the Mon-Fri cron) — oldest verification-log entries
   (2026-08-28) are ~17 days old, still nowhere near the ~90-day window,
   so the 2026-09-14 run also did zero new verification-log rows (same
   reasoning). Today's 4 new leads (Benny's Doggy Depot, eBike Store
   Kaiserslautern, Gärtnerei Hanns, J. Blaze) were all confirmed
   still-operating via web search (active sites, current reviews, explicit
   "permanently closed" checks came back negative for all four) before
   sending — see log.csv notes for evidence per lead.
   **Still true as of 2026-09-15:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~18 days old
   (`git log -1 --format=%ad -- outreach/verification-log.csv` confirms the
   file itself was last touched 2026-09-02), still nowhere near the ~90-day
   window, so the 2026-09-15 run also did zero new verification-log rows
   (same reasoning). Today's 3 new healthcare leads (Chiropractic White
   Ramstein, American Ramstein Chiropractic, EO-Chiropractic) were all
   confirmed still-operating via web search (active sites, current 2026
   Yelp/Facebook reviews, no closure signals) before sending — see log.csv
   notes for evidence per lead.
   **Still true as of 2026-09-16:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~19 days old, still nowhere
   near the ~90-day window, so the 2026-09-16 run also did zero new
   verification-log rows (same reasoning). Today's 4 new restaurant leads
   (Burgschänke Nanstein, Cockpit Lounge, The Big Emma, Chacarero
   Steakhouse) were all confirmed still-operating via web search before
   sending — see log.csv notes for evidence per lead, including the extra
   digging done on The Big Emma to resolve a stale/contradicted Yelp
   "permanently closed" review (no actual Maps closure flag, strong
   contrary evidence from the business's own site, Facebook, and a current
   same-address Yelp listing under "Zur Dicken Emma").
   **2026-09-17: zero new verification-log rows, for two independent
   reasons.** First, same as every prior run: the oldest
   verification-log entries (2026-08-28) are ~20 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown
   since the 2026-09-03 full sweep. Second, moot this run anyway — see
   Known Issues #3: WebSearch itself was down for nearly every query, so
   no read-only web verification (new-lead or existing-listing) could be
   done even if entries had aged out. No new outreach leads were
   researched or sent today either, for the same reason.
   **Still true as of 2026-09-18:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~21 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown
   since the 2026-09-03 full sweep, so the 2026-09-18 run also did zero
   new verification-log rows (same reasoning). WebSearch itself worked
   normally today (see Known Issues #3) — confirmed via a live test
   query before relying on it for research. Today's 3 new leads (C & K
   Children's House, Chiropraxis White Kaiserslautern, Musikschule Abt)
   were all confirmed still-operating via web search (active
   sites/directories, no closure signals, consistent contact info across
   independent sources) before sending — see log.csv notes for evidence
   per lead.
   **Still true as of 2026-09-21:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~24 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown since
   the 2026-09-03 full sweep, so the 2026-09-21 run also did zero new
   verification-log rows (same reasoning). Today's 4 new leads (K&M
   Computer Kaiserslautern, Grace Studio, Sweeney Irish Dance, Loveless
   Academy of Karate & Kobudo) were all confirmed still-operating via web
   search (active sites/directories/Facebook, 2026-dated activity, no
   closure signals) before sending — see log.csv notes for evidence per
   lead.
   **Still true as of 2026-09-22:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~25 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown since
   the 2026-09-03 full sweep (confirmed via `git log -1 --format=%ad --
   outreach/businesses-snapshot.json`, still dated 2026-08-28) — every
   snapshot entry has already been checked within the last ~90 days, so
   there was nothing eligible to re-verify and the 2026-09-22 run did zero
   new verification-log rows (same reasoning as every run since
   2026-09-03). Today's 3 new real-estate leads (Piscione Immobilien, TLA
   Rentals, HousingOffice.com) were all confirmed still-operating via web
   search (active sites with current 2026-dated content/listings, recent
   Facebook activity, no closure signals) before sending — see log.csv
   notes for evidence per lead.
   **Still true as of 2026-09-23:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~26 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown since
   the 2026-09-03 full sweep (confirmed via `git log -1 --format=%ad --
   outreach/businesses-snapshot.json`, still dated 2026-08-28) — every
   snapshot entry has already been checked within the last ~90 days, so
   there was nothing eligible to re-verify and the 2026-09-23 run did zero
   new verification-log rows (same reasoning as every run since 2026-09-03).
   Today's 3 new legal-business leads (MIRASCON Insurance Agency, Salusso
   Translations, Fachübersetzungsdienst Kaiserslautern) were all confirmed
   still-operating via web search before sending — see log.csv notes for
   evidence per lead, including the extra check done on MIRASCON to confirm
   its Yelp "Closed" tag was just an after-hours status flag (posted 9-5
   hours), not a permanent-closure marker.
   **Still true as of 2026-09-24:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~27 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown since
   the 2026-09-03 full sweep (confirmed via `git log -1 --format=%ad --
   outreach/businesses-snapshot.json`, still dated 2026-08-28) — every
   snapshot entry has already been checked within the last ~90 days, so
   there was nothing eligible to re-verify and the 2026-09-24 run did zero
   new verification-log rows (same reasoning as every run since 2026-09-03).
   Today's 3 new healthcare leads (Landstuhl American Dentistry, Pediatric
   Castle/Ritterdoc's, Praxis Schmalhofer) were all confirmed still-operating
   via web search before sending — see log.csv notes for evidence per lead.
   **Still true as of 2026-09-25:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~28 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown since
   the 2026-09-03 full sweep (confirmed via `git log -1 --format=%ad --
   outreach/businesses-snapshot.json`, still dated 2026-08-28) — every
   snapshot entry has already been checked within the last ~90 days, so
   there was nothing eligible to re-verify and the 2026-09-25 run did zero
   new verification-log rows (same reasoning as every run since 2026-09-03).
   Today's 4 new home-services leads (Rainbow Farm, Wash To Go, Inas
   Umzuege & Transporte, iPhone Sales and Repair) were all confirmed
   still-operating via web search before sending — see log.csv notes for
   evidence per lead, including the extra check on Rainbow Farm to confirm
   its own-site-announced Sept 10-Oct 25 "Betriebsferien" is a scheduled
   annual holiday, not a closure. Farm Kennel/Pet Holiday Kennel was
   researched but held back from sending — a found Impressum email wasn't
   backed by any evidence newer than 2017, too thin to send on confidently
   though not closure evidence either (see log.csv).
   **Still true as of 2026-09-28:** re-checked before this run (skipped
   the weekend per the Mon-Fri cron) — oldest verification-log entries
   (2026-08-28) are ~31 days old, still nowhere near the ~90-day window,
   and the 17-business snapshot hasn't grown since the 2026-09-03 full
   sweep (confirmed via `git log -1 --format=%ad -- outreach/businesses-snapshot.json`,
   still dated 2026-08-28) — every snapshot entry has already been checked
   within the last ~90 days, so there was nothing eligible to re-verify and
   the 2026-09-28 run did zero new verification-log rows (same reasoning as
   every run since 2026-09-03). Today's 5 new restaurant leads (Trattoria
   da Salvatore, Tida Thai Restaurant, Restaurant Akropolis, Glockencafe,
   Weberstuebchen) were all confirmed still-operating via web search before
   sending — see log.csv notes for evidence per lead, including the extra
   check on Restaurant Akropolis to confirm a separate "CLOSED" Yelp listing
   belongs to a prior address the business moved from, not its current
   Schulstrasse 14 location. Pizzeria Ristorante Pico Bello was found
   permanently closed and logged `skipped_closed` without emailing.
   **Still true as of 2026-09-29:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~32 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown since
   the 2026-09-03 full sweep (confirmed via `git log -1 --format=%ad --
   outreach/businesses-snapshot.json`, still dated 2026-08-28) — every
   snapshot entry has already been checked within the last ~90 days, so
   there was nothing eligible to re-verify and the 2026-09-29 run did zero
   new verification-log rows (same reasoning as every run since 2026-09-03).
   Today's 3 new shopping leads (SecondPlus, KFI Kaufhaus für Import, Delker
   Optik) were all confirmed still-operating via web search before sending —
   see log.csv notes for evidence per lead. Candy-Shop GmbH was researched
   but held back from sending: a 2014 insolvency record plus no current
   site/contact makes its status genuinely unclear, not confirmed closed.
   **Still true as of 2026-09-30:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~33 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown since
   the 2026-09-03 full sweep (confirmed via `git log -1 --format=%ad --
   outreach/businesses-snapshot.json`, still dated 2026-08-28) — every
   snapshot entry has already been checked within the last ~90 days, so
   there was nothing eligible to re-verify and the 2026-09-30 run did zero
   new verification-log rows (same reasoning as every run since 2026-09-03).
   Today's 4 new education leads (Study Rooms, Sprachschule Aktiv
   Kaiserslautern, TanzSportVerein Ramstein, Lernstudio Barbarossa
   Kaiserslautern) were all confirmed still-operating via web search before
   attempting to send — see log.csv notes for evidence per lead, including
   catching a 13-year-stale 2013 news-article email for a re-surfaced
   "Children's Learning Academy" address variant and correctly declining to
   reuse it. One of the four (Sprachschule Aktiv) was verified open but its
   send failed on a Gmail-side "service currently unavailable" error, not a
   verification issue — see Known Issues for a new item on this.
   **Still true as of 2026-10-01:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~34 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown since
   the 2026-09-03 full sweep (confirmed via `git log -1 --format=%ad --
   outreach/businesses-snapshot.json`, still dated 2026-08-28) — every
   snapshot entry has already been checked within the last ~90 days, so
   there was nothing eligible to re-verify and the 2026-10-01 run did zero
   new verification-log rows (same reasoning as every run since 2026-09-03).
   Today's run opened with a retry of the 2026-09-30 Sprachschule Aktiv
   Kaiserslautern send that failed on a Gmail-side error — it succeeded
   cleanly this time (see Known Issues #4, now resolved). The 3 new
   real-estate leads (United Sponsor Service, TDYHOMES, Insight Living)
   were all confirmed still-operating via web search (active sites with
   matching imprint/contact details, current Google/Facebook reviews, no
   closure signals) before sending — see log.csv notes for evidence per
   lead.
   **Still true as of 2026-10-02:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~35 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown
   since the 2026-08-29 commit that added it (confirmed via `git log -1
   --format=%ad -- outreach/businesses-snapshot.json`) — every snapshot
   entry has already been checked within the last ~90 days, so there was
   nothing eligible to re-verify and the 2026-10-02 run did zero new
   verification-log rows (same reasoning as every run since 2026-09-03).
   Today's 3 new legal-business leads (Rechtsanwältin
   Göbelsmann-Schweitzer, Kanzlei Schaumlöffel, RAAC) were all confirmed
   still-operating via web search (active sites, current independent
   review-portal ratings, no closure signals) before sending — see
   log.csv notes for evidence per lead. Resume the existing-listing
   sampling once entries start aging past ~90 days (early-to-mid
   December 2026 for the oldest ones) or once a refreshed snapshot adds
   new confirmed listings from this outreach.
   **Still true as of 2026-10-05:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~38 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown
   since the 2026-08-29 commit that added it (confirmed via `git log -1
   --format=%ad -- outreach/businesses-snapshot.json`) — every snapshot
   entry has already been checked within the last ~90 days, so there was
   nothing eligible to re-verify and the 2026-10-05 run also did zero new
   verification-log rows (same reasoning as every run since 2026-09-03).
   Today's 5 new healthcare leads (Hautarztpraxis Dr. Karin Claren,
   VetCare Veterinary Clinic Kaiserslautern, Erlebte Paarberatung, American
   Speech Therapy/DLZ Ramstein, Psychotherapy Practice Shirlene Oduber)
   were all confirmed still-operating via web search (active sites/
   directory listings updated within 2026, no closure signals) before
   sending — see log.csv notes for evidence per lead. Resume the
   existing-listing sampling once entries start aging past ~90 days
   (late November/early December 2026 for the oldest ones) or once a
   refreshed snapshot adds new confirmed listings from this outreach.
   **Still true as of 2026-10-06:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~39 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown
   since the 2026-08-29 commit that added it (confirmed via `git log -1
   --format=%ad -- outreach/businesses-snapshot.json`) — every snapshot
   entry has already been checked within the last ~90 days, so there was
   nothing eligible to re-verify and the 2026-10-06 run also did zero new
   verification-log rows (same reasoning as every run since 2026-09-03).
   Today's new-lead verification step (check 1, not the existing-listing
   sweep) caught a real closure before any email went out: Marcus Herbst
   Bäckerei was independently confirmed permanently closed via a December
   2025 Facebook post plus a Restaurant Guru closure flag, and was logged
   `skipped_closed` rather than emailed. The 3 new shopping leads sent
   today (Ramstein Flowers, Stützel Buchhandlung, American Nail Spa) were
   all confirmed still-operating via web search (active sites/current
   2026 reviews, no closure signals) before sending — see log.csv notes
   for evidence per lead. Two more shopping leads (French Nails Ramstein,
   Barbarossa Bäckerei's Landstuhl branch) were researched but held back
   on a location/branch-ownership-mismatch concern rather than sent on
   weak confidence — see log.csv notes.
   **Still true as of 2026-10-07:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~40 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown
   since the 2026-08-29 commit that added it (confirmed via `git log -1
   --format=%ad -- outreach/businesses-snapshot.json`) — every snapshot
   entry has already been checked within the last ~90 days, so there was
   nothing eligible to re-verify and the 2026-10-07 run also did zero new
   verification-log rows (same reasoning as every run since 2026-09-03).
   Today's new-lead research (home-services, then real-estate, then a
   healthcare/legal-business spot-check) found zero leads meeting the
   publish-own-email bar — see the "Next for KMC" note above for the
   full near-miss list — so zero emails went out today, a research-depth
   gap rather than an infrastructure failure (WebSearch/Gmail/GitHub all
   worked normally).
   **Still true as of 2026-10-08:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~41 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown
   since the 2026-08-29 commit that added it (confirmed via `git log -1
   --format=%ad -- outreach/businesses-snapshot.json`) — every snapshot
   entry has already been checked within the last ~90 days, so there was
   nothing eligible to re-verify and the 2026-10-08 run also did zero new
   verification-log rows (same reasoning as every run since 2026-09-03).
   Today's new-lead research (see "Next for KMC" note above) was a second
   consecutive zero-send day — roughly 30 WebSearch calls across a wide
   set of new home-services/real-estate/adjacent niches, plus direct
   follow-ups on 2026-10-07's strongest near-misses, found nothing
   meeting the publish-own-email bar, so zero emails went out today
   either. This is a research-depth gap, not an infrastructure failure —
   WebSearch, Gmail, and GitHub push all worked normally.
   **Still true as of 2026-10-09:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~42 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown
   since the 2026-08-29 commit that added it (confirmed via `git log -1
   --format=%ad -- outreach/businesses-snapshot.json`) — every snapshot
   entry has already been checked within the last ~90 days, so there was
   nothing eligible to re-verify and the 2026-10-09 run also did zero new
   verification-log rows (same reasoning as every run since 2026-09-03).
   This was also a zero-send day (see below), so there was no new-lead
   verification (check 1) to perform either.
   **2026-10-09: a third consecutive zero-send day, and the hardest
   research day yet** — ~45 WebSearch calls across restaurants (BBQ,
   American breakfast cafe, 2 ice cream cafes, 3 Indian restaurants, 2
   Vietnamese restaurants), healthcare (3 veterinary practices pulled
   directly off the Ramstein AB Welcome Packet's own June-2026
   "English-speaking host-nation veterinarian" list, plus fresh
   OBGYN/dentist/physio searches), shopping (toy store, maternity/baby
   store, a second American-import grocery), and legal-business (ABC
   Travel Service — a strong American-military-travel-market fit since
   1987 — plus a fresh insurance-broker/tax-advisor pass) turned up real,
   clearly-still-operating businesses with genuine English-service fit in
   several cases (the 3 Welcome-Packet vets, Minh Lien's confirmed
   English menu, ABC Travel Service's military-market specialty) but
   **not one published email** — see log.csv for all 16 KMC leads logged
   today. A sanity check (re-searching a known-good 2026-09-04 lead,
   RFP Steuerberatung) confirmed WebSearch itself is working normally;
   it's simply not surfacing indexed contact pages for today's specific
   queries, not a repeat of the 2026-09-17 WebSearch outage. Followed up
   directly on 2026-09-28's two remaining no-email restaurant leads
   (Restaurant Alexandros, Thai Thai Orchidee) — no new email surfaced for
   either, status unchanged.
   Given three dry days in a row on top of KMC's already-deep coverage
   (healthcare 17, shopping 15, restaurants/legal-business/education 14
   each, real-estate 13, home-services 12, hbb 6 at its documented
   ceiling, automotive pre-existing), today also took a first exploratory
   look at **Wiesbaden** (next in priority order) to test whether KMC is
   genuinely approaching research saturation for this search-only
   methodology: 2 Wiesbaden restaurant leads with confirmed English
   menus (Château Kefraya, Bäckerbrunnen Die Altstadtkneipe) were found,
   but neither had a published email either, so Wiesbaden is not yet
   "started" in the sense of having a sent email.
   **Recommendation for the next run:** several of today's KMC near-misses
   have a confirmed own-domain or official status that a direct-site read
   would likely resolve (India Palace's own website per InYourPocket,
   Tierarztpraxis Dr. Weisgerber's confirmed domain
   tierarztpraxis-weisgerber.de, ABC Travel Service) — worth trying again
   with slightly different query phrasing before assuming no email exists.
   But if a 4th day in KMC's remaining niches also runs dry, seriously
   consider (a) formally moving the primary focus to Wiesbaden, since KMC
   now has real depth in 8 of 9 categories, or (b) asking the site owner
   whether any business owners have reached out directly to list
   themselves, since the search-only methodology may simply be hitting
   its practical ceiling for this base.
   **Still true as of 2026-10-12:** re-checked before this run (skipped the
   weekend per the Mon-Fri cron) — oldest verification-log entries
   (2026-08-28) are ~45 days old, still nowhere near the ~90-day window,
   and the 17-business snapshot hasn't grown since the 2026-08-29 commit
   that added it (confirmed via `git log -1 --format=%ad --
   outreach/businesses-snapshot.json`) — every snapshot entry has already
   been checked within the last ~90 days, so there was nothing eligible to
   re-verify and the 2026-10-12 run also did zero new verification-log
   rows (same reasoning as every run since 2026-09-03). The 3 new leads
   sent today (Tierdermatologie Dr. Wildermuth, Wynning Photography, Lynde
   Elise Photography) were all confirmed still-operating before sending —
   see log.csv notes for evidence per lead (Ramstein AB Welcome Packet
   citation + aggregator reviews for the vet clinic; active own-site/
   official-directory listings for both photographers).
2026-10-12: following the 2026-10-09 recommendation, this run formally
shifted primary focus to **Wiesbaden** after three consecutive KMC
dry/near-dry days and KMC already having real depth in 8 of 9 categories.
~25 WebSearch calls across healthcare (dentists, chiropractors, vets,
counselors), legal-business (tax advisors, lawyers, insurance brokers),
real-estate, restaurants, hbb, home-services, and automotive found
Wiesbaden to be a similarly hard base to mine via search-only methodology
at first pass (most categories returned real, named businesses but no
published email), but three leads cleared the bar and were sent: an
English-speaking veterinary dermatologist literally named on Ramstein AB's
own June 2026 Welcome Packet (own-domain email), plus two home-based
photographers sourced from USAG Wiesbaden's own official Home Based
Business Directory (Nov 2025 edition) — the same official-garrison-roster
precedent already used for Porscha Herron Personal Training in KMC
(2026-09-08). This opens Wiesbaden's healthcare and hbb categories.
Restaurants turned up the most leads by volume (6 new + 2 from 2026-10-09
= 8) but zero emails among them — worth a dedicated email-finding pass
next run before researching more Wiesbaden restaurants. AS Immobilien
(real-estate) is a standout near-miss: an explicit Trustpilot review
praises its handling of a rental for an American/expat tenant, but no
working domain/email surfaced — worth chasing specifically. automotive,
shopping, home-services, and education are all still fully unresearched
for Wiesbaden.
2026-10-13: re-checked before this run — oldest verification-log entries
(2026-08-28) are ~46 days old, still nowhere near the ~90-day window, and
the 17-business snapshot hasn't grown since the 2026-08-29 commit that
added it (confirmed via `git log -1 --format=%ad -- outreach/businesses-snapshot.json`)
— every snapshot entry has already been checked within the last ~90
days, so there was nothing eligible to re-verify and the 2026-10-13 run
also did zero new verification-log rows (same reasoning as every run
since 2026-09-03). Today's new-lead verification (check 1) resolved
yesterday's AS Immobilien near-miss: the owner Arthur Schultek's own
Trustpilot business reply published info@as-immobilien-wiesbaden.com
under his real name/title, consistent across multiple reviews, and his
en.as-immobilien-wiesbaden.com profile page confirmed the domain is
live — sent. Obermayr Europa-Schule Campus Stauferland (education, new
category) was confirmed current via the City of Wiesbaden's own school
guide plus 2025/2026/2027-dated enrollment PDFs on the school's own
domain — sent. Stacey Brenner Photography (hbb) was sourced from the
same official USAG Wiesbaden HBB Directory as Wynning/Lynde Elise
(2026-10-12) but today also independently corroborated via her own live
site, Facebook, and Instagram — sent. A second HBB directory lead, Four
Twigs Photography, was held back rather than sent: today's deeper check
found a blog post about co-owner Nick Chopp's separate car-care business
describing a relocation to Honolulu, HI, conflicting with the business's
own Wiesbaden-based site/Facebook page — logged `researched` pending a
direct-site resolution rather than sent on an unresolved location
conflict. Three more leads (Transport Klose GmbH, I.D Handyman, Autohaus
Haese) were strong fits with no email ever confirmed on their own sites
(Transport Klose's email appeared only on third-party directories, the
same never-confirmed-on-own-site pattern flagged repeatedly for KMC leads
like Hager Dental/Roadhouse Ktown/LBS Cargo) — logged `skipped_no_email`.
MTR Legal Wiesbaden was logged `researched` rather than sent: it has a
dedicated English-language Wiesbaden page and a general firm email, but
no Wiesbaden-specific contact and a larger corporate-client fit than the
other legal-business leads sent so far.
**2026-10-14: re-checked before this run** — oldest verification-log
entries (2026-08-28) are ~47 days old, still nowhere near the ~90-day
window, and the 17-business snapshot hasn't grown since the 2026-08-29
commit that added it (confirmed via `git log -1 --format=%ad --
outreach/businesses-snapshot.json`) — every snapshot entry has already
been checked within the last ~90 days, so there was nothing eligible to
re-verify and the 2026-10-14 run also did zero new verification-log rows
(same reasoning as every run since 2026-09-03).
**2026-10-14 was Wiesbaden's first zero-send day.** Following
2026-10-13's recommendation, today opened with shopping — Wiesbaden's
one fully-unresearched category — and ran roughly 20 WebSearch calls
across American/import grocery, English bookstore, tailor, pet
store/vet, nail salon, optician, furniture, bike shop, computer/phone
repair, and secondhand/vintage niches. Real businesses turned up in
several (The American Store, KFI Store, City-Bike Wiesbaden) but none
cleared the publish-own-email bar — see log.csv for all three. A second
pass followed up 2026-10-13's automotive/home-services near-misses
(Autohaus Haese, Transport Klose) with more targeted site-specific
queries; both resolved to the same outcome, an email that only ever
appears on third-party directories, never the business's own site, so
the never-fabricate guardrail still applies and both remain
`skipped_no_email`. A new automotive lead, Military AutoSource/MAS
Wiesbaden (an explicit US-military-market dealer with a multi-year Stars
and Stripes "Best of Germany" award history), was found but had no
findable Wiesbaden-specific contact. The HBB Directory yielded three
more candidates beyond 2026-10-12/13's photographers (Homemade by Gia,
Ksal Beauty and Spa, Angel Face Beauty Studio) but, unlike those three,
none of today's three have any independent corroboration (no own site,
Facebook, or Instagram) beyond the Nov 2025 directory PDF itself, and
Angel Face's name also collides with a differently-owned US business of
the same name — all three logged `researched` and held back rather than
sent on a bare, uncorroborated, 11-month-old self-reported listing. This
is a research-coverage gap, not an infrastructure failure — WebSearch
ran cleanly for all ~40 queries today, and Gmail/GitHub were never
reached because nothing cleared the bar to send. Per the
never-fabricate/don't-send-on-weak-confidence guardrails, **0 emails
were sent today**. This mirrors KMC's 2026-10-07/08/09 dry-day pattern;
unlike that case there's no second base area to pivot to yet (Bavaria is
next in priority order but not yet started) — the better next move is
probably resolving one of today's three held-back hbb leads (a direct
Facebook search) or a fresh restaurants/healthcare email-finding pass,
per the "Next for Wiesbaden" note above, before trying Bavaria cold.
**2026-10-15: re-checked before this run** — oldest verification-log
entries (2026-08-28) are ~48 days old, still nowhere near the ~90-day
window, and the 17-business snapshot hasn't grown since the 2026-08-29/30
commit that added it (confirmed via `git log -1 --format=%ad --
outreach/businesses-snapshot.json`) — every snapshot entry has already
been checked within the last ~90 days, so there was nothing eligible to
re-verify and the 2026-10-15 run also did zero new verification-log rows
(same reasoning as every run since 2026-09-03). Today's new-lead
verification (check 1) confirmed Frankfurt International School/Wiesbaden
Campus is current and operating (Feb 2026 principal-search brief, a
published 2026-27 tuition schedule) before sending — see log.csv for the
full evidence trail. A wide research pass across six of Wiesbaden's
remaining weak categories (restaurants, real-estate, legal-business,
automotive, home-services, healthcare) plus a follow-up on 2026-10-14's
three held-back hbb leads again found real, named businesses in most
niches but only FIS Wiesbaden cleared the publish-own-email-plus-fit bar
— one send today, same research-depth-gap pattern as KMC's 2026-10-07/08/09
and Wiesbaden's own 2026-10-14, not an infrastructure failure
(WebSearch/Gmail/GitHub all worked normally).
**Still true as of 2026-10-16:** re-checked before this run — oldest
verification-log entries (2026-08-28) are ~49 days old, still nowhere
near the ~90-day window, and the 17-business snapshot hasn't grown since
the 2026-08-29/30 commit that added it (confirmed via `git log -1
--format=%ad -- outreach/businesses-snapshot.json`) — every snapshot
entry has already been checked within the last ~90 days, so there was
nothing eligible to re-verify and the 2026-10-16 run also did zero new
verification-log rows (same reasoning as every run since 2026-09-03).
Today's new-lead verification (check 1) confirmed Rosenkindergarten
(Obermayr) is current via its own 2026 holiday-plan and pre-registration
PDFs on the obermayr.com domain before sending — see log.csv for the
evidence trail.
**Still true as of 2026-10-19:** re-checked before this run (skipped the
weekend per the Mon-Fri cron) — oldest verification-log entries
(2026-08-28) are ~52 days old, still nowhere near the ~90-day window, and
the 17-business snapshot hasn't grown since the 2026-08-29/30 commit that
added it (confirmed via `git log -1 --format=%ad --
outreach/businesses-snapshot.json`) — every snapshot entry has already
been checked within the last ~90 days, so there was nothing eligible to
re-verify and the 2026-10-19 run also did zero new verification-log rows
(same reasoning as every run since 2026-09-03; the ~90-day window starts
opening up around late November 2026 for the oldest entries). Today's
new-lead verification (check 1) confirmed KERN Global Language Services'
Wiesbaden office is current and operating — own-site location page active
(in continuous operation since 2001, per its own history), no Google Maps
"permanently closed"/"temporarily closed" flag found anywhere, no
parked-domain or dead-site signal — before sending. See log.csv for the
full evidence trail and for every no-email/held-back lead from today's
legal-business/home-services/shopping/restaurants research pass.
**Still true as of 2026-10-20:** re-checked before this run — oldest
verification-log entries (2026-08-28) are ~53 days old, still nowhere
near the ~90-day window, and the 17-business snapshot hasn't grown since
the 2026-08-29/30 commit that added it (confirmed via `git log -1
--format=%ad -- outreach/businesses-snapshot.json`) — every snapshot
entry has already been checked within the last ~90 days, so there was
nothing eligible to re-verify and the 2026-10-20 run also did zero new
verification-log rows (same reasoning as every run since 2026-09-03; the
window starts opening up late November 2026 for the oldest entries).
This was also a zero-send day (see "Next for Wiesbaden" above), so there
was no new-lead verification (check 1) to perform either.

   **Still true as of 2026-10-21:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~54 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown since
   the 2026-08-29/30 commit that added it (confirmed via `git log -1
   --format=%ad -- outreach/businesses-snapshot.json`) — every snapshot
   entry has already been checked within the last ~90 days, so there was
   nothing eligible to re-verify and the 2026-10-21 run also did zero new
   verification-log rows (same reasoning as every run since 2026-09-03; the
   window starts opening up late November 2026 for the oldest entries). This
   was also a zero-send day across both Wiesbaden and Bavaria (see the
   Bavaria section above), so there was no new-lead verification (check 1)
   to perform either.

   **Still true as of 2026-10-22:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are ~55 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown since
   the 2026-08-29/30 commit that added it (confirmed via `git log -1
   --format=%ad -- outreach/businesses-snapshot.json`) — every snapshot
   entry has already been checked within the last ~90 days, so there was
   nothing eligible to re-verify and the 2026-10-22 run also did zero new
   verification-log rows (same reasoning as every run since 2026-09-03; the
   window starts opening up late November 2026 for the oldest entries). This
   was also a zero-send day across Bavaria (see the Bavaria section above
   for the full ~40-query research account), so there was no new-lead
   verification (check 1) to perform either.

   **Still true as of 2026-10-23:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are 56 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot hasn't grown
   (confirmed via `git log -1 --format=%ad -- outreach/businesses-snapshot.json`)
   — every snapshot entry has already been checked within the last ~90
   days, so there was nothing eligible to re-verify and the 2026-10-23 run
   also did zero new verification-log rows (same reasoning as every run
   since 2026-09-03). This was also a zero-send day across both Bavaria and
   Wiesbaden (see the Bavaria section above for the full account), so there
   was no new-lead verification (check 1) to perform either.

   **Still true as of 2026-10-26:** re-checked before this run (skipped the
   weekend per the Mon-Fri cron) — oldest verification-log entries
   (2026-08-28) are 59 days old, still nowhere near the ~90-day window, and
   the 17-business snapshot hasn't grown (confirmed via `git log -1
   --format=%ad -- outreach/businesses-snapshot.json`) — every snapshot
   entry has already been checked within the last ~90 days, so there was
   nothing eligible to re-verify and the 2026-10-26 run also did zero new
   verification-log rows (same reasoning as every run since 2026-09-03; the
   window starts opening up late November 2026 for the oldest entries). This
   was also a zero-send day across both Bavaria and Wiesbaden (see the
   Bavaria section above for the full account), so there was no new-lead
   verification (check 1) to perform either.

   **Still true as of 2026-10-27:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are 60 days old, still nowhere
   near the ~90-day window, and the 17-business snapshot content is
   unchanged (still the same 17 entries; confirmed by reading the file) —
   every snapshot entry has already been checked within the last ~90 days,
   so there was nothing eligible to re-verify and the 2026-10-27 run also
   did zero new verification-log rows (same reasoning as every run since
   2026-09-03; the window starts opening up late November 2026 for the
   oldest entries). This was also a zero-send day across both Bavaria and
   Wiesbaden (see the Bavaria section above for the full 2026-10-27
   account), so there was no new-lead verification (check 1) to perform
   either.

   **Still true as of 2026-11-02:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are 66 days old, still nowhere
   near the ~90-day window, and the 16-business snapshot content is
   unchanged (confirmed via `git log -1 --format=%ad --
   outreach/businesses-snapshot.json`, last touched 2026-09-30) — every
   snapshot entry has already been checked within the last ~90 days, so
   there was nothing eligible to re-verify and the 2026-11-02 run also
   did zero new verification-log rows (same reasoning as every run since
   2026-09-03; the window starts opening up late November 2026 for the
   oldest entries). This was also a zero-send day across all three base
   areas worked (see the Bavaria section above for the full account), so
   there was no new-lead verification (check 1) to perform either.

   **Still true as of 2026-11-03:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are 67 days old, still nowhere
   near the ~90-day window, and the snapshot (17 entries per a direct
   read of `outreach/businesses-snapshot.json` this run) is unchanged
   since 2026-10-01 per `git log -1 --format=%ad --
   outreach/businesses-snapshot.json` — every snapshot entry has already
   been checked within the last ~90 days, so there was nothing eligible
   to re-verify and the 2026-11-03 run also did zero new
   verification-log rows (same reasoning as every run since 2026-09-03;
   the window starts opening up around 2026-11-26 for the oldest
   entries). This was also a zero-send day across all three base areas
   worked (see the Bavaria section above for the full 2026-11-03
   account), so there was no new-lead verification (check 1) to perform
   either.

   **Still true as of 2026-11-04:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are 68 days old, still nowhere
   near the ~90-day window, and the snapshot (17 entries per a direct
   read of `outreach/businesses-snapshot.json` this run) shows no new
   confirmed listings to add to the rotation — every snapshot entry has
   already been checked within the last ~90 days, so there was nothing
   eligible to re-verify and the 2026-11-04 run also did zero new
   verification-log rows (same reasoning as every run since 2026-09-03;
   the window starts opening up around 2026-11-26 for the oldest
   entries). This was also a zero-send day across all three base areas
   worked (see the Bavaria section above for the full 2026-11-04
   account), so there was no new-lead verification (check 1) to perform
   either.

   **Still true as of 2026-11-05:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are 69 days old, still nowhere
   near the ~90-day window, and the snapshot (17 entries per a direct
   read of `outreach/businesses-snapshot.json` this run) shows no new
   confirmed listings to add to the rotation — every snapshot entry has
   already been checked within the last ~90 days, so there was nothing
   eligible to re-verify and the 2026-11-05 run also did zero new
   verification-log rows (same reasoning as every run since 2026-09-03;
   the window starts opening up around 2026-11-26 for the oldest
   entries). This was also a zero-send day across all three base areas
   worked (see the Bavaria section above for the full 2026-11-05
   account), so there was no new-lead verification (check 1) to perform
   either.

   **Still true as of 2026-11-06:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are 70 days old, still short of
   the ~90-day window (opens up ~2026-11-26), and the snapshot (17
   entries, file dated 2026-10-07 per git log, no fresher copy available)
   shows no new confirmed listings to rotate in, so the 2026-11-06 run
   also did zero new verification-log rows. Zero-send day again (see the
   Bavaria section above for the full 2026-11-06 account), so there was
   no new-lead verification (check 1) to perform either.

   **Still true as of 2026-11-09:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are 73 days old, still short of
   the ~90-day window (opens up ~2026-11-26), and the snapshot (17
   entries, file dated 2026-10-07 per git log, no fresher copy available)
   shows no new confirmed listings to rotate in, so the 2026-11-09 run
   also did zero new verification-log rows. Zero-send day again (see the
   Bavaria section above for the full 2026-11-09 account), so there was
   no new-lead verification (check 1) to perform either.

   **Still true as of 2026-11-10:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are 74 days old, still short of
   the ~90-day window (opens up ~2026-11-26), and the snapshot (17
   entries, still dated 2026-10-07 per git log, no fresher copy available)
   shows no new confirmed listings to rotate in, so the 2026-11-10 run
   also did zero new verification-log rows. Zero-send day again (see the
   Bavaria section above for the full 2026-11-10 account), so there was
   no new-lead verification (check 1) to perform either.

   **Still true as of 2026-11-11:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are 75 days old, still short of
   the ~90-day window (opens up ~2026-11-26), and the snapshot (17
   entries, still dated 2026-10-07 per git log, no fresher copy available)
   shows no new confirmed listings to rotate in, so the 2026-11-11 run
   also did zero new verification-log rows. Zero-send day again (see the
   Bavaria section above for the full 2026-11-11 account), so there was
   no new-lead verification (check 1) to perform either.

   **Still true as of 2026-11-12:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are 76 days old, still short of
   the ~90-day window (opens up ~2026-11-26), and the snapshot (17
   entries, now dated 2026-10-15 per git log, no fresher copy available)
   shows no new confirmed listings to rotate in, so the 2026-11-12 run
   also did zero new verification-log rows. Zero-send day again (see the
   new Spangdahlem/Trier and Frankfurt corridor sections above for the
   full 2026-11-12 account), so there was no new-lead verification
   (check 1) to perform either.

   **Still true as of 2026-11-17:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are 81 days old, still short of
   the ~90-day window (opens up ~2026-11-26, now 9 days away), and the
   17-business snapshot shows no new confirmed listings to rotate in, so
   the 2026-11-17 run also did zero new verification-log rows (check 2).
   Today's 3 new Garmisch leads (Auren Steuerberater Garmisch-Partenkirchen,
   Skischule Zugspitze-Grainau, The Movement Community/Erin Wilson) were
   all confirmed still-operating via web search before sending (check 1) —
   see log.csv notes for evidence per lead, including current Feb-Apr 2026
   reviews for the ski school and a direct re-read of Auren's own office
   page resolving its 2026-11-16 no-email status.

   **Still true as of 2026-11-18:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are 82 days old, still short of
   the ~90-day window (opens up ~2026-11-26, now 8 days away), and the
   17-business snapshot shows no new confirmed listings to rotate in, so
   the 2026-11-18 run also did zero new verification-log rows (check 2).
   This was also a zero-send day (see the Garmisch section above for the
   full ~40-query account), so there was no new-lead verification
   (check 1) to perform either.

   **Resumed as of 2026-11-26:** the oldest 5 verification-log entries
   (dated 2026-08-28: The Used Car Guys - Kaiserslautern, The Used Car
   Guys - Grafenwöhr, Cookies with Dolly, Wine Kult, Kleintierpraxis
   Sindelfingen) hit exactly 90 days old today, so the rolling sweep
   resumed for the first time since the full initial pass completed
   2026-09-02. All 5 re-checked (check 2): the two Used Car Guys
   locations and Kleintierpraxis Sindelfingen remain `open` (current
   aggregator listings/job postings, no Maps "permanently closed" flag
   or closure news found for any); Cookies with Dolly and Wine Kult
   remain `unclear` exactly as before — still no website, Maps listing,
   or social-media presence found under either name via several
   query variants, but nothing suggesting closure either, just a
   persistently unfindable small/home-based operation. No new rows
   needed demotion to `likely_closed` or `moved`. This was also a
   zero-send day for new leads (see the Baumholder section above for
   the full account), so there was no new-lead verification (check 1)
   to perform. The next 5 oldest entries (dated 2026-08-31) become due
   around 2026-11-29.

   **2026-11-27:** re-checked before this run — the next 5 oldest entries
   (dated 2026-08-31: The Used Car Guys - Ramstein, American Business
   Center, Mobile Tierarztpraxis Mobipet, The Auld Rogue, Hair and There)
   are 88 days old today, still 2 days short of the ~90-day window (due
   around 2026-11-29/11-30). Per the don't-batch-early guardrail, the
   2026-11-27 run did zero new verification-log rows (check 2) — the next
   run (2026-11-30, the first weekday on/after the due date) should be
   able to resume the sweep with that batch. One new lead was sent today
   (check 1): Notar Dr. Christian Mickisch (Hohenfels/Neumarkt) — verified
   via the official Bundesnotarkammer registry's current (3 Nov 2026)
   snapshot showing him still actively practicing, no closure signal of
   any kind.

   **2026-11-30:** the 5 oldest-remaining entries (dated 2026-08-31) hit
   90+ days today and were re-checked (check 2) — The Used Car Guys -
   Ramstein and The Auld Rogue remain `open` (current aggregator presence,
   no closure signal); American Business Center and Mobile Tierarztpraxis
   Mobipet came back `unclear` (today's searches couldn't re-surface the
   direct-site/Facebook evidence the 2026-08-31 check relied on, but no
   closure signal either — not treated as a downgrade, worth a direct
   re-check next pass); Hair and There remains `unclear` (unchanged,
   persistently unfindable small/home-based operation). No closures.
   This was also a zero-send day for new leads (see the Hohenfels section
   above for the full account), so there was no new-lead verification
   (check 1) to perform. The next batch (5 entries dated 2026-09-01:
   City Drive Fahrschule, Coached With Flavor, Casa Doni Schönaich, MD
   Foiientechnik, Used Car Guys Spangdahlem) becomes due around
   2026-12-01/12-02.

   **Still true as of 2026-11-19:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are exactly 83 days old today,
   still short of the ~90-day window (opens up ~2026-11-26, now 7 days
   away), and the 17-business snapshot shows no new confirmed listings to
   rotate in, so the 2026-11-19 run also did zero new verification-log
   rows (check 2). Today's one new lead (Zum Stadtkrug, Baumholder) was
   checked for still-operating status before sending (check 1) — see its
   log.csv note for the evidence and caveats (current third-party listing
   hours and no closure flag found anywhere, but no recent dated review
   either way).

   **Still true as of 2026-11-20:** re-checked before this run — oldest
   verification-log entries (2026-08-28) are 84 days old today, still
   short of the ~90-day window (opens up ~2026-11-26, now 6 days away),
   and the 17-business snapshot (last touched 2026-10-20 per git history,
   still 17 entries) shows no new confirmed listings to rotate in, so the
   2026-11-20 run also did zero new verification-log rows (check 2).
   Today's one new lead (VON POLL IMMOBILIEN Idar-Oberstein, Baumholder
   real-estate) was checked for still-operating status before sending
   (check 1) — see its log.csv note for the evidence (large active
   national franchise, current office/listing pages, no closure signal).

   **2026-12-01: ran the 5 entries flagged above as coming due today,
   completing the snapshot's 2nd full 90-day rotation (17/17 businesses now
   re-checked at least twice).** City Drive Fahrschule (open, live golocal.de
   listing) and Casa Doni Schönaich (open, live swipein.restaurant listing
   with current service details) both re-confirmed open. Coached With Flavor
   and MD Foiientechnik both came back `unclear` — neither could be
   re-located under its name today (the organizer page and Facebook page
   that confirmed them in September didn't resurface), but no closure signal
   was found either, same small-operator search-indexing gap already seen
   with Cookies with Dolly/Hair and There. Used Car Guys Spangdahlem
   re-confirmed `open` via the same parent-company multi-location Bookoo
   evidence pattern already used for its Kaiserslautern/Grafenwöhr/Ramstein
   sister locations. Check 1 (new leads): all 3 of today's new sends (KERN AG
   Frankfurt, Notarin Schmied-Kovarik, Phorms Frankfurt Taunus) were
   confirmed still-operating before sending — see their log.csv notes.

   **2026-12-02: the 17th and last entry (The Used Car Guys - Stuttgart, first
   and only prior check 2026-09-02) hit 90+ days today, genuinely completing the
   snapshot's 2nd full 90-day rotation.** Direct name-exact search came back
   thinner than usual — no Facebook/Maps/named review resurfaced this round —
   but two active Bookoo.com classified postings describing a UsedCarGuys sales
   consultant/dealer in Schönaich/Stuttgart serving the US military community
   are consistent with the same parent-brand multi-location evidence pattern
   already used to confirm its Ramstein/Ktown/Spangdahlem/Grafenwöhr sister
   locations open; no closure signal of any kind found. Logged `open` per the
   weak-evidence guardrail, flagged for a future direct-site/Facebook follow-up
   given the thinner evidence. Check 1 (new leads): today's 3 Frankfurt sends
   (Fachübersetzungsdienst Frankfurt, Trusted Translations Frankfurt, Fidelio
   Relocation) were all confirmed still-operating before sending — see their
   log.csv notes.

   **2026-12-03: zero new verification-log rows (check 2) — the snapshot's 2nd
   full 90-day rotation finished just yesterday (12-02), so every one of the 17
   entries is freshly re-checked (7-77 days old) and nowhere near due again
   (next entries open up ~2027-02-24).** Check 1 (new leads): today's one new
   send (tes rechtsanwälte steuerberater / "tes legal", Frankfurt legal-business)
   was confirmed still-operating before sending — active current articles,
   named practicing lawyers, no closure signal — see its log.csv note.

   **2026-12-04: zero new verification-log rows (check 2), same reasoning as
   2026-12-03** — all 17 snapshot entries are 8-80 days old, still well inside
   the 90-day window. Check 1 (new leads): today's 3 Wiesbaden legal-business
   sends (Notar Dr. Ioannis Lymperidis, Sascha Mertes/Mertes & Lauff, Alphatrad
   Wiesbaden) were all confirmed still-operating before sending — the two
   notaries via a current (Nov 2026-dated) official Bundesnotarkammer registry
   snapshot with no closure signal, Alphatrad via its own live Wiesbaden page
   and a current company-wide Trustpilot score — see their log.csv notes.

**Recording results** — append every existing-listing check to
`outreach/verification-log.csv` (columns:
`date,business_name,category,base_area,result,evidence`), where `result`
is one of:

- `open` — website live and/or recent reviews, no closure flag
- `likely_closed` — Maps says permanently closed, or website dead **and**
  no activity found anywhere
- `unclear` — couldn't confirm either way (no website, no Maps listing,
  no recent reviews); note what was checked
- `moved` — still operating but no longer serves the base area / no
  longer offers English service

**On a `likely_closed` or `moved` result:** flag it to the user in the
run's summary (business name, base, category, and the evidence). Do
**not** attempt to edit the live site or Supabase — site egress is
blocked from the sandbox (see Known Issues #1), and removing a listing
is the owner's call anyway. The user decides what to remove.

## Daily run procedure (Mon-Fri only — the routine's cron does not fire on weekends)

1. Read `outreach/log.csv` — never re-contact a business already listed there.
2. Read `outreach/businesses-snapshot.json` (committed snapshot of the
   live `businesses` table — see Known Issues #1 for why this is used
   instead of a live Supabase call) for the current base area to see
   what's already listed on-site — don't duplicate an existing
   confirmed listing either. Note the snapshot's age isn't stamped in
   the file itself; check `git log -1 --format=%ad -- outreach/businesses-snapshot.json`
   if you want to know how stale it is, but proceed either way — it's
   the best available data, not optional to skip.
3. The goal is full coverage, not one token lead per category: for the
   current base area, research and build out a real list of every
   findable English-speaking / American-military-friendly business in
   each of the 9 categories, not just enough to check a box. Each run
   only sends a slice of that list (see pacing below) — log candidates
   you find but don't yet have time to email today as `researched` in
   `log.csv` (status column) so tomorrow's run can pick them up without
   re-researching from scratch, rather than re-discovering the same
   ground every day.
4. Pick 3-5 leads for today: prioritize whichever category in the
   current base area has the fewest listings (on-site + already-
   contacted combined), pulling from yesterday's `researched` rows
   first before finding new ones.
5. Research via web search — real business, real public contact email only.
   Never fabricate or guess an email address; if none is publicly listed,
   log it as `skipped_no_email` with a note on the alternative contact
   method (contact form, phone) and move to the next lead instead.
5a. **Verify each lead is still open** before emailing (see
   "Still-in-business verification" → check 1). If it looks permanently
   or long-term closed, log `skipped_closed` and move on — don't email it.
5b. **Verify 3-5 existing listings** (see "Still-in-business verification"
   → check 2). Append each to `outreach/verification-log.csv`. If any
   come back `likely_closed` or `moved`, note them for the step 10
   summary.
6. Send one personalized email per lead from european.living.live@gmail.com
   using the template in `outreach/email-template.md` — swap in the
   business name, category, and a one-line personalization specific to
   that business (never send the raw template unchanged).
7. Append each attempt to `outreach/log.csv` (sent, researched,
   skipped_no_email, skipped_duplicate, or skipped_closed) and update
   the Status by base table above.
8. Commit and push the log/roadmap/verification-log changes (small,
   routine commit — e.g. "Outreach: contact myLodge + 2 more, Stuttgart
   home-services; verify 4 listings").
9. When every category in the current base area has full, real
   coverage (not just 2 token contacts), mark that base done and move
   to the next one in priority order.
10. Send one short summary back to the user (who was contacted today,
    running total, current base/category, plus which existing listings
    were verified and **any `likely_closed` / `moved` results with their
    evidence** so the user can decide whether to remove them) — don't
    wait for a reply before continuing on the next weekday, this runs
    autonomously per prior agreement with the user.

## Guardrails

- **3-5 sends per run, no more** — this is the deliberate anti-spam
  pacing the user asked for. Do not batch multiple days together to
  "catch up," even after a gap caused by an infrastructure blocker.
- **Weekdays only** — enforced by the routine's cron schedule
  (`0 7 * * 1-5`), not by this file; nothing to do here except not
  fight it if a run somehow fires on a weekend.
- Always personalize — never send an identical template twice in a row.
- Never invent a contact email. Skip and log instead.
- Never re-contact a business already in the log or already listed on-site.
- **Verification is read-only** — web search only. Never email a business
  just to ask if it's still open, and never try to edit the live site or
  Supabase to remove a listing. Flag closures to the user; they decide.
- Don't mark a listing `likely_closed` on weak evidence. A missing
  website alone is `unclear`, not closed — you need a Maps "permanently
  closed" flag, or a dead site plus no trace of recent activity anywhere.
- Verification is capped at ~5 existing listings per run — it's a slow
  rolling sweep, not a bulk audit. Don't batch to "catch up."
- If Gmail send starts failing / bouncing repeatedly, stop and flag it to
  the user rather than continuing to send into a broken pipe.
- Do not attempt to curl or WebFetch Supabase or european-living.live
  directly — it's blocked (see Known Issues #1), don't burn turns
  rediscovering that. Use `outreach/businesses-snapshot.json` instead.
- If GitHub push fails with the same 403 as before, stop and report it
  plainly rather than assuming you did something wrong (see Known
  Issues #2) — don't keep retrying a policy/auth denial.
