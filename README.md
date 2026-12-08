# SofiScreen — configurazione di emergenza

`config.json` è letto dal display SofiScreen quando il suo server non risponde: contiene gli indirizzi a cui provare
a collegarsi, **firmati con ed25519** (il display ha la chiave pubblica e scarta tutto ciò che non è firmato).
Generato da `tools/bootstrap_publish.py` del progetto: non modificarlo a mano (la firma non sarebbe più valida).
