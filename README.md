# Assignment - Metrica, revizuirea și analiza statică

## 1. Metrici software

### LOC (Lines of Code)
Calculul liniilor de cod pentru întregul proiect (`Calculator.java` și `Start.java` împreună):

- **Total linii (brut):** 214 linii (`Calculator.java` are 188 linii, iar `Start.java` are 26 linii)
- **Linii goale:** 61 linii (54 în `Calculator.java` și 7 în `Start.java`)
- **Linii de comentarii:** 5 linii (toate în `Calculator.java`)
- **Linii efective de cod (SLOC):** 148 linii (129 în `Calculator.java` + 19 în `Start.java`)

---

### Complexitatea ciclomatică și cognitivă

#### Metoda `evaluateExpression` (`Calculator.java`)

- **Complexitatea ciclomatică: 10**
  - Calcul: pornim de la 1 și adunăm punctele de decizie (`if` la linia 33 cu `||` = +2, `for` la linia 41 = +1, `if` la linia 42 cu trei operatori `||` = +4, `for` la linia 53 = +1, blocul `catch` la linia 63 = +1). Total = 10.
- **Complexitatea cognitivă: 11**
  - Calcul: adunăm punctele pentru întreruperile fluxului liniar și nivelurile de imbricare (primul `if` + `||` = +2, primul `for` = +1, `if` imbricat în `for` = +3, al doilea `for` = +1, `if` / `else if` imbricate = +3, `catch` interior = +1). Total = 11.

#### Metoda `Calculate` (`Calculator.java`)

- **Complexitatea ciclomatică: 15**
  - Calcul: pornim de la 1 și adunăm toate deciziile (`if`-urile, operatorii `&&` și ramurile `else` din verificările de prioritate a operațiilor). Total = 15 (cod moderat complex conform scalei McCabe).
- **Complexitatea cognitivă: 17**
  - Calcul: blocurile `if` și `else` imbricate din interiorul verificărilor de prioritate a operatorilor (liniile 84–106 și 137–159) primesc puncte suplimentare pentru imbricare, rezultând un total de 17.

---

## 2. Revizuirea informală a codului și analiza statică

Pentru analiza statică am folosit extensia **SonarQube (SonarLint)** în Visual Studio Code, completată cu o revizuire informală a codului (fără rulare). Mai jos sunt observațiile și problemele (*Code Smells*) identificate:

- `Calculator.java` – linia 1 – Clasa nu este inclusă într-un pachet cu nume (este în *default package*).
- `Calculator.java` – linia 4 – Clasa `Calculator` are doar metode statice, deci ar trebui să aibă un constructor `private` pentru a preveni instanțierea ei.
- `Calculator.java` – linia 6 – Variabila `finalResult` este declarată `static`, ceea ce poate cauza probleme dacă metoda este apelată concurent.
- `Calculator.java` – linia 18 – Metoda `ToString()` începe cu majusculă (în Java trebuie scrisă cu literă mică) și se poate confunda cu metoda standard `toString()` din `Object`.
- `Calculator.java` – linia 24 – Numele metodei `Run` nu respectă convenția de denumire din Java (ar trebui `run`).
- `Calculator.java` – linia 33 – Se apelează `expression.charAt(0)` fără să se verifice dacă șirul este gol (`""`), ceea ce poate genera `StringIndexOutOfBoundsException`.
- `Calculator.java` – linia 36 – Instrucțiunea `expression = 0 + expression;` modifică parametrul primit și face concatenare implicită între un număr și un `String`.
- `Calculator.java` – linia 41 – Bucla `for` merge până la `expression.length() - 1`, ignorând ultimul caracter al expresiei.
- `Calculator.java` – linia 63 – Se prinde excepția generică `Exception` în loc de `NumberFormatException`, iar variabila `exc` nu este folosită nicăieri în blocul `catch`.
- `Calculator.java` – linia 70 – Variabila temporară `textResult` este inutilă, deoarece valoarea `Float.toString(finalResult)` ar putea fi returnată direct.
- `Calculator.java` – linia 74 – Numele metodei `Calculate` începe cu literă mare în loc de `calculate`.
- `Calculator.java` – liniile 74–185 – Metoda `Calculate` conține cod duplicat pentru modificarea listelor, folosește recursivitatea (risc de `StackOverflowError` la expresii lungi) și nu verifică împărțirea la `0`.
- `Calculator.java` – linia 183 – Ultimul `return;` din metoda `Calculate` este redundant, deoarece metoda este `void` și se termină imediat după el.
- `Start.java` – linia 1 – Fișierul nu este plasat într-un pachet cu nume.
- `Start.java` – linia 5 – Parametrul `args` nu este folosit în cod (deși este necesar pentru semnătura metodei `main` în Java).
- `Start.java` – linia 6 – Variabila locală `Expression` începe cu majusculă, nerespectând convenția din Java (`expression`).
- `Start.java` – liniile 8 și 19 – Se folosește `System.out.println` în loc de un mecanism de logging.
- `Start.java` – linia 12 – Obiectul `Scanner` este instanțiat din nou la fiecare iterație a buclei `while`, în loc să fie creat o singură dată înaintea buclei.
