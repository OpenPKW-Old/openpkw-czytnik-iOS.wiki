###Workflow do historyjek
* Bierzemy 1 taska na siebie na raz i przypisujemy się do niego jako "Member" i wzucamy do kolumny "In Progress:"
* Jezeli task nie ma ID to tworzymy go dodajac do tytulu opisu numer w postaci #RRMMDDHHMM -> #1505072126 (zalozenie jest, ze raczej malo prawdopodobne jest iż kilka osob wezmie taska w tej samej minucie i tej samej rodzinie ;))
* Na kazdego taska tworzymy brancha wychodzac z 'develop'a 
* Gdy skonczymy kodzic to dorzucamy go do kolumny "In Review:" i tu czekamy az 2ch innych developerow rzuci okiem na kod (wlasciciel taska jest zobowiazany do 'molestowania' innych aby zrobili code review). Wszelkie komentarze zostawiamy na githubie i autor PR zostawia feedback do karzdego, ze zrobione albo nie i dlaczego nie etc.
* Po uzyskaniu 2ch approveow (commentarz :thumbsup:) wlasciciel taska przenosi go do kolumny "Testing"
* Tester gdy testuje task dodaje mu labelke "In Testing" 
    * **Gdy nie ma bugow**: Tester przenosi task do kolumny "To Merge" nastepnie developer robi pull requesta do developa. Jezli sa konflikty i musi zmienic kod to przechodzi caly proces -> code review -> testy -> etc
    * **Gdy Tester znajdzie bugi**: W komentarzu zostawia info o bugu (najlepiej tak jak jest to w templejcie do bugow) i przenosi task do kolumny "In Progress:". Jezeli jest kilka to zostawia kilka komentarzy zgodnych z templatka ;)

###Workflow do zgloszonych bledow
* Gdy zostanie zgloszony blad przez Testera (nie wynikajacy z testowania historyjki tylko np z testow integracyjnych etc.) lub innego czlonka zespolu nalezy zrobic nowy task kopiujac template do bugow i uzupelniajac kopie.
* Osoba zglaszajaca dodaje siebie jako mebera.
* Task pozostaje w kolumnie "Bugs:" i jest gotowy do wziecia przez developera
* Dalej postepujemy jak z kazdym innym taskiem

#Udanego kodzenia i testowania :D
