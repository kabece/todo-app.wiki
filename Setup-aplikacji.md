Zaczynamy od pobrania:
* MongoDB 3.2.5,
* node.js 4.4.3

Otwieracie dwa terminale, w jednym z nich przechodzicie do folderu, w którym macie aplikację robicie tam:

    npm install

To ściągnie info z pliku package.json i załaduje wszystkie paczki (to jest taki jakby maven dla noda :P).

Później robicie sobie w folderze z projektem $sciezka/db: mkdir data - to będzie folder na dane z DB

Dodajecie sobie do zmiennej środowiskowej PATH scieżkę do katalogu bin/ (tam gdzie zainstaloane jest mongodb), potem w terminalu odpalacie:

    mongod --config $(ścieżka do repo lokalnego)\db\mongo.config

z konsoli wszystko leci do pliku mongo.log, zeby go miec na biezaco mozna otworzyc go tailem :-  

    tail -f $(ścieżka do repo lokalnego)\db\log\mongo.log 

Na windowsie polecam otworzyć powershella i tak: 

    Get-Content -Path "C:\noderepo\db\log\mongo.log" -Wait

No to skoro już wszystko ustawione to wracamy do konsoli, w które dawaliśmy to npm install i wpisujemy:

    node server.js

Chociaż lepiej użyć nodemon.
Jeżeli wszystko poszło ok to na localhost:8080 jest dostepna nasza apka.


