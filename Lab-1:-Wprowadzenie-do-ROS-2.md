## Uruchomienie systemu:
- ### Używając pliku roslaunch:
```
ros2 launch turtle_manipulation move_turtle.py
```
### Manualnie:
- #### Launch turtlesim turtlesim_node beforehand:
```
ros2 run turtlesim turtlesim_node
ros2 run turtle_manipulation move --ros-args --params-file config/params.yaml
```
## Home wiki page:
- [Home](Home)