# 38 Glueing: aplicator de adeziv

> Model CAD 3D la mărime reală, după un exemplu din cartea Festo *99 examples of pneumatic applications*. Desenele din carte nu sunt incluse; geometria și dimensiunile sunt refăcute de la zero, iar componentele cumpărate sunt simplificate, nu modele Festo oficiale.
>
> Este un concept. Nu a fost construit sau certificat. O persoană calificată trebuie să verifice proiectul înainte de orice utilizare.

![Cadru din simulare](images/overview.png)

Paleta se oprește sub aplicator. Cilindrul o ridică de pe bandă, duza coboară, iar platoul face o rotație completă în timp ce duza lasă un cordon circular. Apoi paleta coboară și pleacă.

**[Film MP4](https://github.com/sergiudanstan/pneumatic-38-glueing/releases/download/film-1/38-glueing.mp4)**, înregistrat din simularea interactivă.

![Vederi](images/views.png)

## Date principale

| Mărime | Valoare |
|---|---|
| Ridicarea paletei | 65 mm |
| Rotirea | 360° |
| Cursa duzei | 60 mm, înclinată la 25° |
| Masa modelului | aprox. 267 kg, 31 de corpuri |

Cartea nu dă dimensiuni. Toate cotele de aici sunt alese.

## Ce s-a verificat

- Poziția de pornire: fără suprapuneri între piese (verificare exactă a nucleului CAD).
- Pozițiile ciclului, fără suprapuneri între piesele mașinii (verificare rapidă).
- Ciclul a rulat complet în simularea fizică.

Cordonul de adeziv este ilustrat. Debitul, vâscozitatea și întărirea nu sunt simulate.

Nu s-au verificat rezistența, sudurile, șuruburile, ancorarea, vibrațiile, debitul de aer și toate combinațiile de mișcări.

## Pericole nerezolvate în model

- **Puncte de prindere** la bandă, role și sub paleta ridicată. Este nevoie de apărători.
- **Vapori și contact cu adezivul.** Aerisirea și materialele depind de produsul ales, din fișa lui de securitate.
- **Rezervor sub presiune.** Este nevoie de supapă de siguranță și de un vas certificat.

## Fișiere

- `glueing.step`: ansamblul complet, în mm
- `model/`: sursa parametrică Partdown (`main.asm.txt` este ansamblul)
