# Canali TV italiani gratuiti

Playlist M3U con i canali televisivi **italiani gratuiti**, nazionali e locali, pronta per VLC e per i principali lettori IPTV.

> [!IMPORTANT]
> 📅 **Ultimo aggiornamento della playlist: dicembre 2026**

Indirizzo della lista (da incollare nel lettore):

```
https://raw.githubusercontent.com/MarGraz/canali-tv/refs/heads/main/iptvitaplus.m3u
```

## Cosa contiene

Solo canali italiani **gratuiti**, nazionali e regionali/locali, con i flussi pubblicati dalle emittenti stesse o da servizi pubblici gratuiti. Oltre ai canali in chiaro ci sono anche i canali gratuiti con pubblicità (come quelli di Pluto TV), le radio con immagini ("radio visual") e le versioni per gli italiani all'estero (gruppo "Estero"). Non ci sono canali a pagamento, pay-TV o con protezione DRM.

L'elenco completo dei canali, diviso per gruppo, è nella pagina [Elenco dei canali](CANALI.md).

Gli indirizzi dei flussi cambiano spesso, se un canale non parte, può darsi che sia stato spostato dall'emittente. In questo caso potete [segnalare un problema](#segnalare-un-problema). 

## Guida rapida

### Se ti trovi all'estero

Molte emittenti italiane limitano la visione agli indirizzi IP italiani. Fuori dall'Italia alcuni canali non partiranno, a meno di usare una **VPN che esce con IP italiano**.

### Con VLC (computer, Android, iOS)

1. Apri VLC e scegli **Media --> Apri flusso di rete** (`Ctrl+N`);
2. Incolla l'indirizzo della lista qui sopra e premi **Riproduci**;
3. Apri la lista di riproduzione (`Ctrl+L`) e scegli il canale.

Guida ufficiale: [Open Media](https://wiki.videolan.org/Documentation:Open_Media) e [Playlist](https://wiki.videolan.org/Documentation:Playlist).

### Su Android TV con TVirl

[TVirl](https://play.google.com/store/apps/details?id=by.stari4ek.tvirl) è un'app gratuita che porta i canali di una playlist M3U nella sezione "Canali dal vivo" di Android TV, come se fossero canali normali del televisore, consultabili da telecomando. TVirl non fornisce canali, ma è solo l'app che consente di aggiungere una playlist come questa.

1. Installa TVirl dal Play Store del televisore;
2. Avvia l'app e, quando chiede la sorgente, scegli **Playlist URL**;
3. Incolla l'indirizzo della lista qui sopra e conferma;
4. Al termine, i canali compaiono in "Canali dal vivo" (Live Channels) e nella guida TV.

> 📝 Nota: con la **versione gratuita** di TVirl l'aggiornamento della guida elettronica dei programmi (EPG) va fatto **a mano ogni 15 giorni circa**, ricaricando la playlist. Questo non influenza il corretto funzionamento di questa playlist.

Le voci del menu possono cambiare a seconda della versione dell'app e del televisore.

**Con altri lettori/app** basta cercare la voce "apri URL" / "aggiungi playlist da URL" e incollare lo stesso indirizzo.

## Segnalare un problema

Se un canale non funziona, [apri una segnalazione (issue) con il modello **Problema canale**](https://github.com/MarGraz/canali-tv/issues/new?template=problema-canale.md), si apre un modulo da compilare, serve un account GitHub gratuito. Indica canale, lettore usato e se sei in Italia o all'estero.

La lista viene aggiornata quando è possibile e **senza alcuna garanzia di tempi** (non voglio che diventi un lavoro 😉). Le [richieste di nuovi canali](https://github.com/MarGraz/canali-tv/issues/new?template=richiesta-canale.md) sono accettate solo se il canale è italiano, in chiaro e ha un flusso ufficiale pubblico. Ovviamente non è garantito che venga aggiunto.

## Crediti

Questa lista è un fork di [wpisa24/canali-tv](https://github.com/wpisa24), che a sua volta derivava da [Tundrak/IPTV-Italia](https://github.com/Tundrak/IPTV-Italia). Grazie a entrambi per il lavoro di base, purtroppo i due repository non sono più aggiornati, e per questo la lista ho deciso di aggiornarla qui.

## Licenza

Questo repository è **pubblico** e la lista è libera, puoi usarla, copiarla, modificarla e ricondividerla **gratuitamente**, citando la fonte (questo repository e i crediti qui sopra). Le versioni modificate devono essere condivise con la stessa licenza e **non possono essere vendute né usate a scopo commerciale**.

Licenza: [Creative Commons Attribuzione - Non commerciale - Condividi allo stesso modo 4.0 (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.it). Testo completo nel file [LICENSE](LICENSE).

## Disclaimer

- Questo repository contiene **soltanto un elenco di indirizzi (link)** a flussi già pubblicamente accessibili. **Non ospita, non trasmette e non ritrasmette alcun contenuto audiovisivo** e non ha alcun rapporto con le emittenti citate.
- I marchi, i nomi e i loghi dei canali appartengono ai rispettivi proprietari.
- I flussi sono pensati per la visione **in Italia**, nei limiti delle condizioni stabilite dalle emittenti. Chi li usa da un altro Paese, anche tramite VPN, è responsabile del rispetto delle regole delle emittenti e delle leggi vigenti.
- Non viene garantita la disponibilità, la qualità o la continuità dei flussi, né l'aggiornamento della lista. Il file è fornito **"così com'è"**, senza garanzie di alcun tipo, e l'uso è a proprio rischio.
- Su richiesta dei titolari dei diritti, i link in questione verranno rimossi: [apri una segnalazione](https://github.com/MarGraz/canali-tv/issues/new/choose).
