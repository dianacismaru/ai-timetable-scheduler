# Inteligență Artificială - Tema 1 - Orar
**Autor:** Cismaru Diana-Iuliana | Grupa 331CA

---

## Cuprins
1. [Descrierea problemei](#1-descrierea-problemei)
2. [Formatul intrărilor](#2-formatul-intrărilor)
3. [Structura proiectului](#3-structura-proiectului)
4. [Abordarea problemei](#4-abordarea-problemei)
   - [Generarea și reprezentarea stării inițiale](#41-generarea-și-reprezentarea-stării-inițiale)
   - [Generarea stărilor succesoare](#42-generarea-stărilor-succesoare)
   - [Reprezentarea restricțiilor](#43-reprezentarea-restricțiilor)
   - [Bonus - Restricții legate de pauze](#44-bonus---restricții-legate-de-pauze)
5. [Analiza rezultatelor](#5-analiza-rezultatelor)
6. [Concluzii](#6-concluzii)

---

## 1. Descrierea problemei

Problema constă în implementarea unei soluții în Python pentru generarea automată a unui orar universitar, ținând cont atât de **constrângeri hard** (care nu pot fi niciodată încălcate), cât și de **constrângeri soft** (care trebuie minimizate).

---

## 2. Formatul intrărilor

Fișierele de intrare sunt fișiere YAML care definesc complet problema de planificare. Fiecare fișier specifică:

- **`Zile`** - lista zilelor lucrătoare (ex. Luni-Vineri)
- **`Intervale`** - lista intervalelor de 2 ore (ex. `(8, 10)`, `(10, 12)`, ...)
- **`Materii`** - fiecare materie asociată cu numărul de studenți înscriși
- **`Sali`** - fiecare sală cu capacitatea sa și materiile pe care le poate găzdui
- **`Profesori`** - fiecare profesor cu materiile pe care le poate preda și constrângerile sale

Constrângerile profesorilor folosesc prefixul `!` pentru a marca restricțiile hard (lucruri pe care **nu le pot** face). Intrările fără `!` sunt preferințe soft.

```yaml
Profesori:
  Andreea Dinu:
    Constrangeri:
    - '!Miercuri'   # hard: nu poate preda miercuri
    - '!8-10'       # hard: nu poate preda în intervalul 8-10
    - Luni          # soft: preferă luni
    Materii:
    - DS
    - IA
Sali:
  EG324:
    Capacitate: 25
    Materii:
    - MS
    - IA
```

---

## 3. Structura proiectului

```
hill_climbing_implementation/
├── orar.py              # Punct de intrare: parsare argumente, buclă de rulări, output și grafice
├── hill_climbing.py     # Clasa State, hill_climbing(), random_restart_hill_climbing()
├── helper.py            # Verificarea constrângerilor, extragerea informațiilor
├── utils.py             # Parsare YAML, afișare orar, constante
├── inputs/              # Fișiere YAML de intrare (câte unul per test)
└── outputs/             # Fișiere .txt cu statistici și orare per rulare
```

---

## 4. Abordarea problemei

Soluția folosește algoritmul **Hill Climbing Stochastic** combinat cu **Random Restart**.

Fiecare restart generează o nouă stare inițială și explorează mai multe stări succesoare până când numărul maxim de iterații este atins. Dacă nu se găsește o soluție de cost 0, mecanismul de restart se repetă până la epuizarea numărului maxim de încercări. Iterațiile sunt limitate la **40**, iar restart-urile la **70** (`MAX_ITERATIONS`, `MAX_RESTARTS` în `helper.py`).

Înainte de rularea algoritmului, fișierul de intrare este parsat și reorganizat în 3 dicționare constante:

1. **`timetable_specs`** - conținutul brut parsat din YAML
2. **`teacher_constraints`** - constrângerile pe zile, intervale și pauze pentru fiecare profesor (extrase din intrările cu prefix `!`)
3. **`subject_info`** - pentru fiecare materie: numărul de studenți, sălile compatibile (cu capacitate) și profesorii eligibili. Materiile sunt sortate **descrescător după numărul de profesori eligibili**, astfel încât cele mai constrânse materii să fie planificate primele.

### 4.1 Generarea și reprezentarea stării inițiale

O stare este o instanță a clasei `State` cu următorii membri:

- **`timetable`** - dict imbricat pe 3 niveluri: `timetable[zi][interval][sala]` → `(profesor, materie)` sau `None`
- **`teacher_schedule`** - dict per profesor care urmărește câte ore predă la fiecare `[zi][interval]`
- **`breaks_hard_conflicts`** - `True` dacă există vreo constrângere hard încălcată, `False` altfel
- **`soft_conflicts`** - numărul total de constrângeri soft încălcate

Starea inițială este generată ca un **orar complet fără nicio încălcare hard** (dar potențial cu multe încălcări soft), pentru a eficientiza căutarea. Dacă orarul generat are conflicte hard, este regenerat (până la 1000 de încercări).

**Procesul de generare (`generate_timetable`):**
- Materiile sunt procesate în ordinea din `subject_info` (cele cu mai puține opțiuni de profesori primele)
- Cât timp mai sunt studenți neasignați la materia curentă:
  - Se alege o **sală** random dintre cele compatibile cu materia
  - Se alege o **zi și un interval** random din sloturile libere ale sălii
  - Se construiește o listă de **profesori candidați**: cei care pot preda materia și sunt liberi în slotul selectat
  - Candidații sunt sortați în 4 niveluri: fără restricții pe zi sau interval → restricție doar pe interval → restricție doar pe zi → restricții pe ambele
  - Lista sortată este parcursă pentru a găsi un profesor cu **mai puțin de 7 ore predate** până la momentul curent (constrângere hard)
  - Dacă nu se găsește niciun profesor valid, soluția este marcată ca proastă și generarea se reia
  - Odată ce toate selecțiile sunt făcute, slotul este completat atât în `timetable`, cât și în `teacher_schedule`

### 4.2 Generarea stărilor succesoare

`get_best_neighbors()` generează toate stările succesoare valide cu un cost **cel mult egal** cu costul stării curente. Un succesor diferă de starea curentă prin **interschimbarea conținutului a două sloturi din orar**.

Generarea iterează peste toate perechile de combinații `(zi, interval, sală)` folosind un produs cartezian pe jumătate (pentru a evita generarea atât a `A↔B`, cât și a `B↔A`).

Fiecare interschimbare candidată este validată în `generate_successor()` înainte de a fi creată:
- Cel puțin unul dintre sloturi este non-`None` și valorile diferă
- Sălile au aceeași capacitate
- Fiecare materie este compatibilă cu noua sa sală
- Niciun profesor nu este deja ocupat la noul său interval
- Nu se introduc constrângeri hard

Stările care nu îmbunătățesc imediat costul **nu sunt excluse** — unele necesită mai mulți pași pentru a ajunge la o îmbunătățire.

Lista de vecini este **filtrată la cei cu costul minim**, iar unul este ales random pentru a continua căutarea.

Dacă două iterații consecutive nu reușesc să găsească un cost strict mai mic și costul curent este 1 sau 2, se acordă **30 de iterații suplimentare** (`EXTRA_TRIES`) pentru a maximiza șansa de a ajunge la cost 0.

### 4.3 Reprezentarea restricțiilor

Constrângerile sunt verificate în `helper.py`:

**`breaks_hard_constraints(timetable, timetable_specs)`** verifică:
- Niciun profesor nu predă două materii în același interval
- Fiecare materie este predată doar în sălile care o suportă
- Fiecare profesor predă doar materiile pentru care este calificat
- Toți studenții înscriși la o materie sunt acoperiți (suma capacităților sălilor ≥ studenți înscriși)
- Niciun profesor nu depășește 7 ore total

Returnează `True` imediat la prima încălcare găsită (fără numărare), deoarece scopul este să nu existe niciodată încălcări hard.

**`check_soft_constraints(timetable, teacher_constraints, teacher_schedule)`** verifică:
- Pentru fiecare profesor, pentru fiecare slot în care predă: dacă ziua sau intervalul se află în lista sa de restricții
- Constrângerile de pauze (vezi mai jos)

Orarul profesorilor este iterat o singură dată per profesor per zi, minimizând overhead-ul.

### 4.4 Bonus - Restricții legate de pauze

Constrângerile de pauze sunt parsate din intrări de tipul `!Pauza2` (fără pauze > 2 ore) și stocate în `teacher_constraints[profesor][BREAK]`.

Pentru fiecare profesor per zi, orarul său este extras ca o listă binară (1 = predă, 0 = liber). Funcția `get_breaks()` scanează această listă și returnează lungimile (în sloturi) ale tuturor pauzelor dintre sloturile ocupate.

Interpretarea costului:
- **`BREAK = 0`** (nicio pauză) → cost = numărul de pauze, indiferent de durată. Ex. `[1,0,0,1,0,1]` → cost 2
- **`BREAK = 2`** (nicio pauză > 2 ore = 1 slot) → se numără pauzele de lungime ≥ 2. Ex. `[1,0,0,1,0,1]` → cost 1
- **`BREAK = 4`** → se numără pauzele de lungime ≥ 3 sloturi
- **`BREAK = 6`** → se numără pauzele de exact 4 sloturi

---

## 5. Analiza rezultatelor

Performanța a fost măsurată pe mai multe rulări ale fiecărui test pe un sistem **Intel i3-7100, 3.90 GHz, 16 GB RAM**. Fiecare rulare generează un fișier `.txt` cu: dacă s-a atins starea finală, numărul de restart-uri, iterații totale, iterații medii per restart, stări totale create, stări medii per iterație, conflicte soft minime și timpul de execuție.

| Test | Rulări | Timp de execuție | Restart-uri | Iterații | Stări create |
|---|---|---|---|---|---|
| `dummy` | 20 | ~instant | 0-câteva | 2-169 | mii |
| `orar_mic_exact` | 10 | 3-49 sec | 0-câteva | 10-192 | zeci de mii |
| `orar_mediu_relaxat` | 10 | 3-10 sec | 0 | < 5 | mii |
| `orar_mare_relaxat` | 10 | variabil | 0-5 | 2-260 | până la sute de mii |
| `orar_constrans_incalcat` | 5 | foarte mare | toate 70 | până la 2860 | milioane |
| `orar_bonus_exact` | 3 | foarte mare | până la 70 | - | 8M+ |

Performanța este vizualizată cu matplotlib în 4 subgrafice per set de rulări (restart-uri, iterații, stări create, conflicte soft minime) plus un grafic separat pentru timpul de execuție.

**Rularea algoritmului:**
```bash
# Rulare unică (rezultat salvat în outputs-test/)
python3 orar.py hc <nume_fisier>

# Rulări multiple cu grafice statistice
python3 orar.py hc <nume_fisier> <numar_rulari>
```

---

## 6. Concluzii

S-a obținut o soluție de cost 0 pe toate testele rezolvabile. Principalele compromisuri sunt:

- **Timpul** este acceptabil pe testele standard (sub 50 de secunde), datorită optimizărilor în generarea stării inițiale (ordonarea materiilor, sortarea candidaților) și reducerii spațiului de căutare (produs cartezian pe jumătate, verificări de validitate timpurii)
- **Memoria** reprezintă principalul bottleneck — pot fi create milioane de stări din cauza `copy.deepcopy` la fiecare succesor. Aceasta ar putea fi redusă prin aplicarea unor constrângeri mai stricte la generarea vecinilor, cu riscul de a elimina stări aparent proaste, dar cu potențial mare

Testul `orar_constrans_incalcat` este intenționat nerezolvabil la cost 0; cel mai bun rezultat obținut a fost cost 2 în toate rulările.

---

Pentru analiza completă cu grafice de performanță, vezi [Hill_Climbing.pdf](Hill_Climbing.pdf).
