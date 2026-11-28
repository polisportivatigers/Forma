# Forma

App personale di allenamento e alimentazione, installabile sul telefono (PWA) e utilizzabile offline.

- **Allenamento**: schede per casa (manubri e tappetino) e palestra, timer guidato con suoni, voce e vibrazione, diario e suggerimenti per aumentare i carichi.
- **Alimentazione**: calorie e macro calcolati sul profilo, menu settimanale, diario dei pasti e lista della spesa per reparto.
- **Progressi**: peso, misure, forza per esercizio e foto prima/dopo.

Tutti i dati restano sul dispositivo (localStorage, foto in IndexedDB): nessun account e nessun server. Dal Profilo si può scaricare e ripristinare un backup.

File: `index.html` (pagina e stile), `app.js` (logica), `data.js` (esercizi, schede, alimenti, pasti), `sw.js` (uso offline).
