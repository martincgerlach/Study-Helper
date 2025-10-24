# 📚 Study Helper

**Study Helper** er en moderne webapp designet til studerende, som vil holde styr på deres noter.  
Appen har sikker login og registrering, forbindelse til en MongoDB-database og et rent, brugervenligt interface bygget med ren HTML, CSS og JavaScript.

---

## 🚀 Funktioner

✅ Opret og log ind med sikker JWT-godkendelse  
✅ Registrering af nye brugere direkte i browseren  
✅ Opret, læs og slet dine personlige noter  
✅ Visuel feedback i toppen af appen – ingen kedelige popups  
✅ Dine data gemmes i MongoDB  
✅ Responsivt og minimalistisk design  

---

## 🛠️ Teknologier

| Område | Teknologi |
|--------|------------|
| Backend | Node.js + Express |
| Database | MongoDB + Mongoose |
| Authentication | JWT + bcrypt |
| Validering | express-validator |
| Frontend | HTML, CSS, Vanilla JS |
| Styling | Simpelt, responsivt layout |

---

## 📂 Projektstruktur

study-helper-api/
├── config/
│ └── db.js
├── middleware/
│ └── authMiddleware.js
├── models/
│ ├── Note.js
│ └── User.js
├── routes/
│ ├── study.js
│ └── userRoutes.js
├── public/
│ ├── index.html
│ ├── app.js
│ └── style.css
├── users.json
├── data.json
├── index.js
└── README.md




---

## ⚙️ Sådan kører du projektet

1. **Installer afhængigheder**
   ```bash
   npm install
npm run dev


Åbn frontend

Kør public/index.html via Live Server i VS Code

Eller åbn filen direkte i din browser

💡 Brugervejledning

Opret en ny bruger

Klik på "Opret bruger"

Indtast brugernavn, e-mail og adgangskode

Log ind

Brug din e-mail og adgangskode

Du får vist dine noter

Opret eller slet noter

Skriv titel og indhold → klik “Tilføj note”

Brug ❌-knappen for at slette

Feedback

Alle beskeder vises øverst (grøn = succes, rød = fejl, blå = info)

🌱 Mulige fremtidige forbedringer

✏️ Rediger noter direkte i appen

🌙 Dark Mode (tema-skift gemt i localStorage)

🔗 Integration med eksterne API’er (f.eks. vejrudsigter, citater)

🔔 Lokale notifikationer og påmindelser

☁️ Udgiv appen online via Render, Railway eller Vercel

👨‍💻 Skabt af

Martin Gerlach

