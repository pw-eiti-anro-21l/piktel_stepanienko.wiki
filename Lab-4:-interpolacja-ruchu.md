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

Obsługiwane typy interpolacji to `line` (liniowa) oraz `spline` (krzywymi sklejanymi).


* Uruchomienie węzła jint z zadawaniem pozycji z węzła jcmd:
  ```
  ros2 launch int_l4 robot.launch.py
  ```
* Uruchomienie węzła oint z zadawaniem pozycji z węzła ocmd:
  ```
  ros2 launch int_l4 axes.launch.py
  ```

## Prezentacja działania:


## Schemat systemu:
<p align=center>
[[images/LAB4/jint_graph.png]]
[[images/LAB4/oint_graph.png]]
</p>


### Opis plików źródłowych:


## Testy:


## Strona główna:
- [Home](Home)
