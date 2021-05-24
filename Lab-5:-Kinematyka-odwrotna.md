## Uruchomienie systemu:

* Uruchomienie głównego węzła z roscore oraz RVIZ:
  ```
  ros2 launch ikin_l5 robot.launch.py
  ```

* Uruchomienie węzła obliczającego kinematykę odwrotną:
  ```
  ros2 run ikin_l5 ikin
  ```

* Uruchomienie węzła ocmd z wyborem rysowanej figury:
  ```
  ros2 run ikin_l5 ocmd [interpolation type] [figure type]
  ```

Obsługiwane typy interpolacji to:
  - `linear` (liniowa)
  - `spline` (krzywymi sklejanymi)

Obsługiwane figury to:
  - `square` - kwadrat
  - `h_ellipse` - elipsa pozioma
  - `v_ellipse` - elipsa pionowa
  - `all` - wszystkie figury w powyższej kolejności

## Schemat systemu:
<p align=center>
[[images/LAB5/structure.png]]
</p>

Węzeł ocmd odpowiada za wykonywanie określonego zestawu instrukcji interpolacji położenia, w celu nakreślenia żądanej figury końcówką robota. Wynik interpolacji jest publikowany na temacie /oint_pose, który jest subskrybowany przez węzeł ikin wykonujący obliczenia kinematyki odwrotnej. Po obliczeniu pozycji stawów, węzeł ikin publikuje na temacie /joints_states. Dane te zostają wysłane do RVIZ, gdzie symulowany jest ruch robota.


### Opis plików źródłowych:
* `ikin.py` - definicja węzła ikin, który wykonuje obliczenia kinematyki odwrotnej
* `init_pub.py` - pomocniczy węzeł odpowiadający za zadanie początkowej pozycji przy uruchamianiu systemu jint
* `jint_control_srv.py` - definicja węzła jint oraz serwisu odpowiadającego za komunikację z nim
* `jint_client.py` - definicja klienta pozwalającego na komunikację z serwisem jint
* `markers.py` - pomocniczy węzeł odpowiadająca za wyliczanie pozycji markerów
* `ocmd.py` - definicja węzła automatyzującego zadawanie kolejnych położeń oint. Wywołuje serię poleceń interpolacji, dzięki którym końcówka robota zakreśla żądane figury.
* `oint_control_srv.py` - definicja węzła oint oraz serwisu odpowiadającego za komunikację z nim
* `oint_client.py` - definicja klienta pozwalającego na komunikację z serwisem oint
* `XYZ_RPY.py` - pomocniczy program zamieniający parametry DH robota na notację odpowiednią dla KDL

## Pokaz ruchu końcówki zakreślającej kwadrat:
<p align=center>
[[images/LAB5/square.gif]]
</p>

# Testy:
### Seria procedur pozwalajaca narysować kwadrat:
<p align=center>
[[images/LAB5/square.png]]
</p>

### Seria procedur pozwalajaca narysować elipsę w poziomie:
<p align=center>
[[images/LAB5/h_ellipse.png]]
</p>

### Seria procedur pozwalajaca narysować elipsę w pionie:
<p align=center>
[[images/LAB5/v_ellipse.png]]
</p>

### Kwadrat - pozycja interpolowana i obliczona przez węzeł non_kdl (PZK):
<p align=center>
[[images/LAB5/non_kdl/square.png]]
</p>

### Elipsa pozioma - pozycja interpolowana i obliczona przez węzeł non_kdl (PZK):
<p align=center>
[[images/LAB5/non_kdl/v_ellipse.png]]
</p>

## Strona główna:
- [Home](Home)
