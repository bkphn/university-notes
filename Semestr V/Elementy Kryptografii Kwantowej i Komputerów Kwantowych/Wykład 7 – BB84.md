bb84 w odróżnieniu do RSA nie przesyła informacji. służy tylko do uzgadniania klucza.

1. Przygotowanie stanów, transmisja kwantowa i pomiary.
2. Odsiewanie według zgodności baz.
3. Estymacja $\mathrm{QBER}$ na próbce i decyzja o kontynuacji.
4. Korekcja błędów oraz weryfikacja zgodności.
5. Wzmocnienie prywatności klucza.

Przez wszystkie etapy śledzimy jedną przykładową sesję.

W BB84 mamy dwa kanały – jeden kwantowy i drugi klasyczny. 

## Algorytm kaskadowy

$$k_{1}=\left\lfloor  \frac{0.73}{\mathrm{QBER}}  \right\rfloor$$

$$k_{2}=2k_{1}$$

$$\bigoplus_{i=1}^n b_{i}$$


## Macierz Toeplitza
Zaczynamy od wygenerowania losowego ciągu binarnego $b_{1},b_{2},\dots ,b_{n}$ o długości $n$ ustalonej z odbiorcą. Następnie losujemy $m-1$ bitów $a_{1},\dots,a_{m-1}$, gdzie $m$ to długość klucza i wstawiamy je kolejno w następnych wierszach macierzy Toeplitza $T$:

$$T=\begin{bmatrix}
b_{1}&b_{2}&\cdots&b_{n} \\
a_{1}&b_{1}&\cdots&b_{n-1}\\
a_{2}&a_{1}&\cdots&b_{n-2}\\
\vdots&\vdots&\ddots&\vdots\\
a_{m-1}&a_{m-2}&\cdots&b_{n-m-1}
\end{bmatrix}$$

$$y=Tx \bmod 2$$

