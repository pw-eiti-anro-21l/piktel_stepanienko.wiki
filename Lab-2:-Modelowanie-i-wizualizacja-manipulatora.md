## Uruchomienie systemu:

1. Uruchomienie węzła poruszającego stawami:
  ```
  ros2 launch urdf_l2 state_pub.launch.py 
  ```
2. Uruchomienie węzła publikującego na temacie tf (z którego rviz2 pobiera dane do wizualizacji) oraz samego rviz2:
  ```
  ros2 launch urdf_l2 manip.launch.py 
  ```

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

## Strona główna:
- [Home](Home)
