# rc-releases

Rilasci delle app di rc: app desktop (macOS, Windows, Linux), Android e iPhone.

Questo repo contiene solo i binari e i manifest firmati. Il codice è in un repo privato.

- Ogni rilascio ha un tag `desktop-vX.Y.Z`, `android-vX.Y.Z` oppure `ios-vX.Y.Z`, con i binari allegati.
- `desktop/latest.json`, `android/latest.json` e `ios/latest.json` descrivono l'ultima versione di ogni app. Accanto a ognuno c'è la firma ed25519 (`latest.json.sig`), che le app verificano prima di installare.

I file li scrivono i workflow di rilascio: non vanno modificati a mano.
