---
layout: post
title: "Bitcoin contro i computer quantistici: la fisica fa paura, ma la politica della blockchain di più"
date: 2026-12-07
categories: [Mercati]
tags: [bitcoin, crypto, quantum computing, blockchain, exchange, mercati\]
reading_time: "8 min"
author: Alessandro Martelli
excerpt: "Dai massimi di oltre 126.000 dollari alla scivolata sotto i 50.000: perché l'ansia da 'apocalisse quantistica' ha mandato in tilt i prezzi, quali sono i veri limiti politici di Bitcoin e come si stanno muovendo i grandi exchange."
---

C’è una regola non scritta sui mercati finanziari: quando arriva una tecnologia, prima gli investitori la comprano a leva, e poi la vendono in preda al panico al primo titolo apocalittico.

Nelle ultime settimane è toccato a **Bitcoin** fare i conti con il nuovo spauracchio della finanza globale: il **quantum computing**. Il risultato sui grafici è sotto gli occhi di tutti. Dai massimi storici sopra i **\$126.000** toccati nell'ottobre 2025, la madre di tutte le criptovalute ha bruciato oltre metà del suo valore, scivolando in area **\$45.000–$47.000** dopo l'ennesima ondata di vendite scattata a inizio dicembre.

La domanda che circola nei desk istituzionali — e nei gruppi Telegram in preda all'ansia — è sempre la stessa: *un computer quantistico può davvero "bucare" la blockchain e azzerare Bitcoin?*

La risposta breve è **no, non oggi**. Ma questo non significa che i massimalisti possano dormire sonni tranquilli: il vero tallone d'Achille di Bitcoin non è solo la fisica dei laboratori, ma la sua stessa natura decentralizzata, che lo rende incredibilmente lento e litigioso quando c'è da cambiare le regole in corsa.

## 1. Il prezzo del dubbio: perché Bitcoin sta crollando proprio adesso

Il catalizzatore dell'ultimo scivolone non è stato un attacco hacker, ma un comunicato burocratico. A inizio dicembre 2026, le agenzie di sicurezza americane (NSA e CISA) insieme a otto colossi del tech hanno invitato ad accelerare la transizione verso la **crittografia post-quantistica**. Tanto è bastato per scatenare l'effetto domino: algoritmi di trading in automatico, titoli catastrofisti e liquidazioni a catena che hanno spinto Bitcoin sui minimi a due anni.

Il punto è che il mercato sta prezzando un **rischio ingegneristico di lungo periodo** come se fosse una rapina in corso stamattina. E quando la leva finanziaria è alta e la convinzione è bassa, la narrazione conta più della matematica. Anche perché per un asset che si vende al mondo come "oro digitale" e riserva di valore eterna, il solo dubbio che la sua cassaforte abbia una data di scadenza è un danno d'immagine che i grafici puniscono subito.

## 2. Come si "buca" davvero la blockchain (spoiler: non con il mining)

Per capire cosa rischia davvero Bitcoin — al di là della propaganda di chi lo dà per morto ogni sei mesi e di chi lo dipinge come invincibile — bisogna guardare i due pilastri crittografici su cui si regge:

1. **L'hashing (SHA-256):** è il motore del mining, il meccanismo che sigilla i blocchi. Qui il quantum computing fa molta meno paura di quanto si racconti. L'algoritmo quantistico di riferimento (quello di *Grover*) costringe la rete ad alzare l'asticella della difficoltà, ma **non rompe la catena** né rende obsoleto il mining da un giorno all'altro.

2. **Le firme digitali (ECDSA e Schnorr):** è qui che si nasconde il vero nervo scoperto. Ogni wallet ha una chiave privata (segreta) e una chiave pubblica. Con i computer classici, risalire dalla chiave pubblica a quella privata richiede tempi paragonabili all'età dell'universo. Con un computer quantistico abbastanza potente e l'algoritmo giusto, il calcolo diventa fattibile.

In parole povere: un computer quantistico non "distrugge" Bitcoin, ma potrebbe **falsificare la firma digitale** dei wallet la cui chiave pubblica è già visibile sulla blockchain, svuotandoli.

### Quanto siamo vicini al baratro? (E il dilemma delle monete "fantasma")

Secondo le stime più recenti dei laboratori di ricerca, per violare la crittografia a curve ellittiche di Bitcoin servirebbero tra i **1.200 e i 1.450 qubit logici**. I migliori sistemi operativi nel 2026 viaggiano intorno al centinaio di qubit logici. Il divario tecnologico si misura ancora in anni, non in settimane.

Ma c'è un problema strutturale che la community crypto preferisce spesso minimizzare: si stima che tra i **6 e i 7 milioni di Bitcoin** (circa il 30% dell'intera offerta, inclusi i vecchi indirizzi dell'era Satoshi e quelli riutilizzati più volte) abbiano già la chiave pubblica esposta on-chain.

Mentre una banca può aggiornare i propri server dall'alto in una notte, Bitcoin non ha un amministratore delegato. Se i proprietari di quei milioni di coin "dormienti" hanno perso le chiavi o sono scomparsi, nessuno può spostare quei fondi al sicuro. E se un domani la rete decidesse di "congelare" i vecchi wallet per evitare che vengano saccheggiati da un computer quantistico, violerebbe il suo stesso dogma fondativo: l'immutabilità assoluta della proprietà. Un vicolo cieco filosofico prima ancora che tecnico.

## 3. Cosa stanno facendo gli exchange, le balene e gli sviluppatori

Mentre il retail vende sui minimi e i puristi discutono nei forum, chi muove i miliardi si muove con pragmatismo:

* **La mossa di Binance:** proprio in questi giorni, il più grande exchange al mondo ha spostato oltre **15,8 miliardi di dollari** in Bitcoin verso nuovi indirizzi SegWit (`bc1q`). Perché? Perché in questo formato la chiave pubblica resta nascosta dietro un *hash* (un'impronta digitale) fino al momento esatto in cui i fondi vengono spesi. Fino ad allora, un eventuale attaccante quantistico non ha nemmeno il bersaglio su cui puntare — fermo restando che l'utente continua a fidarsi di un intermediario centralizzato, ironia della sorte per una tecnologia nata per eliminarli.

* **Il risveglio delle "balene" dormienti:** nella prima settimana di dicembre quasi **39.000 BTC** fermi da oltre sette anni (alcuni intatti da quindici) si sono improvvisamente mossi on-chain. Il mercato ha temuto un gigantesco scarico sui listini, ma i dati raccontano altro: un trasferimento dai vecchi indirizzi vulnerabili a strutture moderne più protette. Non stavano vendendo; stavano cambiando serratura.

* **L'aggiornamento del protocollo e l'infrastruttura:** gli sviluppatori di Bitcoin hanno già sul tavolo proposte per introdurre indirizzi resistenti al quantum computing. Il problema, come sempre nel mondo open-source decentralizzato, sono i tempi: tra dibattiti infiniti, paura di spaccare la rete con un *hard fork* e conservatorismo estremo, implementare una modifica radicale richiede anni di consenso politico. Nel frattempo, operatori istituzionali come *Fireblocks* si stanno attrezzando con soluzioni di custodia off-chain per non dover dipendere dai tempi biblici del protocollo.

## Il quadro d'insieme

Il quantum computing non è una bufala, ma non è domani. È una **sfida ingegneristica in corso di mappatura**, esattamente come lo è per le banche tradizionali, i sistemi di pagamento e le reti governative — che infatti si sono date il **2029–2030** come orizzonte per completare la propria migrazione crittografica.

Per l'investitore, la distinzione resta netta: **il rischio tecnologico è di medio periodo, il rischio di volatilità è immediato**. Confondere i due piani — o innamorarsi ciecamente della narrativa di turno, al rialzo o al ribasso — è il modo più rapido per regalare soldi.

*Le analisi pubblicate su questo sito sono a scopo informativo e non costituiscono consulenza finanziaria. Per una valutazione del tuo portafoglio alla luce delle tendenze descritte, puoi richiedere una [analisi indipendente](/servizi/).*
