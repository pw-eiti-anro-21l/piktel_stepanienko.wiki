## Uruchomienie systemu:

* Uruchomienie wizualizacji (rviz2 + robot_state_publisher):
  ```
  ros2 launch urdf_l2 manip.launch.py 
  ```
* Uruchomienie węzła poruszającego stawami (joint state publisher):
  ```
  ros2 launch urdf_l2 state_pub.launch.py 
  ```

## Konfiguracja:

Parametry robota pobierane są z serwera parametrów. Do zmiany konfiguracji robota służy plik `joints.yaml`, w którym można zmienić układ stawów robota
posługując się notacją DH. Dodatkowo parametr *fixed_joints* pozwala na zablokowanie stawów.

Rozmiary poszczególnych członów robota wczytywane są z pliku `sizes.yaml`. Człony *el1-3* są walcami opisanymi promieniem podstawy *r* i wysokością *l*.
Narzędzie jest prostopadłościanem o podstawie kwadratu o boku *aa* oraz wysokości *l*.

<p align=center>
[[images/LAB2/manip.png]]
</p>

***

## Schemat systemu:
[[images/LAB2/LAB2_schemat.png]]


### Opis plików źródłowych:
* `state_publisher.py` - definicja węzła publikującego stan stawów robota oraz pętla zmieniająca okresowo publikowany stan stawów, co pozwala na poruszanie się członów modelu
* `manip.urdf.xacro` - definicja modelu robota, jego ogniw i połączeń między nimi czyli stawów. Parametry elementów są wczytywane z plików konfiguracyjnych.
* `manip.rviz` - plik konfiguracyjny programu rviz2
* `manip.launch.py` - plik launch uruchamiający program do wizualizacji rviz2 oraz węzeł *robot_state_publisher*, który publikuje na temacie tf i dostarcza dane do wizualizacji
* `state_pub.launch.py` - węzeł publikujący dane opisujące stan stawów modelu robota na temacie *joint_states*, skąd pobiera je *robot_state_publisher*
* `joints.yaml` - plik konfiguracyjny wczytywany do pliku urdf. Zawiera parametry stawów w notacji DH.
* `sizes.yaml` - plik konfiguracyjny wczytywany do pliku urdf. Zawiera parametry opisujące rozmiary ogniw robota.

## Testy:
* ### Wykresy ruchu stawów:
  Wykres wartości przesunięć złącz w czasie pozwala sprawdzić czy model robota porusza się tak jak oczekiwano.
  
  * Złącze przesuwne łączące element 1 i 2:
  [[images/LAB2/LAB2_joint1_2.png]]
  * Złącze obrotowe (rotacyjne) łączące element 2 i 3:
  [[images/LAB2/LAB2_joint2_3.png]]
  * Złącze obrotowe (rotacyjne) łączące element 3 i narzędzie:
  [[images/LAB2/LAB2_joint3_tool.png]]

* ### Wnioski:
  * Można zauważyć, że pełen okres ruchu stawów o zakresie <-1; 1> wynosi około 7 sekund. Złącze pierwsze porusza się szybciej, z okresem około 2 sekund. Dzieje się tak ponieważ operuje ono w mniejszym zakresie od <0.2; 0.8>.
  * Można także zauważyć niewielką niedokładność i okresowe wychodzenie złacza pierwszego poniżej ustalonej granicy ruchu. W zależności od funkcji, celu czy środowiska otaczającego robota, może to być zjawisko niebezpieczne.
  * Zastosowano wykresy piłokształtne, ponieważ są proste do wygenerowania.

## Strona główna:
- [Home](Home)
