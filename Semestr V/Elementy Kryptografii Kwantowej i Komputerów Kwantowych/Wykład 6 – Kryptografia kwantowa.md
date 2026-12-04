## Kwantowa dystrybucja klucza
**Kwantowa dystrybucja klucza** (ang. *quantum key distribution*) QKD to rodzina protokołów kryptograficznych umożliwających dwóm stronom ustanowienie wspólnego, tajnego klucza kryptograficzne z wykorzystaniem mechaniki kwantowej.

QKD nie przesyła gotowej tajnej wiadomości. Osoby tworzą wspólny losowy klucz, a potem używają go w kryptografii klasycznej.

## QBER
**QBER** (ang. *quantum bit error rate*) określa udział niezgodnych bitów pomiędzy kluczami osoby $A$ i $B$. Niech $\mathcal{A},\mathcal{B}\in\{0,1\}^{N_{\text{porównane}}}$ będą ciągami bitów osoby $A$ i $B$ po odrzuceniu pozycji o niezgodnych bazach. Wówczas:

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

- **Niezgodna baza**: Osoba $A$ wysyła $0$ w alfabecie skośnym. Odbiorca nakłada bazę $+$ i otrzymuje błędny sygnał $|$ lub $—$ z prawdopodobieństwem $50\%$.

| $A$ | Baza $A$ | Sygnał $A$  | Baza $B$ | Sygnał $B$ | $B$ |
| --- | -------- | ----------- | -------- | ---------- | --- |
| $0$ | $\times$ | $\setminus$ | $+$      | $\vert$    | $1$ |






## B92
![[Pasted image 20261125105634.png|392]]
## SARG 04
![[Pasted image 20261125112915.png|310]]
