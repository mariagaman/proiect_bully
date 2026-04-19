# STOP Bullying - Site educational

Frontend-ul unui site web dedicat combaterii bullying-ului si a hartuirii
online, realizat ca proiect pentru cursul **Tehnici pentru procesarea
limbajului natural si analiza retelelor sociale**.


## Pagini

- `index.html` - Acasa (hero, misiune, statistici animate, public tinta, CTA)
- `despre.html` - Despre bullying (definitie, tipuri, semne, FAQ)
- `resurse.html` - Resurse (ghiduri, articole, video)
- `ajutor.html` - Cere ajutor (linii telefonice, formular anonim)
- `contact.html` - Contact (date contact, formular)

## Tehnologii

- HTML5 semantic
- CSS3 (custom properties, grid/flex, animatii, design responsive)
- JavaScript vanilla (navigare mobila, FAQ accordion, animatie numere,
  reveal pe scroll, simulare submit formulare)
- Google Fonts (Inter, Poppins)

**Fara build step.** Site-ul este 100% static.

## Structura proiectului

```
proiect_bully/
├── index.html
├── despre.html
├── resurse.html
├── ajutor.html
├── contact.html
├── assets/
│   ├── css/
│   │   ├── base.css           # variabile, navbar, footer, butoane, sectiuni
│   │   ├── components.css     # carduri, formulare, hotline-uri, banner agent, CTA
│   │   └── pages/
│   │       ├── home.css       # specific Acasa (hero, statistici)
│   │       ├── despre.css     # specific Despre bullying (FAQ)
│   │       └── resurse.css    # specific Resurse (lista resurse, tag-uri)
│   ├── images/
│   │   └── bullying.png
│   └── js/
│       └── main.js
└── README.md
```

