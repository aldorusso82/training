# TRAIN.ALDO — istruzioni di progetto per Claude Code

## Chi e cosa
- Utente: Aldo, allenatore e giocatore di padel, scrive in italiano. Risposte concise e dirette, niente giri di parole.
- Progetto: web app personale di allenamento "TRAIN.ALDO", da installare su iPhone e iPad come PWA ("Aggiungi alla schermata Home" da Safari).
- Hosting: GitHub Pages, repository `aldorusso82/training`, branch `main`, cartella root.
  URL finale: https://aldorusso82.github.io/training/
- Aldo non è uno sviluppatore: quando serve una sua azione (login, impostazioni GitHub), spiegala passo per passo con i nomi esatti dei pulsanti.

## Requisito n.1 — immagini REALI
- Ogni esercizio deve mostrare foto reali o frame video di una persona che esegue il movimento. MAI icone, disegni, SVG stilizzati o illustrazioni: servono per riconoscere il movimento a colpo d'occhio.
- Fonte principale: free-exercise-db (https://github.com/yuhonas/free-exercise-db). Contiene ~870 esercizi con 2 foto ciascuno (0.jpg = inizio, 1.jpg = fine).
  - Elenco: https://raw.githubusercontent.com/yuhonas/free-exercise-db/main/dist/exercises.json
  - Foto: https://raw.githubusercontent.com/yuhonas/free-exercise-db/main/exercises/<Nome_Cartella>/0.jpg e /1.jpg
  - SCARICA le foto nella cartella `img/` del repo (niente hotlink): così l'app funziona anche offline.
  - Verifica la licenza nel repo originale e metti un credito nel footer dell'app.
- Corrispondenze già verificate (nome cartella nel database):
  Goblet_Squat · Chin-Up · Dumbbell_Rear_Lunge · Inverted_Row · Inverted_Row_with_Straps · One-Arm_Dumbbell_Row · One_Arm_Lat_Pulldown · Reverse_Flyes · Front_Box_Jump · Alternate_Hammer_Curl · Barbell_Deadlift · Dumbbell_Bench_Press · Barbell_Hip_Thrust · Single_Leg_Glute_Bridge · Plank · Barbell_Curl · Lying_Triceps_Press · Suspended_Push-Up · Suspended_Fallout
- Da cercare in exercises.json: step up, single leg RDL, incline dumbbell press, dumbbell flyes, dumbbell shoulder press, lateral raise, front raise, overhead triceps extension, TRX/suspension varianti.
- Esercizi NON presenti (es. Cossack squat, leg extension iso, plank shoulder tap, push up to toe tap): usa un video YouTube incorporato (dominio youtube-nocookie.com).
  - Non inventare MAI un ID video. Cerca il tutorial, verifica che il video esista e che consenta l'incorporamento, poi inseriscilo.
  - In alternativa prevedi uno spazio "foto tua": Aldo può fotografarsi in palestra e mettere il file in `img/`.
- Mostra sempre le foto grandi (larghezza piena), con le due posizioni inizio/fine affiancate o alternabili con un tocco.

## Programma attuale (base)
Se Aldo incolla una scheda aggiornata, quella ha la priorità e sostituisce questa.
Tieni il programma in `data/program.json`, separato dal codice, così si aggiorna senza toccare l'interfaccia.
- Più schede periodiche in `plans[]` (id, name libero, months = mesi in cui si apre da sola, days). Menu "Scheda" in alto per consultarle.
- Un giorno identico a un'altra scheda si scrive `{"id":"d2","tab":"Day 2","same":{"plan":"lug-set","day":"d2"}}`.
- Senza `rest` nel blocco l'app mostra i pulsanti di recupero 1'/75''/90''/2'. `note` su un esercizio = testo mostrato accanto alle reps; `name` su un esercizio = nome diverso per quella scheda.
- Schede attuali: Luglio–Settembre (sotto), Ottobre, Novembre (vedi program.json).
- `cooldowns` in program.json = 4 sequenze di defaticamento yoga (≥10', foto reali, timer guidato) aggiunte in fondo a OGNI giorno. Ruotano ogni 2 settimane da `rotation.start` (lunedì 21/9/2026): A Completa → B Anche → C Schiena e spalle → D Post-corsa. Motivo: stessa sequenza 2–3 settimane per imparare le posizioni e misurare i progressi.
- `yoga` in program.json = tab "Yoga" sempre visibile: 4 video Flexibility + 4 Forza (intermedio, ~30'). Ogni lunedì cambia il "video della settimana", alternando Flexibility e Forza. Aldo può anche scegliere su Nike Training Club.
- Day 4 di Ottobre/Novembre: varianti Padel/Running · HIIT TRX (casa) · Conditioning (palestra). Sezione `hiit` = work/rest/rounds/roundRest con timer guidato.

Day 1 — Legs + Pull
- Mobilità 5': Leg extension iso monolaterale 20'' ×3 · Elbow plank shoulder tap 8+8
- A ×4 (rec 90''): A1 Goblet squat 8 · A2 Chin up 5
- B ×4 (rec 90''): B1 DB back lunge 5/5 · B2 Australian pull up max
- C ×3 (rec 75''): C1 Cossack squat 6/6 · C2 DB row 6/6
- D ×4 (rec 75''): D1 Single arm lat machine 6 · D2 Reverse fly 6

Day 2 — Metabolic + Cardio
- Mobilità 5': Jump rope 10-20-30-40-50-40-30-20-10
- A ×3 (rec 2'): A1 Step up 6/6 · A2 Run 1000 m
- B ×3 (rec 90''): B1 Box jump 6 · B2 Run 500 m
- C ×3 (rec 60''): C1 Triceps extension 8 · C2 Hammer curl 8

Day 3 — Legs + Push (variante PALESTRA)
- Mobilità 5': Bridge iso mono 20'' ×3 · Push up to toe tap 8 ×3
- A ×4 (rec 2'): A1 Deadlift 6 · A2 DB bench press 6
- B ×4 (rec 90''): B1 SL RDL 6/6 · B2 DB incline bench 6/6
- C ×3 (rec 75''): C1 SL hip thrust (panca) 6/6 · C2 Chest fly 5
- D ×3 (rec 60''): D1 DB military press 6/6 · D2 Alzate laterali 6

Day 3 — variante TRX (selezionabile con un interruttore Palestra/TRX)
- Mobilità: Bridge iso mono 20'' ×3 · TRX fallout 8 ×3
- A ×4: A1 TRX squat to row 6 · A2 TRX push up (piedi nel TRX) 6
- B ×4: B1 TRX single leg squat 6/6 · B2 TRX incline push up (mani nel TRX) 6
- C ×3: C1 TRX hip press monolaterale 6/6 · C2 TRX chest fly 5
- D ×3: D1 TRX Y raise 8 · D2 TRX T fly 8
- Nota progressione da mostrare nell'app: aumentare il carico con angolo del corpo → tempo sotto tensione (3'' discesa) → lavoro monolaterale.
- Blazepod: finisher opzionale dopo il blocco D.

Day 4 — Intervals + Arms
- Running interval 30': 1:1 · 2:2 · 3:3 · 3:3 · 2:2 · 1:1 (min corsa : min recupero), passo corsa ~5'20"–5'30"/km
- A ×4 (rec 75''): A1 Front raises 8 · A2 Barbell curl 8 · A3 French press 8
- Alternativa Day 4: tennis, running o padel 60'

## Atleti (link personali)
- Aldo = link base (https://aldorusso82.github.io/training/), dati in data/program.json.
- Altri atleti: file data/athletes/<id>.json con {name, plans[]} (stessa struttura dei plans; esercizi, yoga e defaticamento arrivano da program.json). Link: …/training/?atleta=<id>. L'atleta resta ricordato sul dispositivo; ?atleta=aldo torna ad Aldo.
- Diario e kg di ogni atleta sono separati in localStorage (prefisso trainaldo.@<id>.). Il manifest NON ha start_url, così l'icona sulla Home mantiene il link personale.
- Atleti: test (scheda dimostrativa), viviana (programma 6–7 settimane dal suo PDF). Elenco in data/athletes/index.json (serve al selettore atleta).
- Un file atleta può avere `exercises` propri (chiavi con prefisso, es. v_), `yoga:false`, `cooldown:false`, e nel piano `note` (regole mostrate in ogni giorno).
- Selettore atleta nel menu Scheda: visibile solo sul dispositivo di Aldo (flag localStorage trainaldo-coach, impostato aprendo ?atleta=aldo o senza parametro).
- Tipi di sezione in più: esercizio a tempo (`time` sull'item → pulsante ▶ timer di lavoro), `rest: 0` = senza recupero, `emom` (minutes + items; `editable` = reps modificabili), `run` (minutes, pace, note), `timer` (durata impostabile), giorno `optional`.

## Funzioni
- Tab per i 4 giorni; per ogni blocco: lettera, tipo (superset/circuito/triset), serie, recupero.
- Riga esercizio: nome, reps, attrezzo, kg; tocco = si apre la scheda con le foto (e il video se presente).
- Kg modificabili per esercizio, salvati in localStorage (ogni dispositivo ha i suoi dati).
- Timer di recupero: pulsante grande "Avvia" nella striscia del recupero, overlay a schermo intero con anello di countdown, colore arancio negli ultimi 10'', verde a fine; vibrazione/suono a fine se il dispositivo lo permette.
- Day 4: griglia visiva degli intervalli, meglio se con timer guidato corsa/recupero.

- Giorni: l'app apre il "prossimo" giorno (quello dopo l'ultimo Allenamento registrato con planId/dayId). Padel, Corsa, Stop non fanno avanzare. Ordine dei giorni modificabile nel menu Scheda (localStorage order.<planId>).
- Promemoria (in app, nessun server): se non ci si allena da ≥2 giorni compare un avviso con frase motivazionale (program.json → motivation). "Programma" salva il prossimo allenamento e scarica un evento .ics con avviso 30' prima, così la notifica arriva dal Calendario dell'iPhone. Notifiche push vere richiedono un server (possibile con Cloudflare Workers).
- Diario: tipi Allenamento, Padel, Corsa, Yoga (contano come allenamento), Fisioterapia, Nota, Stop (motivo + "fino al"). Durante uno stop niente avvisi.
- Pagina del giorno: "⇄ Inverti con…" scambia due giorni (stesso ordine del menu Scheda); "✓ Fatto …" se registrato questa settimana, ✓ anche sul tab.
- Inizio della settimana scelto dall'atleta nel menu Scheda (localStorage weekStart, 0=dom … 6=sab, default lunedì): vale per il conteggio settimane e le statistiche settimanali.
- Settimana della scheda: schede mensili = blocchi di 4 settimane lun–dom dal primo lunedì del mese (i giorni prima contano come sett. 1; poi si ricomincia da 1). Programmi a durata (plan.weeks, es. Viviana 7) = settimane dal primo allenamento.
- Il ✓ "fatto" (nero) vale per il GIRO in corso (si azzera quando tutti i giorni sono fatti o si ripete un giorno) E solo per la settimana di calendario in corso: a inizio settimana (weekStart) i ✓ si azzerano da soli (dal 06/10). ✓ e "prossimo" riconoscono anche le registrazioni senza dayId dal testo («Ottobre · Day 1»). Il prossimo salta i giorni già fatti in settimana.
- Registra: minuti e kcal (Apple Watch) + pulsante "Incolla" che legge un testo tipo «45 min 420 kcal». Una web app non può leggere Apple Salute direttamente.
- Programma: promemoria ripetibili ogni settimana (RRULE nel .ics). Notifiche push vere = server (Cloudflare Worker + Web Push), non ancora fatto.

- Timer recupero: campanello a 15'' dalla fine; a tutto schermo o ridotto a banner in basso (preferenza nel menu Scheda).
- 📝 Nota per il coach su ogni esercizio (exnote.<ex>) + «💬 Invia sensazioni al coach» = messaggio WhatsApp precompilato (wa.me senza numero). Playlist preferite (Forza/Cardio/Yoga): icona verde 🎵 accanto a «Inverti con…» in ogni giorno (anche Yoga) → scelta playlist e impostazione link; link anche nel menu Scheda.
- ⏱ Timer libero (icona accanto a 🎵): Tabata 20/10×8, EMOM, intervalli personalizzati (lavoro/recupero/giri) con il timer guidato. Nel foglio 🎵 «Ascolta qui» = lettore Spotify/YouTube incorporato (limiti: si ferma a schermo bloccato, Spotify senza login = anteprime 30'').

- Musica: solo link esterni (▶ apre Spotify ecc.), niente player incorporato (tolto il 05/10). Item con `alts:[exKey,…]` = selettore variante nella riga (scelta in localStorage alt.<plan>/<day>.<code>); `short` = etichetta del chip. Day 2: tricipiti manubri/TRX/push up gomiti stretti TRX.
- program.json → weekMotivation {1..5}: messaggio mostrato dopo «Registra allenamento» in base agli allenamenti della settimana.

- Diario: Progressi carichi = 3 maggiori aumenti + «Tutti i carichi» a tendina; Storico = ultime 6 voci come riga sintetica (data · cosa · min · kcal) che si apre per dettagli/💬/✕, le più vecchie in «Vecchie registrazioni».

- 📅 (accanto a 🎵 in ogni giorno) = «Pianifica la settimana»: si scelgono i giorni e l'ora, gli allenamenti della scheda (in ordine) vengono assegnati ai giorni; un unico .ics con avviso 30' prima + pulsante «Google» per ogni evento (link calendar.google.com TEMPLATE con RRULE settimanale). Scelte in localStorage weekPlan. Il bottone in alto mostra «<scheda> - impostazioni».

- program.json → motivationLinks [{label,url}]: link di ispirazione mostrati nell'avviso «Non ti alleni da N giorni» (ora: Instagram ilsaggiodellosport). Aldo vuole poter allegare anche libri (da chiedergli).

- program.json → bookLines [{src,text}]: frasi motivazionali ORIGINALI ispirate ai libri di Aldo (Sun Tzu, Antifragile; «Niente teste di cazzo» da definire). Non copiare estratti dei libri (diritto d'autore).

## Design
- Colori (v74, 03/12, deciso da Aldo): quelli di Bow = nero #0f0f10, arancio #e8672a (dal pallone del logo, var --acc, testo sopra --on-acc #111), bianco/carta #f3f2ef come sfondo; il granata #8b1a1a (var --red) resta come SFUMATURA (bagliori radiali nell'header, nel riquadro del giorno, quadrante Strength, sezioni). Header e footer neri, contenuti chiari. In Rehab/Nutrition --red diventa blu/verde e cambia solo la sfumatura. Profili con `theme` (Fisio Hub): --red e --acc = colore del profilo.
- Stile v74 (ispirato alle grafiche Hippo che Aldo ha mandato, senza loghi Hippo): titoli e numeri in Barlow Condensed Black Italic maiuscolo; «Beyond» a pennello (Caveat Brush) in filigrana nell'header; barrette arancio/bianco/granata in alto; divisore con tacca arancio sotto il titolo pagina; numeri della settimana in riquadri neri tipo tabellone; pulsanti e icone LUCIDI (gradiente con riflesso in alto, sfera arancio con punto luce per tasto Home e icone dei quadranti, alone arancio sulla voce attiva del footer). Tutto nel blocco «v74» in fondo a styles.css.
- v75 (03/12): font del mock-up, self-hosted e OFL (Google Fonts): Bebas Neue (fonts/BebasNeue.woff2) per nome atleta, titoli di pagina e del giorno, numeri, lettere dei blocchi, pulsanti e quadranti; Yesteryear (fonts/Yesteryear.woff2) per «Beyond» in filigrana nell'header. Il marchio TRAIN.BEYOND resta Barlow Condensed, i messaggi motivazionali Caveat Brush. Rehab blu e Nutrition verde restano (confermato da Aldo 03/12).
- Leggibilità iPhone (versione compatta chiesta il 02/10): testo base 16px, nomi esercizi 16px bold, aree toccabili almeno 44px, contrasto alto.
- Rispetta le safe area di iPhone (notch e barra home).

## PWA
- manifest.json (nome TRAIN.ALDO, display standalone, colori granata/bianco), icone incluse apple-touch-icon 180×180.
- Meta tag per iOS: apple-mobile-web-app-capable, status bar, viewport-fit=cover.
- Service worker con cache di pagina, dati e immagini per l'uso offline in palestra.
- A OGNI rilascio incrementa la versione della cache in sw.js, altrimenti l'iPhone continua a mostrare la versione vecchia.

## Struttura
index.html · styles.css · app.js · data/program.json · img/ · icons/ · manifest.json · sw.js

## Flusso di lavoro
- Dopo ogni modifica: prova l'app, poi commit con messaggio chiaro in italiano e push su `main`.
- Verifica che GitHub Pages sia attivo (Settings → Pages → Deploy from a branch → main, /root). Se non lo è, guida Aldo passo per passo.
- A fine lavoro scrivi ad Aldo in 2–3 righe cosa è cambiato e ricordagli di chiudere e riaprire l'app sul telefono.

- Nota unica per allenamento (06/10): textarea «📝 Nota per il coach su questo allenamento» in fondo a ogni giorno (localStorage daynote.<plan>.<day>), inclusa nel messaggio WhatsApp sotto «Note:». Beep timer in background impossibile su iPhone (web app sospesa): serve push da server.

- Day 2 di Ottobre/Novembre (11/10): ha `variants` Metabolic (copia di Luglio–Settembre) e Cardio senza attrezzi (corda 10' + stretching dinamico + corsa a intervalli 5×1', 4×2', 2×3' a 4'50"/km, sezione `intervals`). Frasi `motivation` e `bookLines` riscritte (v27).

- v29 (13/10): «▶ Inizia allenamento» sotto il titolo del giorno (localStorage session {start,planId,dayId}): barra nera «In corso» con minuti; «■ Fine» apre il Registra con minuti e ora di inizio già compilati. «Serie fatte»: quadrati numerati sotto ogni blocco (localStorage sets.<piano>.<giorno>.<variante>.<n>, valgono per la giornata, si azzerano al Registra). Swipe sx/dx: nella scheda esercizio = esercizio successivo/precedente; nel timer guidato = fase successiva/precedente; nel timer recupero swipe sx = chiudi. program.json: `cue` (descrizione + tips) ora su tutti gli esercizi tranne yoga e tk_core.

- v30 (04/11): piano `nov` rinominato «Novembre – Dicembre» (months [11,12]), nuovi Day 1–5 di Aldo (Day 4 = 3 sezioni `emom` da 8', Day 5 = `timer` Boxing 60' badge BOX + `run` 30'). 17 esercizi nuovi in program.json; foto scaricate in img/ (Air_Bike, Sled_*, Power_Clean, Lying_Leg_Curls, Hanging_Pike, Landmine_*, One-Arm_Kettlebell_Swings). kb_bottomup_march, trx_skater_squat, kb_towel_curl: video YouTube verificati (v35). Day 5 è `optional` (v31).

- v32 (04/11): piano `nov` con ordine giorni D1, D3, D2, D4, D5 (settimana tipo Lun D1 · Mar D3 · Mer riposo · Gio D2 · Ven D4). Day 3 e Day 4 hanno `variants`: circuito oppure «Padel» (nessun padel = tutti e 4 gli allenamenti). `plan.note` = settimana tipo.

- v33 (04/11): tab rinumerati in ordine: Day 1 forza gambe (id d1) · Day 2 circuito potenza/Padel (id d3) · Day 3 forza stacco+trazioni (id d2) · Day 4 conditioning/Padel (id d4). Gli id interni restano invariati per non perdere il diario.

- v34 (05/11): le schede possono avere `from`/`until` (date ISO): hanno priorità sui `months` per la scelta automatica. Ottobre `until` 2026-11-08 (finisce la settimana), Novembre–Dicembre `from` 2026-11-09 `until` 2026-12-31. La scelta manuale nel menu Scheda vale finché la scheda automatica non cambia (salvata come `auto`).

- v36 (05/11): restyling minimal (riferimenti Runna/Nike/TrainingPeaks/Blazepod): header avorio con solo marchio + tab dei Day (fatto = nero, prossimo = bordo granata, selezionato = granata, opzionale = tratteggiato); card granata «hero» con titolo del giorno e «Inizia allenamento»; riquadri «fatti/tempo/kcal» della settimana (weekStatsHtml); footer fisso a 4 voci Oggi · Scheda (menu schede) · Diario · Musica (sostituisce i due pulsanti in alto, che restano nel DOM nascosti). Yoga resta tab accanto ai Day. Nessun giorno di calendario lun–dom: la scheda arriva dal trainer, l'atleta decide quando farla.

- v37 (05/11): footer Plan · Oggi · Diario · Musica (Plan = menu schede/ordine/inizio settimana/timer; le playlist stanno solo in Musica). Header granata con logo Bow (img/bow-logo.png su pastiglia bianca) e, per i piani con `weekSlots` {train,optional,yoga} (ora `nov`), settimana a 7 caselle che parte dal giorno scelto in Plan («La mia settimana inizia di»): Day 1 cade quel giorno. «📤 Immagine social» in ogni voce del Diario: card 1080×1920 (canvas) condivisibile/scaricabile con logo Bow. Colori: header granata, card del giorno nera, footer nero.

- v38 (05/11): sfondo grigio (--bg #e6e7ea). Footer a 6 voci: Plan · Oggi · Diario · Alimentazione · Rehab · Drills (musica tolta: è nel 🎵 in alto ai giorni). Alimentazione/Rehab/Drills = schede segnaposto (openInfo, INFO in app.js) con «Scrivi al …» WhatsApp e, in Rehab, «+ Registra seduta di fisioterapia»; contenuti da definire con Aldo. «BEYOND ORDINARY WORKOUT» sotto il marchio nell'header. Riquadri «fatti/tempo/kcal» in Oggi e le statistiche del Diario sono cliccabili: aprono lo storico (filtrato settimana/mese/stop). Card social: 📤 su ogni riga dello storico + pulsante «Crea la card per i social» dopo ogni registrazione.

- v39 (05/11): Rehab = protocolli scritti. program.json → `rehab: [{id,title,text}]` (text con \n = paragrafi; ora vuoto, aspettiamo i testi del fisioterapista: non inventare contenuti clinici). Si leggono nella voce Rehab del footer e compaiono in un giorno aggiungendo la sezione `{ "type": "protocol", "ref": "<id>" }`. Drills: rimandati a quando l'app si apre a tutti.
- v40: footer Plan·Diary·Nutrition·Rehab·Drills (niente Oggi/Musica); supporto per profilo: theme {primary,dark,soft}, rehab, docs (documenti per sezione food/rehab). I dati sanitari NON vanno nel repo pubblico senza protezione.
- v41: header TRAIN.BEYOND + ORDINARY WORKOUT (font Barlow Condensed Black Italic self-hosted, OFL), nome atleta in riga piccola. Cassaforte: file cifrati AES-GCM (PBKDF2 600k, formato 'BV1'+salt+iv+ct) in data/vault/*.enc e profili riservati data/athletes/<id>.enc; passphrase NON nel repo (la sa Aldo). Profilo M.F. Arnese (?atleta=arnese, tema blu Fisio Hub, 3 giorni = 3 fasi del protocollo). Per ricifrare: script locale con cryptography (non in repo).
- v42: header senza giorni settimana (la settimana sta nel Diary: strip 7 giorni con Rest/Stop/fatto + riquadri settimana/mese); Plan con menù a tendina e 'La mia settimana inizia' su una riga; hero centrato; passphrase cambiata (non nel repo); profilo Fisio Hub di prova selezionabile dalla lista atleti (solo coach) in Plan.
- v43: titolo Train.Beyond centrato e più grande; riquadro nero più compatto; musica = pulsante flottante verde sempre visibile (bottom-right sopra il footer), tolta dai tool del giorno.
- v44: header calibrato (titolo + 'ORDINARY WORKOUT' piccolo accanto a BEYOND, logo Bow più grande), footer più grande (66px, icone 28), tab giorni più piccole, titolo hero bilanciato; Diary: sezione 'Invia al coach' (richiama note settimana, 'Sistema con IA' = copia prompt e apre claude.ai, invio WhatsApp). IA integrata vera richiederebbe un backend.
- v45: profilo Arnese/Cuoco: giorni senza descrizione di fase, scheda diretta (il protocollo resta nella card Rehab).
- v46: Day 5 tolto (Aldo); icone giorno (🦵 forza gambe, 💪 forza, ⚡ potenza/circuito, ⏱ conditioning, 🧘 Yoga con scritta) via dayIcon(); header: titolo+ORDINARY WORKOUT, seconda riga atleta·mese (o 'Settimana N' per i piani kind:'rehab') + logo Bow; footer grafite #2b2c33 più alto; 'Recupero'→'Rest' con pulsanti neri; anteprime file cifrate (docs[].thumb, .thumb.enc) in Nutrition/Rehab; protocolli con days:[…] in program.rehab diventano piani 'Rehab · …' (kind:'rehab') apribili da Rehab; Fisioterapia segnata nella settimana del Diary; nuove icone app (TB granata) e manifest TRAIN.BEYOND (su iPhone serve togliere e riaggiungere l'app alla Home).
- v47: footer sempre visibile sotto Plan/Diary/Nutrition/Rehab/Drills e schede esercizio (sheet sopra il footer, voce attiva evidenziata).
- v48: footer sempre visibile sopra a tutto (sheet, timer, visualizzatore file); icone giorno a penna SVG (ICONS); hero con descrizione e senza 'salva l'ora'; tolti calendario (17) e 'scegli e parte il timer'; strumenti compatti (⏱ ⇄ solo icone); intestazione blocchi a destra; card social in stile disegnato grigio/granata/nero (font Caveat Brush self-hosted).
- v49: scala font unica nelle sezioni (.sheet-inner 14px, titoli 12px maiuscoli); header Train.Beyond sempre visibile sopra le sezioni (senza tab Day), un tocco sul titolo torna alla home.
- v50: titoli di sezione 18px (Plan, Diary, Nutrition, Rehab, Drills), titolo sheet 22px.
- v51: header position:fixed (altezza in --hdr con ResizeObserver); fix settimana Diary (classe .rest in conflitto → .s-rest); numeri riquadri più piccoli (20px).
- v52: nei piani kind:'rehab' tolte le alternative Padel e Corsa (resta Stop/riposo), sia sotto il giorno sia nel form di registrazione.
- v53: sezioni più compatte (barra ✕ ridotta, meno spazio sopra), Diary: Luogo/Tipo mese/Tipo sett. in 3 colonne; messaggi motivazionali (promemoria, flash, card social) in Caveat Brush; apple-touch-icon ?v=2. Libri: epub si leggono direttamente, niente PDF; nell'app solo parafrasi (bookLines), mai estratti.
- v54 (06/11): atleta Lucas Chaves (`data/athletes/chaves.json`, link `?atleta=chaves`, in index.json). Due piani: «Rehab» (kind:'rehab', Day 1) e «Tecnico (Drills)» (Day 1); esercizi propri con prefisso `c_`. Foto reali solo dove esistono nel database (calf, DLR, trap bar, sissy squat, skip); senza foto: mobilità caviglia KB, step down, pogo hops, drill di palleggio. Scheda Strength non ancora fornita. File in chiaro (non cifrato).
- v55 (06/11): tema blu per Rehab: classe body.rehab-blue (--red #1d4e89) attiva con la voce Rehab del footer e con i piani kind:'rehab' (blueTheme() in app.js); non si applica ai profili con theme proprio.
- v56 (06/11): Lucas Chaves ha 3 piani: «Novembre Strength» (months [11,12], Day 1 dal suo testo), «Rehab» e «Practice» (ex Tecnico/Drills; months []). Footer «Drills» rinominato «Practice» (id navDrills invariato). Foto nuove: Monster_Walk, Elliptical_Trainer, Leg_Extensions, Leg_Press (la leg press monopodalica usa la foto a due gambe).
- v57 (06/11): icona casetta (.home-ico) in alto a sinistra nell'header: indica che il titolo/fascia riporta alla schermata di allenamento.
- v58 (06/11): footer Plan · Practice (icona pallone) · Nutrition · Rehab · Diary; «Scheda» → «Scheda di lavoro»; recuperi dei blocchi di Lucas (Strength/Rehab) senza «rest» = chip a scelta 1'/75''/90''/2'; tolta la scritta «tra un giro e l'altro».
- v59: tutta la fascia con la casetta (.brand) è cliccabile e riporta alla home.

- v60 (10/11): home = «Plan» (renderHome, state.view 'home'|'training') con 4 quadranti Strength · Practice · Nutrition · Rehab; planOfKind(): Strength = piani senza kind 'rehab'/'practice', Practice = piano con `kind:'practice'` (Lucas: id tecnico). La pagina dei Day si chiama «Training» (secTitle nell'header, riga .sec-row con ingranaggio = Impostazioni/openPlans). Footer Plan · Nutrition · Rehab · Diary · Drills (navDrills = clip YouTube di basket, ancora segnaposto). Brand/casetta e «Plan» riportano alla home (goHome).
- v61 (10/11): campi di testo (textarea, select, .f-in) sempre ≥16px, altrimenti iOS zooma da solo al focus.
- v62 (10/11): Impostazioni = voce del footer (icona cursori, al centro: Plan · Nutrition · Impostazioni · Rehab · Diary · Drills), tolto l'ingranaggio dall'header; quadranti home più bassi (112px) e colorati: Strength granata, Practice grafite, Nutrition verde, Rehab blu.
- v63 (10/11): la pagina dei Day si chiama «Workout» (non più «Training»: Aldo non leggeva il nome).
- v64 (10/11): select «Scheda di lavoro» in Impostazioni più grande (58px, 18px).
- v65 (10/11): footer flottante (sale dal bordo, arrotondato) = Nutrition · Rehab · HOME (tondo, centrale, id navPlan) · Diary · Drills; Impostazioni solo come pulsante a cursori in alto a destra nella home (gearBtn) e non più nel footer.

- v66 (10/11): home = «Planning - Workout» (titolo centrato, nome atleta grande al centro, logo Bow 56px a sinistra + filigrana body::before con mix-blend multiply). Quadranti: Practice (grigio) · Strength (granata) / Nutrition (verde) · Rehab (blu). Strength/Practice/Rehab aprono la pagina «Workout» (piano per kind); Rehab senza piano rehab → sezione Rehab (openInfo). Nutrition = piano kind:'nutrition' (default generato da defaultNutritionPlan(): 7 giorni × 5 pasti, textarea locali meal.<piano>.<giorno>.<n>; sections {type:'meal',label,text} per un piano del nutrizionista); tema verde body.nutri-green. Temi per kind in blueTheme(): rehab-blue, nutri-green, prac-grey. Impostazioni = pulsante #gearBtn sotto i quadranti. Footer più basso (54px, bottom 6px) con etichetta «Workout» sotto il tasto Home (#navPlan).
- v67 (10/11): aggiornamenti più rapidi su iPhone: l'app controlla sw.js a ogni ritorno in primo piano e ogni 5 min (register updateViaCache none); Impostazioni → «Cerca aggiornamenti» svuota cache e SW e ricarica. APP_BUILD in app.js = numero versione mostrato (tenerlo uguale a VERSION in sw.js). GitHub Pages impiega 1-3 min a pubblicare.
- v68 (10/11): titolo pagina (#secRow: «Planning - Workout» / «Workout» + nome scheda) FUORI dall'header, sul grigio sotto l'header; nome atleta 24px centrato, logo Bow a destra; footer più basso (bottom ≈ safe*.3+2px), più grande (68px, icone 28, label 12.5px), meno largo (left/right 22px); Impostazioni = riquadro 60px.
- v69 (10/11): Practice (body.prac-grey) = grigio con accenti arancio #f28c28 e giallo #f5c518 (bordo header, hero, blocchi, serie, tasto Home); quadrante home con filetto arancio e icona gialla.
- v70 (10/11): filetto arancio su tutti i 4 quadranti; nome atleta 28px (si riduce da solo se lungo) più in basso; footer più basso (bottom safe*.12) e stretto (left/right 30px).

- v72 (24/11): registrazione con data passata (Diary → + Allenamento → «Data e ora»): la settimana della scheda (entry.week) si calcola dalla data scelta, non da oggi (planWeek(plan, at)); le serie spuntate di oggi si azzerano solo se l'allenamento è di oggi. Eliminare = Diary → riga dello storico → ✕ Elimina (con conferma). Alternative per esercizio (casa/palestra) = item con `alts` (già supportato); contenuti da definire con Aldo.

- v73 (24/11): Viviana ha il nuovo piano `v-house` «Scheda House Nov–Dic» (PDF di Francesco Cubelli del 12/11/2026, 3 giorni G-1/G-2/G-3, 7 settimane, `start` 2026-11-12, from/until 2026-11-12→2027-01-01; esercizi `h_*`, video dei link del PDF tutti verificati con oembed). Il vecchio «Programma 6–7 settimane» ha `until` 2026-11-11 e resta consultabile dal menu Scheda. «Crunch a scelta» senza video (solo ricerca YouTube). Stretching total body = sezione note senza video.

- v76 (12/12): gruppo «U17 ecc» (`data/athletes/u17.json`, link `?atleta=u17`, in index.json): un piano Strength «Scarico post gara» (19 esercizi di mobilità/defaticamento, esercizi propri `u_*`, foto reali; respirazione e camminate senza foto). Pensato per l'uso di gruppo post gara.

- v78 (16/12): Diary → «La mia settimana» con frecce ‹ › per le settimane precedenti (fino alla prima registrazione): 7 caselle con D1…D4/Padel/Corsa/Fisio nei giorni fatti, conteggio giorni di allenamento e riquadri della settimana scelta.
