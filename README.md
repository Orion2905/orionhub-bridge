# Pagina ponte per Enable Banking

Pagina statica, senza dipendenze e senza server. Enable Banking riporta l'utente
a un indirizzo `https://`; questa pagina lo gira verso l'app con un deep link:

```text
https://orion2905.github.io/orionhub-bridge/?code=…&state=…
        └─► personalhub://banking/callback?code=…&state=…
```

In caso di rifiuto arrivano `error` e `error_description`: sono inoltrati uguali.
La pagina **non salva e non invia nulla**: legge `window.location.search`, apre
l'app e mostra un tasto «Apri Personal Hub» se il telefono non l'ha fatto da solo.
Lo `state` lo verifica l'app (monouso, 30 minuti), non la pagina.

## Da fare a mano, una volta

1. **Pubblicare** `index.html` su GitHub Pages, in un repository chiamato
   `orionhub-bridge` (utente `Orion2905`), in modo che sia raggiungibile su
   `https://orion2905.github.io/orionhub-bridge/`.
2. **Registrare quell'URL** (identico, con la barra finale) fra i *Redirect URLs*
   dell'applicazione nel **Control Panel di Enable Banking**. Senza, `POST /auth`
   viene rifiutato o la banca non riporta l'utente. L'app lo verifica con
   «Verifica credenziali» (Impostazioni → Enable Banking) e avvisa se manca.
3. Se si usa un altro indirizzo, si cambia nelle impostazioni dell'app (campo
   «URL di ritorno») **e** nel Control Panel.

Lo schema `personalhub://` è registrato nell'app (iOS: `Info.plist`; Android:
`AndroidManifest.xml`).
