Od razu zastrzegam, że struktura jest prototypem i mam nadzieje, że da się z takiej korzystać w naszej apce :D

W sumie będziemy mieli jedną kolekcję tylko w naszej bazie: users. Pojedynczy user składa się z:
* id : int
* username: String
* email: String
* password: String
* tasks: Array of Task (to jest uproszczenie w zapisie - w rzeczywistości jest to po prostu lista zagnieżdzona w userze)

Task składa się z:
* id: int
* title: String
* description: String
* date: Array of Date (na wypadek tasków okresowych - dla grup dni)
* period_quantity: int
* current_period: int
* done: boolean


period_quantity oraz current_period byłyby wykorzystywane do tasków okresowych - pierwszy to docelowa ilość powtórzeń, drugi zgodnie z nazwą - aktualne ilość wykonań. 

Ogólnie mój pomysł jest taki, że by taski "odhaczone" nie były usuwane z bazy, ale aby ich flagę done ustawiać na true; dopiero potem użytkownik może usuwać je z listy - historii tasków - na wyraźne życzenie