## Uruchomienie systemu:

* Uruchomienie wizualizacji i ruchomych stawów:
  ```
  ros2 launch dkin_l3 robot.launch.py 
  ```
* Uruchomienie węzła rozwiązującego kinematykę prostą bez KDL:
  ```
  ros2 launch dkin_l3 nonkdl_dkin.launch.py 
  ```
* Uruchomienie węzła rozwiązującego kinematykę prostą przy użyciu KDL:
  ```
  ros2 launch dkin_l3 kdl_dkin.launch.py 
  ```

## Model robota:
Do testów kinematyki służy zmodyfikowany model robota z laboratorium 2.

<p align=center>
[[images/LAB3/robot.png]]
</p>

## Schemat systemu:
[[images/LAB3/LAB3_schemat.png]]


### Opis plików źródłowych:
* `KDL_DKIN.py` - definicja węzła rozwiązującego kinematykę prostą przy pomocy KDL i publikującego obliczoną pozycję w celu wizualizacji w programie rviz
* `NONKDL_DKIN.py` - definicja węzła rozwiązującego kinematykę prostą bez użycia KDL i publikującego obliczoną pozycję w celu wizualizacji w programie rviz
* `XYZ_RPY.py` - pomocniczy program zamieniający parametry DH robota na notację odpowiednią dla KDL
* `kdl_dkin.launch.py`, `nonkdl_dkin.launch.py` - pliki launch uruchamiające odpowiednie węzły obliczające kinematykę prostą

Pliki odpowiadające za model robota (zmodyfikowany system z laboratorium 2):
* `state_publisher.py` - definicja węzła publikującego stan stawów robota
* `manip.urdf.xacro` - definicja modelu robota
* `manip.rviz` - plik konfiguracyjny programu rviz2
* `robot.launch.py` - plik launch uruchamiający wizualizację robota i węzeł publikujący stany stawów
* `joints.yaml`, `links.yaml` - pliki konfiguracyjne robota

## Testy:
### Testy wykazały poprawne działanie obu węzłów:
* NONKDL_DKIN - niekorzystajacego z KDL. Wykonuje analityczne operacje matematyczne, polegające na odpowiednim mnożeniu macierzy rotacji i przesunięcia.
* KDL_DKIN - korzystajacy z KDL. Tworzy łańcuch kinematyczny i wykorzystuje rekursywny solwer kinematyki prostej do wyznaczenia położenia końcówki robota.
### Na zrzucie ekranu, pozycje węzłów:
* NONKDL_DKIN - cienkie, dłuższe osie układu kartezjańskiego.
* KDL_DKIN - grube, krótsze osie układu kartezjańskiego.
<p align=center>
[[images/LAB3/KDL_NONKDL.png]]
</p>

Poniżej wykresy pozycji dla obliczeń węzła kdl i nonkdl:

<p align=center>
[[images/LAB3/kdl_nonkdl_graph.png]]
[[images/LAB3/LAB3_robot_gif.gif]]
</p>

Obliczone pozycje przez większość czasu pokrywają się, na początku widać pewne przesunięcie pozycji obliczanej przez węzeł kdl. Może to wynikać z wolniejszych wyliczeń węzeła kdl, a różnica jest wyraźniejsza przez niewystarczającą wydajność maszyny wirtualnej, na której wykonywane były testy.

<!-- <p align=center>
<video src="/images/LAB3/KDL_NONKDL.mp4" width="576" height="324" controls preload></video>
</p> -->

## Strona główna:
- [Home](Home)
