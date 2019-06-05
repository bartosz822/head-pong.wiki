# Dokumentacja projektu Head-Pong

## Cel projektu
Głównym celem było wykorzystanie technik śledzenia ruchu do stworzenie gry typu ‘Breakout’, sterowanej poprzez ruchy głowy. 
## Realizacja
Do stworzenie gry wykorzystaliśmy język _JavaScript_ i dostępne w nim biblioteki.
### Mechanizmy gry
Obraz i elementy ruchome rysowane są za pomocą _**p5.js**_ jest to zaawansowana biblioteka stworzona do intuicyjnego i prostego rysowania obrazów w przeglądarkach. Dwie kluczowe funkcje to ```setup()``` oraz ```draw()```.<br/>
W ```setup()``` następuje inicjalizacja planszy gry oraz uruchomienie modułu sterującego.<br/>
W ```draw()``` okresowo rysowana jest zmiana położenia rakietki gracza, oraz sprawdzanie warunków odbicia piłki i liczenie aktualnego wyniku.<br/>
### Mechanizmy sterowania
Gracz steruje rakietką za pomocą ruchów głowy (prawo, lewo), a dokładniej program porównuje położenie oczu. Do stworzenie takiego mechanizmu wykorzystaliśmy bibliotekę **_ml5.js_**. Jest to wysokopoziomowy interfejs dla _Tensorflow.js_. Użyliśmy modelu machine learning’owego _**PoseNet**_ służącego do wykrywania pozycji osoby na obrazie/wideo. 
Kluczowym elementem do osiągnięcia dobrze działającej gry było odpowiednie dobranie parametrów tego modelu, tak aby predykcje były wystarczająco poprawne i szybkie.

## Wyniki
Demo gry jest udostępnione pod adresem https://bartosz822.github.io/head-pong/index.html <br/>
Kod jest udostępniony pod adresem https://github.com/bartosz822/head-pong <br/>

