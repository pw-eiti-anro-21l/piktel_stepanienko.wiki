## Uruchomienie systemu:

### Używając pliku roslaunch:
```
ros2 launch turtle_manipulation move_turtle.py
```

### Manualnie:
```
ros2 run turtlesim turtlesim_node
ros2 run turtle_manipulation move --ros-args --params-file config/params.yaml
```

***

## Schemat systemu:
[[images/LAB1/LAB1_schemat.png]]

## Opis węzłów:
* węzeł Move:

    Węzeł odpowiedzialny za sterowanie żółwiem przy pomocy klawiszy zdefiniowanych w pliku konfiguracyjnym (params.yaml).
    Węzeł Move publikuje polecenia ruchu w temacie /cmd_vel żółwia /turtle1.

   Pliki źródłowe:
    * move.py: definicja węzła wraz z kodem odpowiedzialnym za publikację poleceń ruchu
    * Constants.py: klasa zawierająca stałe pozwalające na skalowanie prędkości żółwia
    * GetSpeed.py: klasa odpowiedzialna za wyznaczanie prędkości ruchu w odpowiedzi na zdarzenie naciśnięcia klawisza
    * Screen.py: klasa od przechwytywania klawiszy naciskanych przez użytkownika oraz wyświetlania informacji w oknie terminala. Sprawdza także czy zarezerwowany klawisz 'q' nie został użyty w pliku konfiguracyjnym.

## Strona główna:
- [Home](Home)
