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


