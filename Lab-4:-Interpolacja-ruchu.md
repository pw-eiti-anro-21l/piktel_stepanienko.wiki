## Uruchomienie systemu:

Uwaga: Przed uruchomieniem systemu wymagane jest zbudowanie pakietu `interfaces`.

* Uruchomienie węzła jint z manualnym zadawaniem kolejnych pozycji:
  ```
  ros2 launch int_l4 robot_man.launch.py (uruchomienie systemu)
  ros2 run int_l4 jint_req [joint1] [joint2] [joint3] [time] [interpolation type] (zadawanie kolejnych pozycji)
  ```
* Uruchomienie węzła oint z manualnym zadawaniem kolejnych pozycji:
  ```
  ros2 launch int_l4 axes_man.launch.py (uruchomienie systemu)
  ros2 run int_l4 jint_req [x] [y] [z] [roll] [pitch] [yaw] [time] [interpolation type] (zadawanie kolejnych pozycji)
  ```

Obsługiwane typy interpolacji to `linear` (liniowa) oraz `spline` (krzywymi sklejanymi).


* Uruchomienie węzła jint z zadawaniem pozycji z węzła jcmd:
  ```
  ros2 launch int_l4 robot.launch.py
  ```
* Uruchomienie węzła oint z zadawaniem pozycji z węzła ocmd:
  ```
  ros2 launch int_l4 axes.launch.py
  ```

## Prezentacja działania:
<p align=center>
[[images/LAB4/demo.png]]
</p>

## Schemat systemu:
<p align=center>
[[images/LAB4/jint_graph.png]]
[[images/LAB4/oint_graph.png]]
</p>

W przypadku obu systemów wywołanie zadania interpolacji wykonywanego przez węzły /jint oraz /oint następują poprzez funkcjonalność serwisów, które otrzymują wiadomości zdefiniowane w pakiecie interfaces, a następnie, jeśli dane do interpolacji są poprawne, wywołują odpowiednią procedurę.


### Opis plików źródłowych:
* `jint_control_srv.py` - definicja węzła jint oraz serwisu odpowiadającego za komunikację z nim
* `jint_client.py` - definicja klienta pozwalającego na komunikację z serwisem jint
* `jcmd.py` - definicja węzła automatyzującego zadawanie kolejnych położeń jint
* `oint_control_srv.py` - definicja węzła oint oraz serwisu odpowiadającego za komunikację z nim
* `oint_client.py` - definicja klienta pozwalającego na komunikację z serwisem oint
* `ocmd.py` - definicja węzła automatyzującego zadawanie kolejnych położeń oint
* `markers.py` - pomocniczy węzeł odpowiadająca za wyliczanie pozycji markerów
* `init_pub.py` - pomocniczy węzeł odpowiadający za zadanie początkowej pozycji przy uruchamianiu systemu jint
* `XYZ_RPY.py` - pomocniczy program zamieniający parametry DH robota na notację odpowiednią dla KDL

W pakiecie interfaces:
* `Jint.srv` - definicja zapytania i odpowiedzi serwisu jint
* `Oint.srv` - definicja zapytania i odpowiedzi serwisu oint

## Testy jint:
### Interpolacja liniowa:
<p align=center>
[[images/LAB4/jint_linear.png]]
</p>

### Interpolacja krzywymi sklejanymi:
<p align=center>
[[images/LAB4/jint_spline.png]]
</p>

## Testy oint:
### Interpolacja liniowa:
<p align=center>
[[images/LAB4/oint_xyz_linear.png]]
</p>
<p align=center>
[[images/LAB4/oint_orient_linear.png]]
</p>

### Interpolacja krzywymi sklejanymi:
<p align=center>
[[images/LAB4/oint_xyz_spline.png]]
</p>
<p align=center>
[[images/LAB4/oint_orient_spline.png]]
</p>

Uwaga: interpolacja dokonywana jest w układzie RPY, a wykresy pokazują zmiany orientacji w układzie kwaternion.

## Strona główna:
- [Home](Home)
