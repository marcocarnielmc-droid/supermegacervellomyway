# Registro Stimoli

Catalogo degli stimoli usati nei gruppi espressivi (musica, scrittura, lettura, poesia, cinema, fumetto, giochi cognitivi). Per ogni stimolo: a cosa è servito, le emozioni scaturite o indagate, com'è andata, come migliorarlo, in che gruppo è stato usato, link e materiali.

È un sito statico: due file, nessun server, nessun account.

- `index.html`: l'applicazione
- `dati.json`: gli stimoli

## Metterlo online con GitHub Pages

1. Su github.com crea un repository **pubblico** (New repository).
2. Nel repository: **Add file → Upload files**, trascina `index.html`, `dati.json` e `README.md`, poi **Commit changes**.
3. **Settings → Pages**: in *Source* scegli **Deploy from a branch**, ramo `main`, cartella `/ (root)`, **Save**.
4. Dopo un paio di minuti il sito è su `https://TUO-NOME.github.io/NOME-REPOSITORY/`.

## Come funzionano i dati

- Chi apre il sito vede gli stimoli di `dati.json`.
- Chiunque può inserire, modificare o eliminare stimoli: le modifiche restano **solo nel suo browser**.
- **Esporta dati** scarica un `dati.json` con tutto ciò che si vede in quel momento.
- **Importa dati** carica un `dati.json` (per esempio quello di un collega).
- **Torna ai dati del sito** cancella le modifiche locali.

Per pubblicare le modifiche per tutti: **Esporta dati**, poi nel repository **Add file → Upload files** con il nuovo `dati.json` (stesso nome, sostituisce il vecchio). Infine, sul sito, **Torna ai dati del sito**.

Immagini e allegati: in questa versione si inseriscono come link.

## Riservatezza

Niente nomi né iniziali dei pazienti, niente dettagli che rendano riconoscibile una persona. Un repository pubblico è leggibile da chiunque e conserva nella cronologia anche ciò che viene cancellato.

## Uso in locale

Con un doppio clic su `index.html` il browser non carica `dati.json`. Usa un piccolo server: `python3 -m http.server` nella cartella, poi apri `http://localhost:8000`.
