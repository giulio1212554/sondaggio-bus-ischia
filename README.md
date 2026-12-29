# Sondaggio Bus Ischia

Sondaggio anonimo mobile-first per capire se serve un'app di tracciamento bus in tempo reale sull'isola di Ischia.

## Stack
- HTML + CSS + JavaScript vanilla
- Google Apps Script → Google Sheet
- Deploy su Vercel

## Setup Google Sheet

1. Crea un nuovo Google Sheet
2. Vai su **Estensioni → Apps Script**
3. Incolla il codice `Code.gs` (vedi sotto)
4. Salva e pubblica come **App web**:
   - Esegui come: **Me**
   - Chi ha accesso: **Chiunque**
5. Copia l'URL generato e incollalo in `index.html` al posto di `INCOLLA_QUI_URL`

## Code.gs (Google Apps Script)

```javascript
function doPost(e) {
  try {
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    const data = JSON.parse(e.postData.contents);

    // Se il foglio è vuoto, crea le intestazioni
    if (sheet.getLastRow() === 0) {
      sheet.appendRow([
        "Data e ora",
        "1. Residente/Turista",
        "2. Comune",
        "3. Frequenza bus",
        "4. Problema più grande",
        "5. Perso bus / attesa >20min",
        "6. Userebbe app",
        "7. Funzionalità desiderate",
        "8. Età"
      ]);
    }

    sheet.appendRow([
      data.timestamp || new Date().toISOString(),
      data.q1 || "",
      data.q2 || "",
      data.q3 || "",
      data.q4 || "",
      data.q5 || "",
      data.q6 || "",
      data.q7 || "",
      data.q8 || ""
    ]);

    return ContentService
      .createTextOutput(JSON.stringify({ status: "ok" }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService
      .createTextOutput(JSON.stringify({ status: "error", message: err.toString() }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}

function doGet(e) {
  return ContentService
    .createTextOutput("Sondaggio Bus Ischia – endpoint attivo")
    .setMimeType(ContentService.MimeType.TEXT);
}
```

## Deploy

Il sito è già collegato a Vercel. Ogni push su `main` aggiorna il deploy.
