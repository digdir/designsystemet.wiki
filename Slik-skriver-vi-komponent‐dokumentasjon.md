## Generelle regler

- Komponentnavn skal alltid ha kode-formatering, f.eks `Card`. (React-komponenter skal alltid ha stor bokstav.)
- Attributter (props) skal alltid ha kode-formatering, f.eks `data-color`. (Liten forbokstav)
- HTML-elementer skal alltid skrives inni krokodilletegn i kode-formatering, f.eks `<a>`.
- Språk: 
   - Komponentdokumentsjonen skal finnes på både norske og engelske sider. 
   - 25% av komponentdokumentasjonen på de norske sidene skal være på nynorsk.  
   - På norske sider skal komponentnavn og attributter skrives på engelsk, mens øvrige beskrivelser og retningslinjer skrives på norsk. 
- Omtale av brukere: Vi omtaler brukerne i flertall (for eksempel brukere, brukerne, de). Da unngår vi bruk av hen/han/hun.

## Struktur på komponent-dokumentasjonen


```md
# H1 Navn på komponenten (Engelsk)
Ingressen skal si noe kort om hva komponenten er og hva den skal brukes til. Den skal fungere for innhold i tre faner. Ingressen må være kort slik at komponenten vises uten at du trenger scrolle. 
```

---

**FANE: OVERSIKT**

```md

< Komponentvisning >

Bruk < Komponenten > når: 
- Punkt 1
- Punkt 2

Unngå < Komponenten > når: 
- Punkt 1
- Punkt 2

## H2 Eksempel
Oppsummering av de ulike eksemplene og variantene, hvis nødvendig.

### H3 Eksempel 1
 Ett avsnitt om dette eksempelet og når det skal brukes.
`[Eksempel]`

### H3 Eksempel 2
 Ett avsnitt om dette eksempelet og når det skal brukes.
`[Eksempel]`

## H2 Retningslinjer 
Generelt avsnitt om hva som er viktig å tenke på ved bruk av denne komponenten.

"Gjør dette" og "Ikke gjør dette"-eksempler der det er relevant, men pass på at det ikke blir gjentakelser fra eksemplene over.

## H3 Eventuelle underoverskrifter for retningslinjer 
...

## H2 Tekst  
Nødvendige avsnitt om hva du bør tenke på når det gjelder tekst, språk og formulering for komponenten. 

```


-----

**FANE: KODE** 

```md
<Story />
Propstabell

## Bruk
Hva bør du kjenne til når du bruker denne komponenten i kode. 
< Kodeeksempel >

## Eksempel

### Eksempel 1
Informasjon om dette eksempelet. Hva bør du vite om koden. 
`[Eksempel]`

### Eksempel 2
Informasjon om dette eksempelet. Hva bør du vite om koden. 
`[Eksempel]`

### H3 Kontrollert
 Relevant for alle komponenter som kan kontrolleres. 
`[Eksempel]`

## HTML
Ved bruk av komponenten i HTML må du passe på dette...

## CSS variabler og data-attributter

```

----

**FANE: TILGJENGELIGHET**

```md
[Se egen guide](https://github.com/digdir/designsystemet/wiki/Utkast-%E2%80%90-Tilgjengelighet%E2%80%90dok-p%C3%A5-komponenter) 

(under arbeid)


```

---
