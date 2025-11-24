Mal for tilgjengelighetsdokumentasjon (med WCAG-referanser)
## 1. Sammendrag
Kort beskrivelse av hvorfor tilgjengelighet er viktig for denne komponenten og hva utvikleren må huske.

Eksempel: «Denne komponenten må være fullt tilgjengelig med tastatur og gi skjermleserstøtte for alle interaktive elementer.»


## 2. Roller og semantikk

Nødvendige HTML-elementer: (f.eks. bruk <button> for klikkbare handlinger)
ARIA-roller: (f.eks. role="dialog", role="listbox")
Landemerkeområder: (hvis relevant)
WCAG-referanse: 4.1.2 Navn, rolle, verdi


## 3. Tastaturnavigasjon

Støttede taster: (f.eks. Tab, Enter, Space, Escape)
Fokusoppførsel: (f.eks. «Fokus flyttes til første interaktive element når komponenten åpnes»)
Fokusfelle: (Ja/Nei, hvis relevant)
WCAG-referanse: 2.1.1 Tastatur, 2.4.3 Fokusrekkefølge


## 4. Skjermleserstøtte

Nødvendige ARIA-attributter: (f.eks. aria-label, aria-expanded, aria-describedby)
Annonseringer: (f.eks. «Skjermleser skal annonsere statusendringer som åpen/lukket»)
WCAG-referanse: 4.1.2 Navn, rolle, verdi


## 5. Farge og kontrast

Minimum kontrastforhold: WCAG 2.1 AA (4,5:1 for tekst)
Tilgjengelige fargetokens: (list CSS-variabler eller tokens)
WCAG-referanse: 1.4.3 Kontrast (minimum)


## 6. Tilstand og fokusstyring

Tilstander: (f.eks. aria-selected, aria-disabled)
Fokusmarkering: (Sørg for synlig fokusindikator)
WCAG-referanse: 2.4.7 Fokus synlig


## 7. Responsiv og zoom-oppførsel
Komponenten skal være funksjonell og lesbar ved:

Tekstforstørrelse opp til 200 % (SC 1.4.4)
Zoom opp til 400 % (SC 1.4.10)
Endring av skjermorientering
Små skjermer
Eksempel: «Komponenten skal være lesbar og funksjonell ved 400 % zoom og når tekst er forstørret til 200 %.»
WCAG-referanser:
1.4.4 Endre tekststørrelse
1.4.10 Omflytting


## 8. Mobil inndata

Spesifiser type virtuelt tastatur for skjemafelt:

Eksempel: input type="email" gir e-posttastatur på mobil.
WCAG-referanse: 2.5.1 Pekegester (indirekte relevant for berøringsinteraksjoner)


## 9. Anmerkninger

Beskriv designintensjon som ikke er synlig i UI:

Eksempel: «Skjermleser skal annonsere ‘Dialog åpnet’ når modal vises.»
Eksempel: «Fokus skal returnere til utløserknappen når modal lukkes.»


## 10. Vanlige fallgruver

Eksempel: «Ikke fjern fokusmarkering uten å tilby et alternativ.»
Eksempel: «Unngå å bruke div for interaktive elementer.»


## 11. Test-sjekkliste

Kan komponenten navigeres med kun tastatur?
Oppfyller den kontrastkravene?
Er ARIA-attributtene til stede og gyldige?
Annonserer skjermleser riktig?
Fungerer den ved zoom og orienteringsendring?


## 12. Revisjonsnotater (valgfritt)

Vanlige problemer funnet i revisjoner:

Eksempel: Manglende aria-label på ikonknapper.
Eksempel: Fokus fanges ikke i modal.


## 13. Ressurser

WCAG 2.1 Retningslinjer
ARIA Authoring Practices