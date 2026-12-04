## Kwantowa dystrybucja klucza
**Kwantowa dystrybucja klucza** (ang. *quantum key distribution*) QKD to rodzina protokołów kryptograficznych umożliwających dwóm stronom ustanowienie wspólnego, tajnego klucza kryptograficznego z wykorzystaniem mechaniki kwantowej.

QKD nie przesyła gotowej tajnej wiadomości. Osoby tworzą wspólny losowy klucz, a potem używają go w kryptografii klasycznej.

W protokołach QKD wykorzystujemy dwa kanały komunikacji:
- **Kanał kwantowy** – służący do przesyłania stanów kwantowych.
- **Uwierzytelniony kanał klasyczny** – służący do publicznej wymiany informacji pomiędzy uczestnikami protokołu. Kanał ten nie musi zapewniać poufności, ale musi zapewniać autentyczność i integralność przesyłanych komunikatów.

Bez uwierzytelnienia kanału klasycznego protokół jest podatny na atak typu man-in-the-middle.

## QBER
**QBER** (ang. *quantum bit error rate*) określa udział niezgodnych bitów pomiędzy kluczami osoby $A$ i $B$.

$$\mathrm{QBER}= \frac{N_{\text{błędne}}}{N_{\text{porównane}}}$$

## BB84
**BB84** od nazwisk *Bennett-Brassard 1984* to pierwszy protokół kwantowej dystrybucji klucza (ang. *Quantum Key Distribution*), opracowany w 1984 roku przez Charlesa Bennetta i Gillesa Brassarda.

Jego celem jest umożliwienie dwóm stronom wygenerowania wspólnego, tajnego klucza kryptograficznego w taki sposób, aby potencjalny podsłuchujący nie mógł uzyskać informacji o kluczu bez wprowadzenia statystycznie wykrywalnych zaburzeń.

W BB84 rozróżniamy dwa alfabety:
- **Aflabet prosty**: Posługujemy się tu bazą $\mathcal{Z}=\{\ket{0},\ket{1}\}$, bit $0$ utożsamiamy z $\ket{0}$, a bit $1$ z $\ket{1}$. W reprezentacji wizualnej będziemy mówili o bazie prostej $+$, $0$ będziemy oznaczać jako $—$, a $1$ jako $|$.
- **Alfabet skośny**: Posługujemy się tu bazą $\mathcal{X}=\{\ket{+},\ket{-}\}$, bit $0$ utożsamiamy z $\ket{+}$, a $1$ z $\ket{-}$. Wizualnie mówimy o bazie skośnej $\times$, a $0$ oznaczamy jako $\setminus$, a $1$ jako $/$. 

Przesył bitu może wyglądać tak:
- **Zgodna baza**: Osoba $A$ wysyła sygnał $0$ w alfabecie skośnym. Odbiorca nakłada bazę $\times$ i otrzymuje sygnał $\setminus$, który po pomiarze odczyta jako $0$.

| $A$ | Baza $A$ | Sygnał $A$  | Baza $B$ | Sygnał $B$  | $B$ |
| --- | -------- | ----------- | -------- | ----------- | --- |
| $0$ | $\times$ | $\setminus$ | $\times$ | $\setminus$ | $0$ |

- **Niezgodna baza**: Osoba $A$ wysyła $0$ w alfabecie skośnym. Odbiorca nakłada bazę $+$ i otrzymuje losowy wynik pomiaru: $|$ lub $—$ z prawdopodobieństwem $50\%$.

| $A$ | Baza $A$ | Sygnał $A$  | Baza $B$ | Sygnał $B$ | $B$ |
| --- | -------- | ----------- | -------- | ---------- | --- |
| $0$ | $\times$ | $\setminus$ | $+$      | $\vert$    | $1$ |

Schemat BB84 krok po kroku prezentuje się następująco:
1. Alicja losuje bity i bazy w sposób niezależny.
2. Przygotowuje kubity i wysyła je Bobowi kanałem kwantowym.
3. Bob niezależnie losuje bazy i wykonuje pomiary.
4. Strony publicznie porównują wykorzystane bazy za pomocą uwierzytelnionego kanału klasycznego.
5. Odrzucają pozycje z niezgodnymi bazami, otrzymując klucze przesiane (ang. *sifted keys*).
6. Ujawniają losowo wybraną próbkę bitów, aby oszacować QBER.
7. Usuwają ujawnione bity z kluczy.
8. Jeżeli oszacowane parametry nie pozwalają zagwarantować bezpieczeństwa, przerywają protokół.
9. Przeprowadzają korekcję błędów i weryfikują zgodność kluczy.
10. Przeprowadzają wzmocnienie prywatności (ang. *privacy amplification*), ograniczając potencjalną wiedzę podsłuchującego.
11. Otrzymują wspólny, tajny klucz kryptograficzny.

Matematycznie Alicja losuje $b\in\{0,1\}$ oraz bazę $\mathcal{B}\in\{\mathcal{X},\mathcal{Z}\}$. Następnie przesyła bit stan $\ket{\psi}_{b}$ w bazie $\mathcal{B}$. Bob losuje bazę $\mathcal{B}'\in\{\mathcal{X},\mathcal{Z}\}$ i dokonuje pomiaru $\ket{\psi}_{b}$ w $\mathcal{B}'$ odczytując $b'$. Wybierając poprawną bazę zawsze otrzyma poprawny wynik:

$$P(0\mid {0})=|\braket{0|0}|^2=100\%, \qquad P(1\mid {0})=|\braket{1|0} |^2=0\%$$

Wybierając bazę niepoprawną otrzymuje losowy wynik:

$$P(0\mid+)=|\braket{0|+}|^2 =50\%,\qquad P(1\mid+)=|\braket{1|+} |^2=50\%$$

## Atak przejmij i wyślij
Atak „przechwyć i prześlij” (ang. intercept-resend attack) jest podstawowym atakiem na protokół BB84, w którym podsłuchujący, nazywany Ewą (od ang. *eavesdropper*) przechwytuje kubity przesyłane przez Alice, dokonuje ich pomiaru, a następnie przygotowuje nowe kubity i przesyła je Bobowi.

Celem Ewy jest poznanie wartości bitów klucza kryptograficznego bez wykrycia jej obecności.

Jeżeli Ewa przechwytuje wszystkie fotony, to oczekiwany $\mathrm{QBER}$ wynosi:

$$\mathrm{QBER}=25\%$$

## B92
![[Pasted image 20261125105634.png|392]]
## SARG 04
![[Pasted image 20261125112915.png|310]]
