# Assignment - Testarea (TEST-RESULTS)

## 1. Testarea sistemului / Black Box (Cazuri de testare și defecte găsite)

Am testat aplicația din perspectiva utilizatorului final (testare *black box* / de sistem, inclusiv tehnici de valori limită, partiționare echivalentă și *error guessing*), introducând diverse expresii aritmetice în consolă. Mai jos sunt rezultatele și defectele (*bug-urile*) descoperite:

### Cazuri valide (funcționale)
* **Test 1 – Adunare simplă:**
  * *Intrare:* `4+5` -> *Rezultat așteptat:* `9.0` -> *Rezultat obținut:* `9.0` (**PASS**)
* **Test 2 – Prioritatea operațiilor:**
  * *Intrare:* `10+5*4+3` -> *Rezultat așteptat:* `33.0` -> *Rezultat obținut:* `33.0` (**PASS**)
* **Test 3 – Expresie cu spații între numere și operatori:**
  * *Intrare:* `4 + 5` -> *Rezultat așteptat:* `9.0` -> *Rezultat obținut:* `9.0` (**PASS**)
* **Test 4 – Început cu semn negativ:**
  * *Intrare:* `-5+3` -> *Rezultat așteptat:* `-2.0` -> *Rezultat obținut:* `-2.0` (**PASS**)
* **Test 5 – Introducerea unui singur număr (fără operatori):**
  * *Intrare:* `42` -> *Rezultat așteptat:* `42.0` -> *Rezultat obținut:* `42.0` (**PASS**)
* **Test 6 – Introducerea de litere sau caractere invalide:**
  * *Intrare:* `abc` sau `5+a` -> *Rezultat așteptat:* `"ERROR"` -> *Rezultat obținut:* `"ERROR"` (**PASS**)

---

### Defecte, erori (bugs) și omisiuni detectate

1. **Defect 1 – Expresie goală (apăsarea tastei Enter fără text):**
   * *Intrare:* `""` (șir vid)
   * *Rezultat așteptat:* Mesaj de eroare prietenos (ex. `"ERROR"` sau `"Introduceti o expresie"`).
   * *Rezultat obținut:* Aplicația se oprește brusc cu excepția `java.lang.StringIndexOutOfBoundsException: Index 0 out of bounds for length 0` (la linia 32 din `Calculator.java`).

2. **Defect 2 – Împărțirea la zero:**
   * *Intrare:* `10/0`
   * *Rezultat așteptat:* Mesaj de eroare matematică (ex. `"ERROR"` / `"Impartirea la zero nu este permisa"`).
   * *Rezultat obținut:* `Infinity` (sau `-Infinity` pentru `-10/0`).

3. **Defect 3 – Expresie terminată cu un operator:**
   * *Intrare:* `5+3+`
   * *Rezultat așteptat:* `"ERROR"` (expresie incompletă)
   * *Rezultat obținut:* `8.0` (programul ignoră ultimul operator din cauza condiției `i < expression.length() - 1` și calculează doar `5+3`).

4. **Defect 4 – Operații consecutive / numere negative în interiorul expresiei:**
   * *Intrare:* `5*-2` sau `5+-2`
   * *Rezultat așteptat:* `-10.0`, respectiv `3.0`
   * *Rezultat obținut:* `"ERROR"` (programul nu știe să interpreteze semnul `-` ca semn al numărului după un alt operator, încercând să parseze un șir vid).

5. **Defect 5 – Spații în interiorul unui număr:**
   * *Intrare:* `4 5+1`
   * *Rezultat așteptat:* Mesaj clar de format invalid
   * *Rezultat obținut:* `"ERROR"`

6. **Defect 6 – Lipsa suportului pentru paranteze:**
   * *Intrare:* `(2+3)*4`
   * *Rezultat așteptat:* `20.0` (sau mesaj clar că parantezele nu sunt suportate)
   * *Rezultat obținut:* `"ERROR"`.

7. **Defect 7 – Folosirea virgulei în loc de punct pentru numere zecimale:**
   * *Intrare:* `2,5+2,5`
   * *Rezultat așteptat:* `5.0` (sau mesaj clar privind formatul zecimal acceptat)
   * *Rezultat obținut:* `"ERROR"` (acceptă doar punctul: `2.5+2.5`).

---

## 2. Test unitar (Unit Test) pentru verificarea metodei de calcul

Având în vedere că metoda `Calculate` din clasa `Calculator` este declarată `private`, testarea ei unitară se realizează prin apelarea metodei publice `Calculator.Run(expression)`, comparând rezultatul așteptat (`expectedResult`) cu rezultatul obținut (`actualResult`), conform modelului din lecția *Niveluri de testare*:

```java
public class CalculatorTest {

    public static void testCalculate() {
        // Test 1: Prioritatea operatiilor (inmultire inainte de adunare)
        String expression1 = "10+5*4+3";
        String expectedResult1 = "33.0";
        String actualResult1 = Calculator.Run(expression1);

        if (expectedResult1.equals(actualResult1)) {
            System.out.println("Test 1 succeeded.");
        } else {
            System.out.println("Test 1 failed for expression: " + expression1 +
                               ". Expected: " + expectedResult1 + ", got: " + actualResult1);
        }

        // Test 2: Impartire si scadere
        String expression2 = "20/4-2";
        String expectedResult2 = "3.0";
        String actualResult2 = Calculator.Run(expression2);

        if (expectedResult2.equals(actualResult2)) {
            System.out.println("Test 2 succeeded.");
        } else {
            System.out.println("Test 2 failed for expression: " + expression2 +
                               ". Expected: " + expectedResult2 + ", got: " + actualResult2);
        }
    }

    public static void main(String[] args) {
        testCalculate();
    }
}
```
