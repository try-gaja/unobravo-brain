---
status: emergent
scope: company
description: "Unobravo voice evidence from 19 public sources"
last-reviewed: 2026-11-30
tags: [research, onboarding]
related: []
---

# Unobravo, voice from public sources

Fetched 2026-11-30, 19 sources. The ad copy comes from the narrative evidence file [[05-projects/complete-your-brain/01-research/2026-11-30-unobravo-narrative.md]], which landed while this run was finishing. Counts of posts below are counts of the 26 Unobravo-side items this run read, not of everything published.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

Sections asked: Logo, Colours, Typefaces, Do and do not, Voice principles.

### Logo
- Header and footer wordmark file: https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/6340630bc206e31f7b7701dc_logo.svg · observed · https://www.unobravo.com/business (alt text "unobravo logo" per the scraper)
- Wordmark fills read inside that SVG: "#FF5032" (2 uses), "#FF7850" (1), "#FFB380" (2), "black" (8) · observed · https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/6340630bc206e31f7b7701dc_logo.svg
- Favicon and apple-touch icon, a file named "Mark": https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/6340630bc206e34501770367_Mark.png and https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/6340630bc206e350fb7701d8_Mark.png · observed · https://www.unobravo.com/business
- Social share image: https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/683063c7194e9b23af00a696_unobravo.png · observed · https://www.unobravo.com/business
- Press kit logo folder "Unobravo_Logo": "01_LOGO_POSITIVE.svg", "Logo-unobravo.png" (1138 x 234, RGBA), "UNOBRAVO_LOGO_ALL VERSION.ai" · said · press kit zip from https://www.unobravo.com/rassegna-stampa (Drive id 1PELNbDz3GZVmm2AeoYe_KcFa9TaMopSz, file "PRESS KIT-20250704T080306Z-1-001.zip")
- Fills read inside the press kit "01_LOGO_POSITIVE.svg": "#ff5032", "#ff7850", "#ffb380" (one each) · said · same zip
- The press kit holds no palette page, no typeface file and no Pantone reference: its 7 files are the logo folder, two bios (Danila De Stefano, Valeria Fiorenza Perris) and two headshots · observed · same zip

### Colours
Read from the compiled stylesheets of https://www.unobravo.com/business (shared + business sheet) and https://www.unobravo.com (shared + home sheet), fetched 2026-11-30 with curl. The site is served from the Webflow CDN. The brand colours are declared once each as custom properties in `:root`, so the hex literal count is low by construction; the second column counts the uses of each property as `var(--name)`, which is the real frequency.

| Hex | Token | Hex literal count (shared+business / shared+home) | `var()` uses (shared+business / shared+home) | Where seen |
|---|---|---|---|---|
| #fff | --white | 20 / 20 | 33 / 38 | backgrounds, white text on buttons |
| #000 | --black (also --text--primary) | 5 / 5 | 26 / 43 | text, borders |
| #d34600 | --button--primary (also --primary) | 2 / 2 | 7 / 3 | primary call-to-action button |
| #c94301 | --button--primary-hover | 2 / 2 | in the token only | button hover state |
| #ab3a02 | --button--primary-active | 2 / 2 | in the token only | button pressed state |
| #fcf7e8 | --cream-white | 3 / 2 | 9 / 11 | page and section background |
| #f7f1de | --cream-white-dark | 1 / 1 | 2 / 1 | darker cream sections |
| #671212 | --deep-maroon | 1 / 1 | 7 / 9 | dark sections |
| #27110a | --deep-maroon-dark | 1 / 1 | 3 / 6 | darkest sections |
| #2f4015 | --forest-green | 0 in business sheet / 4 | 3 / 6 | green sections (more on the consumer home) |
| #c8f386 | --earthy-lime-green | 1 / 1 | 2 / 7 | accent |
| #ff5722 | --vibrant-orange | 1 / 0 declared in the home sheet | 3 / 4 | orange text accent (--text--orange) |
| #ffc6b9 | --soft-blush-pink | 1 / 1 | 2 / 4 | accent |
| #ffd152 | --sunshine-yellow | 1 / 1 | 1 / 1 | accent |
| #f3f3f3 | --button--secondary | 4 / 4 | 4 / 4 | secondary button |
| #e7e7e7 | --button--secondary-hover | 1 / 1 | 8 / 2 | secondary button hover |
| #6c6c6c | --grey-dark (also --text--secondary) | 2 / 2 | 1 / 1 | secondary text |
| #cecece | --grey-light (also --border--grey) | 1 / 1 | 1 / 1 | borders |
| #32343a | none | 4 / 6 | not a token | plain hex in rules |

- Counts above taken from the hex tally of `shared.css` + `biz.css` and `shared.css` + `home.css` and from `var(--name)` counts over the same pairs · observed · https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/css/unobravo-staging.shared.3f4ae696c.min.css , https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/css/unobravo-staging.6a2ff213927a63cfa1c1ce69.5bd3751c0.opt.min.css , https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/css/unobravo-staging.68c7b3fac54c25575373694f.bd832a71d.opt.min.css
- Hex values in the sheets that belong to the platform or to embeds, not to the brand: "#3898ec" (5), "#0082f3" (2), "#ddd" (6), "#222" (6), "#ccc" (5), "#333" (4), "#fafafa" (3), "#c8c8c8" (3), "#5d6c7b" (2) and "#0a66c2" (2, the LinkedIn blue, used for links) · observed · same sheets
- Stylesheet file names carry the word "staging" on the production CDN · observed · https://www.unobravo.com/business
- The brand tokens are named custom properties (cream-white, deep-maroon, forest-green, earthy-lime-green, vibrant-orange, soft-blush-pink, sunshine-yellow) and are not the defaults of a public UI kit; the string "bootstrap" occurs 0 times in the shared and business stylesheets · observed · same sheets
- Radius tokens run from 0 to 3rem plus "--_radius---50:40rem" (pill shape), used on the buttons · observed · same sheets

### Typefaces
- "--_font-styles---heading:\"ES Rebond Grotesque\",Arial,sans-serif" and "--_font-styles---body:Inter,Arial,sans-serif" and "--_font-styles---heading-small:Inter,Arial,sans-serif" · observed · https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/css/unobravo-staging.6a2ff213927a63cfa1c1ce69.5bd3751c0.opt.min.css
- Font loading, three `@font-face` families in the shared sheet, all self-hosted woff2 on the Webflow CDN with `font-display:swap`: "ES Rebond Grotesque" weight 700 (ESRebondGrotesque-Bold.woff2) and weight 500 (ESRebondGrotesque-Medium.woff2); "Inter" weight 400 (inter-v19-latin-regular.woff2) and weight 700 (the file is named inter-v19-latin-600.woff2 but is declared as 700); "Vollkorn Variable" weight 400 to 900 (VollkornVariable.woff2), named once in each page sheet with a Georgia fallback · observed · https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/css/unobravo-staging.shared.3f4ae696c.min.css
- Weights used in rules of the shared and business sheets: 700 (34), 400 (13), 600 (9), 500 (3), 300 (1) · observed · same sheets
- Sizes as the scraper reads them: h1 52px, h2 44px, body 16px · observed · https://www.unobravo.com/business (scraper)

### Scraper cross-check, kept as returned
- Business home: colours primary "#D34600", secondary "#FCF7E8", accent "#D34600", background "#FCF7E8", textPrimary "#1A1B1F", link "#0A66C2"; fonts Inter (body) and ES Rebond Grotesque (heading); buttons pill-shaped (640px) with a 1px black bottom shadow; personality "professional", energy "high"; designSystem framework "bootstrap"; confidence overall 0.86 · observed · https://www.unobravo.com/business (Firecrawl branding)
- Inner page business/soluzioni/pmi: primary "#D34600", accent "#D34600", background "#FCF7E8", textPrimary "#1A1B1F", link "#D34600" (the home page returned "#0A66C2"); same two fonts; confidence overall 0.93 · observed · https://www.unobravo.com/business/soluzioni/pmi (Firecrawl branding)

### Do and do not
Not found on a company surface. The press kit holds no usage rules.

### Voice principles
See the section on taglines and the surface copy below; the company states no voice rules on any surface read.

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

Sections asked: main tagline, public phrase, website headlines with the line under each.

- "Benessere mentale al lavoro, fatto bene" (h1) with "Sedute individuali, incontri formativi e progetti su misura. Per 7 dipendenti su 10, questo è il primo percorso psicologico." beneath · said · https://www.unobravo.com/business
- "Nell’azienda del futuro, il benessere mentale ha un posto fisso. Prenditi cura dei tuoi collaboratori con il nostro servizio di consulenza psicologica aziendale." (meta and share description of the business page) · said · https://www.unobravo.com/business
- "Servizio di Consulenza Psicologica Aziendale - Unobravo" (page title) · said · https://www.unobravo.com/business
- "Le aziende sono fatte di persone. Quelle che funzionano sono fatte di persone felici." with "Il primo passo è una conversazione" above it and "Trenta minuti per analizzare il tuo contesto aziendale e definire da dove partire. Esci dalla call con priorità chiare e una proposta di programma concreta per i tuoi dipendenti." beneath · said · https://www.unobravo.com/business
- "Un investimento che si vede anche fuori" (h2 over the customers' LinkedIn announcements) · said · https://www.unobravo.com/business
- "Perché Unobravo è la scelta giusta per aziende di ogni dimensione" · "Da quale dimensione aziendale parti?" · "Aziende che hanno costruito benessere reale con Unobravo" · "Quattro elementi che fanno la differenza" · "Quello che gli HR ci chiedono prima di una conversazione" · "Approfondimenti sul benessere mentale che accendono nuove conversazioni" (the h2 sequence of the page) · said · https://www.unobravo.com/business
- "Trova il tuo psicologo online" (consumer home h1) with "Unobravo è il servizio di psicologia online più grande d'Europa. Uno spazio per lavorare su quello che stai vivendo, con psicologi e psicoterapeuti scelti uno a uno da altri psicologi." · said · https://www.unobravo.com
- "Sceglierli è complicato. Per questo ci pensiamo noi." · "Ogni persona è unica. Il suo psicologo, pure." · "Non esistono percorsi standard, per questo partiamo da te." · "Qualunque sia la tua storia, ti sosteniamo" · "Il servizio di salute mentale più grande d'Europa" · "Se Unobravo funziona, lo lasciamo dire a loro" · said · https://www.unobravo.com
- "Quello Bravo sei tu" (manifesto h1) closing with "Quando compi il primo passo, quello Bravo sei tu." · said · https://www.unobravo.com/manifesto
- "Dentro le menti, fuori dai tabù" with "A volte, i pregiudizi sulla salute mentale ci impediscono di prenderci cura del nostro benessere psicologico. E se li abbattessimo insieme?" · said · https://www.unobravo.com/dentro-menti-fuori-tabu
- Company vision, quoted in English in the founder's year letter: "We will create a world where taking care of our mental health is considered normal" ("E’ la nostra vision aziendale, since 2019") · said · https://it.linkedin.com/pulse/unobravo-2025-responsibility-action-danila-de-stefano-rxotf
- LinkedIn company description: "Unobravo is Europe's leading mental health platform, founded by psychologists to make real therapeutic support genuinely accessible and break stigma at scale." · said · https://it.linkedin.com/company/unobravo
- Hashtag used for the B2B campaign: "#unobravoallavoro", and the pun "avere un budget in rosso quando puoi averne uno in arancione portando #Unobravoallavoro" · said · https://it.linkedin.com/posts/pierquinto_unobravoallavoro-activity-7386712477389996033-_RzJ

Not found: a separate main tagline set apart on any surface (the site carries several headlines and none is labelled as the tagline).

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md and subtopics.md

Sections asked: one section per pillar (three), Founder viewpoints, three subtopics per pillar. Method: the 26 Unobravo-side LinkedIn items read (9 from the company page, 8 from Danila De Stefano, 9 from B2B leaders), each assigned to one pillar and one subtopic, in the pillar order problem, offer, people. The company page's one reshare (2026-06-23) and one third-party post (Comunicazione Italiana, 2026-11-12) are not counted.

### Pillar 1, the problem: 9 of 26
- Subtopic 1a, stress and saying "tutto ok" at work: 4 items. "Sul lavoro capita che molti imparino a dire “tutto ok” anche quando non lo è" (2026-11-17); "“Lo stress fa parte del lavoro.” Lo sentiamo dire spesso, quasi fosse una regola." (2026-10-19); "“È una settimana di fuoco.”" (2026-10-23); "Se sei tra quel 32% che al lavoro si trattiene per paura di sembrare debole o poco professionale" (2025-10-31) · said · company page, https://it.linkedin.com/company/unobravo and the post URLs on it
- Subtopic 1b, burnout, turnover and psychosocial risk as a cost: 4 items. "Il fenomeno delle #GrandiDimissioni è stato tra i topic più discussi del 2022" (company, 2023-01-13); "quando si legge la parola #burnout, chi non l’ha mai vissuto o studiato tende a confonderlo con lo #stress" (Danila De Stefano, 2025-10-20); "Fino a ieri, parlare di "Health & Safety" significava parlare di dispositivi di protezione individuale [...] stiamo passando dalla prevenzione degli infortuni fisici alla gestione dei rischi psicosociali come burnout, iperconnessione e carico cognitivo" (Roberto Spina, 2026-04-24); "Turnover o Game over?!?" (Francesco Foffa, shared 2024-05-24) · said · URLs in Sources
- Subtopic 1c, the Unobravo survey and barometer as the source of the numbers: 1 item. "Nasce così l’#UnobravoMINDex, il nostro primo barometro sullo stato del benessere mentale in Italia" with "2,250 persone e oltre 1,600 professionisti clinici" (company, 2025-05-15) · said · https://it.linkedin.com/posts/unobravo_mind-ex-event-activity-7328713653145223168-S8My
- Also quoted inside problem posts as the source: "Fonte: Survey Unobravo sulla performatività (ottobre 2025, 1.718 rispondenti)", "Fonte: Gallup, State of the Global Workplace 2026", "Fonte dei dati: Unobravo MINDex 2025" · said · same posts

### Pillar 2, the offer: 7 of 26
- Subtopic 2a, a named company that bought, and the scale: 3 items. "Avolta estende la collaborazione con Unobravo per il benessere psicologico dei propri dipendenti" with "oltre 450 aziende partner" (company, 2026-10-23); "Quando un’azienda come Poste Italiane [...] attiva una partnership con Unobravo" (Danila De Stefano, 2026-02-03); "Oltre 300 aziende hanno scelto Unobravo come partner per la salute mentale delle proprie persone" (year letter, 2025-12-30) · said · URLs in Sources
- Subtopic 2b, the budget and the return: 3 items. "Hai già messo a budget il benessere mentale?" with "Ogni euro investito in salute mentale può generare un ROI di 4:1" (Pierquinto Manco, 2025-10-22, role not stated in the snippet); the same copy under "Costa costa..." (Fulvio Gaudioso, 2025-10-23); "“Il benessere mentale non è un benefit. È il tuo vantaggio competitivo”" (Fulvio Gaudioso, 2025-10-04) · said · URLs in Sources
- Subtopic 2c, the B2B team growing and going international: 1 item. "🚀 Unobravo B2B is growing… and going international 🌍" (Francesco Foffa, shared 2025-02-27) · said · https://www.linkedin.com/in/francescofoffa (activity list)
- Offer wording on the site, kept apart as not LinkedIn: "Quattro elementi che fanno la differenza": "La più grande rete di professionisti in Europa", "Incontri formativi sui temi che contano", "Comunicazione interna che genera partecipazione", "Dati aggregati per il monitoraggio" · said · https://www.unobravo.com/business

### Pillar 3, the people: 10 of 26
- Subtopic 3a, the team on a stage with a customer's HR leader: 3 items. "Davide Uberti [...] è salito sul palco di Rock Your Mind 2026" (company, 2026-11-18); the Wellbeing Happiness Forum announcement with two named panels (company, 2026-10-19); the same forum announced in the first person (Fulvio Gaudioso, shared 2026-09-24) · said · URLs in Sources
- Subtopic 3b, the founder's story and normalising therapy: 5 items. "Molti pensano che il successo di un’azienda si misuri dai numeri [...] si misura, soprattutto, da ciò che riesce a rendere “normale”" (2026-08-07); "Sei anni fa, l’8 agosto, nasceva Unobravo. Non avevo un piano chiaro, né soldi, né investitori." (2025-08-08); "Spesso mi chiedono qual è il segreto di Unobravo" (2024-08-02); "Solitamente al New York Stock Exchange si parla di crescita, risultati, performance." (2026-02-10); the "Don't Escape Room" post (2022-10-06) · said · Danila De Stefano, URLs in Sources
- Subtopic 3c, who works here and how we hire: 2 items. "📣 Candidature aperte! Cerchiamo un B2B Sales manager" (Fulvio Gaudioso, shared 2025-12-17); "A fine luglio ho partecipato alla trasmissione TV Reazione a catena [...] Il team di Business Development di Unobravo quasi al completo." (Roberto Spina, 2026-09-25) · said · URLs in Sources

### Founder viewpoints, what is observable
- Danila De Stefano, "CEO and Founder at Unobravo": speaks as herself and for the company at once ("Con Poste, Unobravo non offrirà solo accesso alle sedute"); her own subjects are the founding story, anniversaries, the cultural change ("la salute mentale non è più un tema da pionieri"), health washing ("siamo esplicitamente contrari a logiche di health washing") and the yearly letter · said · https://it.linkedin.com/posts/danila-de-stefano-844533126_salutementale-prevenzione-activity-7424357012655968257-NcdW , https://it.linkedin.com/pulse/unobravo-2025-responsibility-action-danila-de-stefano-rxotf
- Roberto Spina, "Head of Business Development @Unobravo | Ex Gympass/Wellhub | SaaS & Corporate Wellbeing" (LinkedIn headline; the Global Summit page and Comunicazione Italiana call him "Head of Business Development" and "Business Development Senior Manager"): his subject is health and safety, the DVR and psychosocial risk ("trasforma i dati (anonimi e aggregati) in strumenti concreti anche per il DVR"), plus team life · said · https://it.linkedin.com/posts/spinaroberto_unobravo-humanresources-mentalhealth-activity-7453369089667948544-_ZZF
- Fulvio Gaudioso, "Sales Lead B2B @Unobravo" (LinkedIn headline; "Responsabile Team Sales B2B Italia" in the experience list): reshares and rewrites the company's ROI and budget copy, announces forums, posts hiring · said · https://linkedin.com/in/fulvio-gaudioso
- Francesco Foffa, "VP @Unobravo" (LinkedIn headline, since 2026-02; "Head of B2B" 2023-04 to 2026-02; "Head of Sales, Welfare & Strategic Partnerships" on the Comunicazione Italiana and GoodJob pages): shares the B2B campaign and hiring · said · https://linkedin.com/in/francescofoffa
- Davide Uberti, "Clients & Partnerships Senior Lead di Unobravo" (company post wording; "Clients and Partnerships Lead" on Comunicazione Italiana): appears on stage and moderates the interviews of the forums · said · https://www.linkedin.com/posts/unobravo_rock-it-activity-7528749343776903168-qY2M
- Lucia Pecoraro, "B2B Clinical Manager": co-hosts an Executive Circle at Forum HR 2026 · reported · https://it.linkedin.com/posts/comunicazione-italiana_forumhr2026-peoplevoice-unobravo-activity-7526609617221648384-puXi
- Whether each person's posts are speaking for the company: Spina's and Gaudioso's posts name Unobravo in the first person plural ("noi come Unobravo", "Con Unobravo B2B siamo a Capalbio") · said · URLs above

Not found: Founder viewpoints as a stated page on any company surface; a post by an engineer, a clinician from the clinical team, or a customer success manager in the sample read (searched for B2B leaders, so absence here is of this sample only).

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

Sections asked: funnel stages, weekly schedule, giveaways.

### What each surface asks the reader to do
- Business site, calls to action in order of appearance: "Parla con noi" (header and end of page), "Esplora le soluzioni", "Scarica l'ebook", "Download PDF" (under "ROI del benessere mentale in azienda"), "Vedi il percorso PMI", "Vedi il percorso Enterprise", "Leggi il case" (3 times), "leggi l'articolo" · said · https://www.unobravo.com/business
- "Parla con noi" and the end-of-page "Trenta minuti per analizzare il tuo contesto aziendale" name the same action twice: a 30 minute call · said · https://www.unobravo.com/business
- Business site entry for the under-30 size band: "Meno di 30 dipendenti Acquista online subito" · said · https://www.unobravo.com/business
- Consumer home: "Inizia il questionario", "Trova il tuo Unobravo", "Primo incontro gratuito", "Il primo incontro conoscitivo è sempre gratuito", "Verifica subito!" (employer-paid sessions) · said · https://www.unobravo.com
- Manifesto: "Iscriviti alla newsletter" ("Con Aurora ricevi nella tua email tanti spunti per coltivare il tuo benessere psicologico") · said · https://www.unobravo.com/manifesto
- Campaign page: share your story ("Condividi la tua storia, unisciti al movimento"), "Scopri il libro di Unobravo" · said · https://www.unobravo.com/dentro-menti-fuori-tabu
- Press page: "Scarica Media Kit" and a media relations contact · said · https://www.unobravo.com/rassegna-stampa
- LinkedIn company page, the end of the company's own B2B posts: "ti lasciamo il link nel primo commento", "trovi il link nel primo commento 🧡", "Se ti mostri, noi siamo qui", "Se vuoi capire come portare un supporto psicologico continuativo nella tua azienda" · said · company page posts of 2026-10-23 and 2025-10-31
- LinkedIn, the founder: "Trovate l'intervista in un link nei commenti", "Il link ad un articolo nel primo commento", and no call to action on the anniversary posts ("Buon compleanno Unobravo 🧡") · said · Danila De Stefano's posts
- Company posts that carry no ask at all: the Movember post (2026-11-17) ends on a question, "Nel tuo team si può dire “non sto bene” senza sentirsi meno capaci?" · said · https://www.linkedin.com/posts/unobravo_movember-lavoro-salutementale-activity-7528389062647472128-K6HB

### What the company gives away
- Ebook and "Guide ed ebook" ("Scarica l'ebook") and a PDF on the return on investment of mental wellbeing ("Download PDF") · said · https://www.unobravo.com/business
- Talks and training: "Il 94% dei partecipanti ai nostri talk si dichiara soddisfatto" · said · https://www.unobravo.com/business
- Launch material: "Email di lancio, locandine, materiali per i manager, webinar di apertura. Tutto incluso, personalizzato con il tuo brand aziendale." · said · https://www.unobravo.com/business
- Research: the MINDex barometer (Unobravo-run survey, 2,250 people and over 1,600 clinicians) published with a "pagina dedicata", and infographics plus a PDF in a press zip "MINDex infographics + PDF.zip" (5 PNG infographics and 1 PDF) · said · https://it.linkedin.com/posts/unobravo_mind-ex-event-activity-7328713653145223168-S8My , https://www.unobravo.com/rassegna-stampa
- Press releases, 33 listed 2022 to 2026, each a PDF · observed · https://www.unobravo.com/rassegna-stampa
- Consumer side: first meeting free; session price "49 €" individual and "59 €" couple · said · https://www.unobravo.com
- Not given away: price of the company programme, "Non pubblichiamo prezzi standard" · said · https://www.unobravo.com/business

### Ad copy taken from the narrative evidence file (no extra call)
- Meta, "Unobravo per le aziende" page, 3 ads from 2025-04-28 to 2026-02-02: "Scarica ora l'ebook gratuito 'Felicità al lavoro'"; Miroglio Group results "oltre i numeri ci sono le persone ... rendere così contento anche il restante 4%"; BIP "Scarica il case study" with #Unobravoallavoro · said · 05-projects/complete-your-brain/01-research/2026-11-30-unobravo-narrative.md (Meta Ad Library)
- LinkedIn Ad Library, 4 Unobravo ads: "Pensiamo che la carriera non sia un obbligo ..." (call to action "Unobravo per le aziende"), "Crediamo nelle aziende ... Porta #Unobravoallavoro", "Come stanno i tuoi dipendenti?" (call to action "Parla con un esperto"), "Cosa può fare l'azienda per i dipendenti?" (call to action "Porta Unobravo nella tua azienda") · said · same file (LinkedIn Ad Library)
- Consumer Meta ads: "Inizia il Questionario", "Trova il tuo Unobravo", "Fai un primo passo con noi" · said · same file
- The same action is asked under several verbs across surfaces: "Parla con noi" (site), "Parla con un esperto" (ad), "Porta Unobravo nella tua azienda" (ad), "Scarica ora l'ebook" and "Scarica il case study" (ads) against "Scarica l'ebook" (site)

### Rhythm
- Company page, 6 own posts between 2026-10-19 and 2026-11-18 in the activity list returned (2 on 2026-10-19, 2 on 2026-10-23, 1 on 2026-11-17, 1 on 2026-11-18); the stress posts follow the European Agency for Safety and Health at Work campaign of the same week, the November ones a #Movember hook and an event recap · observed · https://it.linkedin.com/company/unobravo
- Older company posts read: 2023-01-13, 2025-05-15, 2025-10-31; one reshare of an employee post, 2026-06-23 · observed · URLs in Sources
- Danila De Stefano, 8 items from 2022-10-06 to 2026-08-07: anniversary posts fall in August each year (2024-08-02, 2025-08-08, 2026-08-07), and two B2B-adjacent posts a week apart in February 2026 (02-03 Poste, 02-10 NYSE) · observed · URLs in Sources
- A year letter on 2025-12-30, "Unobravo in 2025: Responsibility in Action", bilingual Italian and English · observed · https://it.linkedin.com/pulse/unobravo-2025-responsibility-action-danila-de-stefano-rxotf
- Series: the hashtag "#unobravoallavoro" (2024-05 to 2025-10, three authors), "#UnobravoMINDex" (2025-05, 2025-10) · observed · URLs in Sources
- Press page: releases per year 2022: 5, 2023: 7, 2024: 7, 2025: 9, 2026: 3 (to 2026-11-30) · observed · https://www.unobravo.com/rassegna-stampa
- Weekly schedule by day of week: not found, the dates read do not show a fixed day.

Not found: funnel stages stated by the company on any surface.

## Outside the checklist
- "450+ Aziende partner", "9.500+ Psicoterapeuti e piscologi iscritti all'Ordine nella nostra rete", "7 su 10 Dipendenti che iniziano per la prima volta nella vita un percorso" as the three headline numbers, plus a fourth figure for the talks · said · https://www.unobravo.com/business · audience or narrative
- The business FAQ answers, six of them, with the burnout cost "circa 88,5 miliardi di euro l'anno" (Unobravo Burnout Report), adoption "tra il 15% e il 30% dei dipendenti eleggibili" in the first three months, and "report aggregati: quanti dipendenti hanno utilizzato il programma e su quali aree tematiche" · said · https://www.unobravo.com/business · narrative, audience
- Customer posts embedded on the business page repeat one block of copy almost word for word: "il centro medico e servizio di psicologia online che, con oltre 7.000 professionisti, offre supporto in modo affidabile, competente ed empatico" appears in at least 5 customer announcements (the figure is 7.000 in four of them, 9.000 in one, 7000 without the stop in one) · reported · https://www.unobravo.com/business · narrative, a wording the company supplies to partners
- Customer wording of the offer: "quattro sedute gratuite" (Avolta), "5 sedute di supporto psicologico annuali gratuite" (Mediaset), "Sportello di Ascolto Emotivo insieme a Unobravo" (DHL Express Italy), "Connessi con Acea" (talk cycle) · reported · https://www.unobravo.com/business · narrative, audience
- Employee nickname: "Bravers" (founder, 2025-12-30 and 2026-08-07), "Unobraver" (manifesto) · said · https://www.unobravo.com/manifesto · brand voice
- Manifesto structure: five addressee blocks each opening "A te che", for patients, HR and employees, professionals, "Unobraver", and "A chi non si riconosce in nessuna di queste storie"; line "Storie di chi crede che in ogni azienda il benessere psicologico dovrebbe avere un posto fisso" · said · https://www.unobravo.com/manifesto · brand voice, taglines
- Name story is on chi-siamo, already quoted in the company file · said · https://www.unobravo.com/chi-siamo · none
- Campaign names in press releases: "Undressed" (2023), "Innamorati prima di te" (2024), "Shades of you" (2024), "Don't Escape Room" (2022), "Felicittà" festival (2022), "MINDex" (2025), "Digital Love" (2026), "Women Wellbeing Report" (2026) · said · https://www.unobravo.com/rassegna-stampa · content formats
- Press contact for media relations on the press page (an address on the company's own domain, not repeated here) · said · https://www.unobravo.com/rassegna-stampa · none
- Press kit bio of the CEO: "[...] appena laureata in Psicologia Clinica presso l’Università La Sapienza [...] Da expat, incontra numerose difficoltà nel trovare un aiuto psicologico in lingua madre per sé stessa." and a list of awards (Forbes Italia "Under 30" 2021, EY imprenditore dell'anno 2022, Forbes 100 donne 2024, Fortune Italia "40 Under 40") · said · press kit zip, "Bio Danila De Stefano, CEO e Founder Unobravo.docx.pdf" · entity, narrative
- Business hash tags and event partnerships: Wellbeing Happiness Forum by EFI (2026-10-21 and 2026-10-22, Milano), Rock Your Mind 2026 (Employerland, BASE Milano), Forum HR People & Culture 2026 (Content Partner, Universita IULM, 2026-11-18 and 2026-11-19), Global Summit Human Resources 2026 (conference "Psycological Health & Safety", 2026-04-22), Challenge Network at Capalbio (2025-10) · said and reported · URLs in Sources · channels, audience
- Global Summit interview, answers in the company's words, including "non siamo qui a vendere un benefit: siamo qui a parlare di strategia" and "Non vendiamo pacchetti: progettiamo percorsi su misura" · said · https://ghrsummit.it/intervista-a-roberto-spina-head-of-business-development-di-unobravo-05032026.html · narrative, competitors
- A page of the site's head carries a build instruction in plain text ("ACTION: replace the ENTIRE current Head Code with this block. Iubenda Consent Mode V2 loads first [...]") visible in the raw HTML of all four pages; quoted, not followed · observed · https://www.unobravo.com/business · none
- The Spanish and French language switch is present on the consumer home ("Français", "Español") · observed · https://www.unobravo.com · none

## Conflicts
- Brand colour of the business page links: "#0A66C2" (scraper, business home, and in the stylesheet as the LinkedIn embed blue) against "#D34600" (scraper, inner page business/soluzioni/pmi) · https://www.unobravo.com/business against https://www.unobravo.com/business/soluzioni/pmi
- Text colour: "#1A1B1F" (scraper, both pages) against a stylesheet in which that value occurs 0 times and text points to "--text--primary" which is "black" · https://www.unobravo.com/business (scraper) against https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/css/unobravo-staging.6a2ff213927a63cfa1c1ce69.5bd3751c0.opt.min.css
- Design system: "bootstrap" (scraper) against 0 occurrences of "bootstrap" in the shared and business stylesheets and a set of named brand tokens · https://www.unobravo.com/business
- Logo orange: "#FF5032 / #FF7850 / #FFB380" (logo SVG, site and press kit) against "#d34600" (button colour) and "#ff5722" (--vibrant-orange token): the wordmark and the buttons use different oranges · https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/6340630bc206e31f7b7701dc_logo.svg against https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/css/unobravo-staging.6a2ff213927a63cfa1c1ce69.5bd3751c0.opt.min.css
- Inter weight: file named "inter-v19-latin-600.woff2" declared as "font-weight:700" · https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/css/unobravo-staging.shared.3f4ae696c.min.css
- Number of professionals: "9.500+" (https://www.unobravo.com/business) against "più di 9.000 professionisti" (year letter 2025-12-30) against "oltre 7.200 psicologi e psicoterapeuti" (press kit bio, dated 2025-06) against "oltre 7.000" (customer posts)
- Number of partner companies: "450+" (https://www.unobravo.com/business and the company post of 2026-10-23) against "Oltre 300 aziende" (year letter 2025-12-30 and founder post 2026-02-03) against "Oltre 200 aziende" (founder post 2025-08-08, dated earlier)
- Number of people supported: "+500.000" (https://www.unobravo.com) against "435.000" (year letter 2025-12-30) against "oltre 400.000 pazienti" (manifesto and Global Summit interview)
- Name of the account role: "Client Success Manager" and "Client Success Cases" (menu) against "Customer Success Manager dedicata" and "team Client Success" in the FAQ, same page · https://www.unobravo.com/business
- Name of the B2B leads: Francesco Foffa "VP @Unobravo" (LinkedIn headline) against "Head of Sales, Welfare & Strategic Partnerships" (https://comunicazioneitaliana.net/aziende/unobravo); Roberto Spina "Head of Business Development" against "Business Development Senior Manager" (same page and the Forum post)
- Name of the product line: "Unobravo per le aziende" (FAQ), "Servizio di Consulenza Psicologica Aziendale" (title), "Unobravo B2B" and "#unobravoallavoro" (LinkedIn) · https://www.unobravo.com/business , https://it.linkedin.com/company/unobravo

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://www.unobravo.com/business | curl | 254099 | yes |
| https://www.unobravo.com | curl | 418292 | yes |
| https://www.unobravo.com/manifesto | curl | 47304 | yes |
| https://www.unobravo.com/dentro-menti-fuori-tabu | curl | 80532 | yes |
| https://www.unobravo.com/rassegna-stampa | curl | 91039 | yes |
| https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/css/unobravo-staging.shared.3f4ae696c.min.css | curl | 32290 | yes |
| https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/css/unobravo-staging.6a2ff213927a63cfa1c1ce69.5bd3751c0.opt.min.css | curl | 67037 | yes |
| https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/css/unobravo-staging.68c7b3fac54c25575373694f.bd832a71d.opt.min.css | curl | 86266 | yes |
| https://cdn.prod.website-files.com/6340630bc206e3e9f1770198/6340630bc206e31f7b7701dc_logo.svg | curl | small | yes |
| press kit zip, 7 files, 24696122 bytes (download 1 of 2, read 3 files: logo SVG, logo PNG, CEO bio) | curl download | 24696122 | yes |
| MINDex infographics + PDF zip, 6 files, 2562897 bytes (download 2 of 2, listed only) | curl download | 2562897 | yes |
| https://www.unobravo.com/business (branding) | Firecrawl scrape | branding object | yes |
| https://www.unobravo.com/business/soluzioni/pmi (branding) | Firecrawl scrape | branding object | yes |
| LinkedIn company page and 8 company posts, via search | Exa search | highlights | search result, not the live page |
| LinkedIn posts of Danila De Stefano (8) and the year letter, via search | Exa search | highlights | search result, not the live page |
| LinkedIn posts and profiles of Roberto Spina, Francesco Foffa, Fulvio Gaudioso, Pierquinto Manco, plus ghrsummit.it and comunicazioneitaliana.net pages, via search | Exa search | highlights | search result, not the live page |
