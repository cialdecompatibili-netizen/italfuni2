# edilextreme4

Sito Jekyll su GitHub Pages: https://cialdecompatibili-netizen.github.io/edilextreme4/

## Cose che funzionano
- Skill Impeccable (design): installata a livello progetto con `npx --yes impeccable install --providers=claude --scope=project` dalla radice del progetto. I flag evitano le domande interattive. Dopo l'installazione, in Claude Code (anche nella scheda Code di Claude Desktop) lanciare `/impeccable init`.
- Controllo design senza LLM: `npx impeccable detect --json _layouts _includes index.html` (trova per esempio testo con contrasto sotto 4.5:1).- La home e' fatta di blocchi in `_data/blocks_home.json` (campi id, nome, enabled, html), letti anche dall'admin: modificare solo il contenuto di `html`, mai la struttura. Fare prima un backup e verificare il JSON riletto dopo la scrittura.
- Comandi PowerShell molto lunghi falliscono (limite della riga di comando): salvare lo script in un file .ps1 e lanciarlo con `powershell -NoProfile -ExecutionPolicy Bypass -File`.
- Anteprima prima di pubblicare: creare un HTML statico con i blocchi e fare lo screenshot con `chrome.exe --headless=new --screenshot=... --window-size=1440,3000`. La larghezza minima di Chrome headless e' 500 px, sotto viene ritagliata.
- Il motore binario di Impeccable non e' nel repo (e' in .gitignore): si riscarica al primo uso.
- Servizi: pagine in `_servizi/` (collection), card "Altri servizi" in fondo da `_includes/servizi-correlati.html` richiamato in `_layouts/single.html` (solo `page.collection == "servizi"`). In Liquid NON scrivere `a contains b == false` (viene letto male): usare `{% if a contains b %}{% continue %}{% endif %}`.
- La build locale (`bundle exec jekyll build`) non parte su questo PC (manca la gemma github-pages): si controlla dopo il deploy sul sito online.

- Il detector su cartella (`npx impeccable detect .`) NON legge i blocchi di `_data/blocks_home.json`: per controllare la home scansionare l'URL online (`npx impeccable detect --json <url>`) dopo il deploy. In PowerShell 5 il JSON restituito e' un array annidato: scorrerlo con due foreach.
- Logo (ottobre 2026): sorgente `assets/images/favicon.svg` (E fatta di 4 rect, X di 2 path con soli M/L). Colori attuali: sfondo giallo #efbb20, E #0f1a00, X rossa #e10600. Per cambiare colori: modificare l'SVG e rigenerare con Python+PIL (disegnare rect e poligoni a 8x e ridurre con LANCZOS) favicon-32/192/512.png, apple-touch-icon.png (180) e favicon.ico (anche quello nella root). Nel menu il logo e' `favicon-192.png`. Non lasciare cartelle di backup dentro il repo (Jekyll le pubblica): sono in Desktop\claudetemp\logo_backup.

## Da sistemare
- I pulsanti "Richiedi preventivo" (blocchi pricing e cta) hanno href="#": manca un contatto reale (modulo, mail, telefono o WhatsApp).
- I blocchi pricing e cta dicono quasi la stessa cosa uno dopo l'altro.

- Menu: voci principali in _data/navigation.yml, tendine in _data/sottomenu.yml (chiave = title della voce). L'admin > Menu gestisce entrambi (bottone Sottomenu su ogni riga, un solo livello, separatori, riordino); salvando riscrive i due file e conserva il commento in testa a sottomenu.yml.

## Pubblicare e pagine fatte (ottobre 2026)
- Pubblicare con `..\pubblica.ps1` (vedi `..\claude.md`), sempre con `-Files` espliciti: in questa repo `agentold.md`, `wb.ps1`, `wb2.ps1` risultano modificati e NON vanno committati.
- Foto: `assets/images/andrew-imprenditore.jpg` (pagina Chi sono) e `assets/images/bio-photo.jpg` (avatar autore, ritaglio quadrato sul viso, reso tondo da CSS in `assets/css/main.scss`). Originale: Downloads\andrew imprenditore.jpg.
- Autore (colonna destra articoli) in `_config.yml`: `author.home: "/chi-sono/"` porta foto e nome alla pagina Chi sono. Link in `author.links`, in ordine: WhatsApp (priorita'), Email (/contatti/), poi Sito web, Twitter, GitHub, Instagram con `url: "#"` per ora.
- Contatti (`_pages/contatti.md`): bottone WhatsApp, numero +39 328 197 0254 (`site.whatsapp` = 393281970254 in `_config.yml`), modulo email con campo telefono facoltativo (finisce in coda al messaggio). Testi centrati.
- Shop disattivato (pagine con `published: false`, prodotti `output: false`); nel menu c'e' "Chi sono". Per riattivare: togliere `published: false` e rimettere `output: true`.
- Test visivo: Chrome headless per screenshot; da provare la verifica automatica con Windows-MCP.
## Regola token/tempo (da Mirco, ottobre 2026)
- Dopo il push NON aspettare la build e NON fare controlli live/polling se non richiesti: Mirco verifica da solo e i token sono contati. `pubblica.ps1` di default fa solo pull, commit e push; `-Aspetta` (con `-Url`/`-Cerca`) solo se serve davvero.
- Spesso Mirco ha un'altra sessione che committa/pusha sulla stessa repo: se `pubblica.ps1` dice "Niente da committare", controllare `git log -3` prima di rifare.
- Fare le modifiche in una sola chiamata, risposte brevissime.
## Regola di design (da Mirco, ottobre 2026)
- MAI bordi laterali colorati (border-left verde oliva o simili) su box, citazioni, avvisi, strisce CTA: sembrano fatti da un'IA. Nessuna barretta colorata a sinistra, mai. Usare box puliti con sfondo leggero o bordo uniforme.

## Regola parole vietate (da Mirco, 3 dicembre 2026)
- MAI scrivere "edilizia acrobatica" ne' nomi di aziende concorrenti (Edilizia Acrobatica, Acrobatica, EdiliziAcrobatica) in pagine, guide, titoli, meta, FAQ, alt: e' un'altra ditta, la concorrenza, non e' per Italfuni. Anche se compare nelle ricerche di Search Console, non va usata. Termini nostri: "edilizia su fune", "lavori su fune", "lavori su corda".
- Prima di pubblicare: cercare "acrobatic" nel repo; deve restare solo nelle note interne sul concorrente.

## Blog, categorie e pagine servizio (aggiornato 29/11/2026)
- Blog: tutto in `_includes/blog-lista.html` (barra argomenti + card), usato da `_pages/blog.md` e da `_pages/cat-*.md` (una per argomento, URL `/blog/<argomento>/`). Le istruzioni per aggiungere un argomento sono nel commento in cima all'include.
- Articoli: categorie = `guide` + un argomento. Ogni post ha `permalink: /guide/<slug>/` esplicito perche' il permalink globale e' `/:categories/:title/` (cambiare categorie senza permalink romperebbe gli URL).
- Pagine servizio per citta': `_servizi/<servizio>-a-<citta>.md` con `citta:` e `foto:` nel front matter; generate dallo script `C:\Users\mirco\Desktop\claudetemp\gen_italfuni_servizi.py` (non sovrascrive i file esistenti). Servizi presenti per tutte e 5 le province: condizionatori, canne fumarie, dissuasori, guano, antimuschio, ispezione, campanili, potatura.
- Contatti: form -> Cloudflare Worker esterno (`contatti-form.evabomboniere.workers.dev`), provincia/comune/telefono accodati nel messaggio. Vedi commento NOTA WORKER in `_pages/contatti.md`.
- Menu: voce Contatti evidenziata gialla in `assets/css/menu.css` (selettore per href).
- Niente Jekyll locale (bundler fallisce): si verifica sul sito dopo la build GitHub Actions.
- Foto guide generate con Gemini: `claudetemp\foto_guide_italfuni.py` (esempio di come collegarle ai post).

## Prezzi (da Mirco, 3 dicembre 2026)
- Non esistono prezzi da pubblicare e Mirco non li sa: non chiederli piu' e non scrivere cifre in euro ne' 'da X a Y'. Il preventivo si ottiene compilando il modulo contatti o mandando 3 foto su WhatsApp: nelle pagine spiegare da cosa dipende il prezzo e rimandare a quel modulo/WhatsApp.

## Serie articoli "X senza ponteggi" a passate (da Mirco, 6 dicembre 2026)
- Obiettivo: intercettare ricerche tipo "pulizia vetri senza ponteggi". Title sempre "X senza ponteggi: ..." (anche "... a Roma senza ponteggi"). Pagina madre: `/guide/edilizia-senza-ponteggi-quali-lavori-si-possono-fare-e-quando-conviene/`.
- Logica a passate. PRIMA passata = ricerca web dei temi caldi + articolo MINIMAL (circa 250 parole: "In breve", pochi punti chiave, 2 FAQ, CTA WhatsApp) che fa da linea guida. SECONDA passata = lo stesso articolo riscritto approfondito (formattazione, grassetti, sezioni, FAQ con JSON-LD, sull'esempio di `2026-12-03-pulizia-vetri-e-vetrate-quanto-costa-e-ogni-quanto-farla.md`). NON scrivere subito l'articolo lungo e non pubblicare solo appunti.
- Lavorare a lotti di 5 articoli, un solo commit per lotto (push_files). Alternare un lotto scelto per profitto e uno scelto dai dati degli utenti.
- Dati utenti: zip Search Console in Downloads (`https___italfuni.it_-Performance-on-Search-<data>.zip`). Estrarre in `claudetemp` con PowerShell (Expand-Archive) e leggere `Query.csv` e `Pagine.csv`. `Downloads\ft_perf` e' di un altro sito. Scegliere le query con molte impressioni e zero clic.
- Lotti fatti, tutti prima passata, data 2026-12-06. Lotto 1-5: facciata, balconi e frontalini, tinteggiatura, tetto e infiltrazioni, impermeabilizzazione terrazzo e copertura. Lotto 6-10: cornicioni e intonaci, sigillature, vetri, pulizia grondaie, condizionatore. Lotto 11-15 (da dati): lavori su corda a Roma, rifacimento grondaie Roma, rifacimento tetto Roma, linee vita Frosinone/Viterbo/Latina/Rieti, lucernari e capannoni.
- Prossimi candidati da dati: potatura alto fusto (Rieti e Frosinone, la pagina potatura Frosinone ha 15 clic), restauro facciate storiche e centri storici, insegne in quota, pulizia vetrate Roma, fotovoltaico, pioggia di guano. Le query di Bologna e Firenze sono fuori zona. Le query con "edilizia acrobatica" NON si usano (regola sopra).
- Da fare: seconda passata sui 15 articoli, partendo da quelli con piu impressioni (grondaie, lavori su corda Roma, tetto Roma). Poi aggiungere link dalla pagina madre ai 15 articoli.
- Foto: tutti i post usano `blog-edilizia-su-fune.webp` tranne vetri. Categorie usate: Condomini, Edilizia su fune, Tetti, Grondaie, Vetri, Condizionatori, Sicurezza: devono combaciare con `_pages/cat-*.md` (Condomini, Grondaie, Condizionatori, Sicurezza non verificate).
- Appunti di ricerca: `NOTE-SENZA-PONTEGGI.md` nella root (e' pubblico: spostarlo se serve).

## Logica conversione guide (da analisi Search Console 6 dicembre 2026)
- Le query sono quasi tutte da cliente ("roma", "vicino a me", "chi chiamare", "ditta per"): chi cerca vuole assumere. Il problema e' la posizione (15-40) e il passaggio guida -> pagina servizio, non il testo.
- Ogni guida deve avere: (1) striscia mini in alto con {% include servizio-cta.html tipo="mini" testo="..." link="/<pagina-servizio>/" linktesto="Servizio X a Roma" %} (WhatsApp + link alla pagina che ranka), (2) frase "Cerchi una ditta per X a <citta>? Vedi il servizio ..." sotto "Come ottenere un preventivo reale".
- Pagine servizio da linkare: grondaie Roma /manutenzione-e-sostituzioni-pulizia-grondaie-roma/ (493 impr, CTR 1.4%), edilizia su fune Roma /servizio/edilizia-su-fune-roma/ (249 impr), tetti Roma /ristrutturazione-e-manutenzione-tetti-roma/ (169 impr). Per altre citta' usare la pagina servizio della citta'.
- Il messaggio WhatsApp parte con il titolo della guida: guardando i messaggi in arrivo si capisce quale guida converte.
- Priorita' seconda passata: query con molte impressioni e 0 clic (edilizia su fune, riparazione grondaie, sostituzione grondaie, pulizia vetrate Roma, linee vita Frosinone/Viterbo/Latina).
