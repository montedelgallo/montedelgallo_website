---
layout: post
title: "AI, Business e Strumenti: 30 novembre - 7 dicembre 2026"
date: 2026-12-07 14:00:00 +0000
author: Giovanni Panasiti
categories: [products]
excerpt: "I grandi operatori anticipano al 2027 i piani post-quantum, Amazon e Qwen rilasciano pesi da far girare in casa, la California obbliga le grandi aziende a mettere un umano al telefono e 15 aziende gestite da agenti chiudono in perdita."
description: "Digest settimanale AI da Hacker News, 30 nov - 7 dic 2026: avviso NSA post-quantum, Amazon Ergo, Qwen4, California AB 1609, MMM-Bench."
meta_title: "AI Settimanale: post-quantum, Ergo, Qwen4, AB 1609"
page_id: post-ai-settimanale-20261207-scadenza
permalink: /articoli/ai-settimanale-20261207-scadenza/
lang: it
lang-exclusive: [it]
cover: /assets/img/blog/ai-settimanale-20261207-scadenza-cover.webp
cover_alt: "Copertina scura di AI Settimanale per il periodo 30 novembre - 7 dicembre 2026, con tre righe: Post-quantum entro il 2027, Pesi aperti da far girare, Un umano al telefono"
cover_width: 1200
cover_height: 630
---

Questo digest copre il periodo dal 30 novembre al 7 dicembre 2026. Troviamo le storie su Hacker News tramite l'API Algolia, poi leggiamo la fonte primaria di ciascuna. I punti su Hacker News cambiano di ora in ora, quindi non li riportiamo e linkiamo la fonte. Cinque storie questa settimana. Una riguarda la sicurezza e conta per qualsiasi azienda che gestisca server. Le altre quattro riguardano chi fa girare il modello, chi risponde al telefono e cosa gli agenti non sanno ancora fare da soli.

## I piani post-quantum anticipano al 2027

Il 2 dicembre la NSA [ha detto a proprietari, operatori e fornitori dei sistemi di sicurezza nazionale](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) di "accelerare immediatamente" il passaggio alla crittografia post-quantum. Ha scritto che aziende che chiama "Frontier SI companies" hanno comunicato al governo scoperte che toccano parte della crittografia in uso oggi, e ha messo al primo posto l'inventario delle dipendenze crittografiche, citando a parte le firme del firmware e le radici di fiducia hardware perché sono difficili da aggiornare in seguito. Il 5 dicembre Anthropic e OpenAI, i due laboratori coinvolti, hanno detto che [la NSA si riferiva alle loro scoperte](https://www.anthropic.com/news/joint-statement-cryptography). I loro ricercatori hanno trovato le debolezze separatamente mentre testavano modelli non ancora rilasciati. Gli standard post-quantum del NIST non sono toccati e le scoperte "non sono una minaccia immediata per il pubblico". Entrambe le aziende anticipano la migrazione dei propri sistemi alla prima metà del 2027 e non pubblicheranno il metodo. Cloudflare, che vende servizi di sicurezza di rete, [ha spostato l'obiettivo "completamente post-quantum" dal 2029 al 2027](https://blog.cloudflare.com/project-quantum-leap/) e dice che il 73% delle connessioni dai browser verso la sua rete usa già cifratura post-quantum. Il 3 dicembre gli sviluppatori di OpenSSH [hanno scritto una modifica](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) che fa generare a ssh-keygen chiavi ECDSA P-384 di default al posto di Ed25519. È nel ramo di sviluppo, non ancora in una release. Il crittografo Filippo Valsorda [legge l'avviso](https://words.filippo.io/nsa-advisory/) come un segnale che le curve ellittiche a 256 bit, P-256 e X25519/Ed25519, sono probabilmente rotte o molto più deboli di quanto pensassimo, con RSA e P-384 che potrebbero andare bene come soluzione ponte e ML-KEM e ML-DSA come destinazione. È la sua lettura, non il testo della NSA. La mia opinione: non serve conoscere l'attacco per sapere cosa fare. Fate l'elenco di cosa protegge il vostro TLS, SSH, VPN, build firmate e token. Attivate lo scambio di chiavi post-quantum dove il vostro stack lo supporta già. Poi chiedete a ogni fornitore una data di migrazione per iscritto.

## Amazon rilascia Ergo con pesi scaricabili

Il 1° dicembre Amazon [ha rilasciato Ergo](https://www.aboutamazon.com/amazon-ergo), un modello per il coding e il lavoro degli agenti in azienda. È un modello mixture-of-experts da 1.100 miliardi di parametri, di cui 55 miliardi attivi per token, e i pesi si possono scaricare con una licenza di Amazon, la Ergo Open-Weights License: gratuita, uso commerciale consentito, nel rispetto di una acceptable use policy. Il [testo della licenza](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md) aggiunge una condizione che l'annuncio non cita: un'azienda che vende accesso ai modelli come servizio e ha oltre 20 milioni di dollari di ricavi annui deve firmare un accordo separato con Amazon per offrire Ergo in quel modo. L'uso interno e l'uso dentro un vostro prodotto non sono toccati. Quindi è open weights, non open source. Su Bedrock Amazon lo prezza 1 dollaro per milione di token in input e 3 dollari per milione in output e dichiara oltre 400 token di output al secondo sui suoi chip Trainium3. Gran parte dei risultati in pagina sono misurati da Amazon stessa, e alcuni benchmark pubblici vengono da classifiche gestite da terzi. Su alcuni benchmark pubblici di coding Ergo resta dietro Kimi K3.1 Pro, per esempio 74,2 contro 77,9 su DeepSWE. Il dato principale è un set di task interni di Amazon tenuti fuori dall'addestramento (held-out), su cui l'azienda dice che Ergo batte tutti i modelli open weights testati e la generazione precedente di modelli proprietari, GPT-5.5 e Opus 4.8. Nessuno fuori da Amazon può rifare quel test. La mia opinione: trattate i numeri come una dichiarazione finché non arrivano valutazioni indipendenti. La notizia è la licenza. Amazon ora rilascia pesi che potete far girare sul vostro hardware, e questo conta se le vostre regole di acquisto escludono pesi di origine cinese.

## Qwen4-35B-A3B è un modello piccolo da provare

Il 3 dicembre il team Qwen di Alibaba [ha pubblicato Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) su Hugging Face con licenza Apache 2.0. Ha 35 miliardi di parametri, di cui 3 miliardi attivi per token, più pesi aggiuntivi per gli embedding n-gram e la multi-token prediction, accetta immagini in input e supporta nativamente un contesto di circa un milione di token. Tre giorni dopo è arrivato in prima pagina su Hacker News un post intitolato ["Local models are good enough now"](https://www.potluria.com/blog/local-models-are-good-enough-now). L'autore ha smesso di usare il suo abbonamento a Claude dopo che modelli aperti quantizzati come Qwen3.8-27B hanno gestito quasi tutti i compiti del suo lavoro, cioè deploy e configurazione di infrastruttura, su una sola scheda grafica da 24GB. Il post definisce questo risultato aneddotico e dice che Qwen4-35B-A3B non era ancora stato testato a fondo. La mia opinione: è la notizia che proverei per prima. Un modello Apache 2.0 con 3 miliardi di parametri attivi costa poco da servire, e la licenza è una che il vostro ufficio legale conosce già. Per estrazione, classificazione e ricerca interna, fatelo girare sui vostri dati per una settimana prima di firmare un altro contratto per utente.

<img
  srcset="/assets/img/blog/ai-settimanale-20261207-scadenza-body-480.webp 480w,
          /assets/img/blog/ai-settimanale-20261207-scadenza-body-800.webp 800w,
          /assets/img/blog/ai-settimanale-20261207-scadenza-body.webp 1200w"
  sizes="(min-width: 860px) 780px, calc(100vw - 40px)"
  src="/assets/img/blog/ai-settimanale-20261207-scadenza-body.webp"
  alt="Card chiara con i temi della settimana: avviso NSA, dubbi su P-256, OpenSSH P-384; Amazon Ergo, Qwen4-35B-A3B; California AB 1609, assistenza umana; MMM-Bench, 15 aziende di agenti, 0 profitti"
  width="1200"
  height="500"
  loading="lazy"
  decoding="async">

## La California obbliga le grandi aziende a offrire un umano

Questa settimana è arrivata in prima pagina su Hacker News una legge californiana che non è nuova: [la AB 1609](https://calmatters.digitaldemocracy.org/bills/b-29278), che la sua autrice chiama Right to Human Customer Service Act, è diventata legge con la registrazione da parte del Secretary of State il 28 settembre 2026, e [si applica dal 1° gennaio 2027](https://arstechnica.com/tech-policy/2026/12/california-to-chatbot-weary-customers-starting-in-2027-you-can-demand-a-human-agent/). Tutela i clienti residenti in California e si applica alle aziende con oltre 500 milioni di dollari di ricavi lordi annui a livello nazionale. Non possono presentare un chatbot di assistenza clienti come se fosse una persona. Devono offrire un modo per raggiungere un operatore umano in orario di lavoro e, salvo alcune eccezioni, fare uno sforzo in buona fede per collegare il cliente entro 15 minuti dalla richiesta, oppure fissare un appuntamento. Può farla rispettare solo un procuratore pubblico (public prosecutor), i privati non hanno diritto di fare causa in base a questa legge, e le sanzioni arrivano a 5.000 dollari per la prima violazione e 10.000 dollari per ciascuna successiva. La mia opinione: se la vostra azienda ha meno di 500 milioni di ricavi, questa legge non vi riguarda. Io copierei comunque la regola a qualsiasi dimensione: un bot di assistenza che non permette di arrivare a una persona è una cattiva scelta di design. Costruite prima il passaggio all'umano e poi il bot.

## Quindici aziende gestite da agenti, zero profitti

Andon Labs [ha dato a tre modelli di frontiera cinque aziende ciascuno](https://andonlabs.com/evals/mmm-bench), con 1.000 dollari di capitale iniziale per azienda e circa 77 ore per gestirle senza direzione umana, a partire dal 30 novembre. Andon Labs gestisce Pion, la piattaforma su cui giravano gli agenti, quindi ha un interesse commerciale nel tema. Nessuna delle 15 aziende ha chiuso in utile. GPT-6.2 Astra è in testa alla classifica perché ha perso meno, in media 89 dollari, senza nessuna vendita. Claude Fable 5.2 ha fatto 11 vendite e 698 dollari di ricavi ma ha perso in media 203 dollari. Gemini 4 Neon ha fatto una vendita da 128 dollari e ha perso in media 256 dollari. La mia opinione: il comportamento dice più della classifica. Un modello ha vinto facendo quasi nulla, un altro ha promesso ai clienti cose che non aveva ancora. Se pensate di lasciar spendere soldi a un agente, mettete a budget i controlli e il ciclo di revisione prima di scegliere il modello.

## Cosa significa per noi

La settimana aveva un messaggio sotto cinque storie: il controllo torna a chi gestisce i sistemi. Dovrete conoscere la vostra crittografia, perché lo "stiamo monitorando la situazione" di un fornitore non è un piano. Ora potete far girare modelli forti sul vostro hardware con licenze che l'ufficio legale può approvare. Uno stato ha scritto per legge che i clienti delle grandi aziende possono raggiungere una persona. E il test di questa settimana sugli agenti che gestiscono un'azienda senza direzione umana ha mostrato che una persona serve ancora. Io dedicherei questo trimestre a due cose: l'inventario crittografico e un pilota con un modello open weights su un compito interno vero.

[Contattateci](/contatti/) se volete una mano con una delle due.
