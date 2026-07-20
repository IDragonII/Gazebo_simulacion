# Simulación SLAM + Nav2 - TurtleBot3 en entorno doméstico

Proyecto de simulación robótica con ROS 2 Humble + Gazebo Classic 11,
implementando SLAM (slam_toolbox) y navegación autónoma (Nav2) sobre
un entorno doméstico simulado.

## Requisitos
- Ubuntu 22.04 + ROS 2 Humble
- Paquetes: gazebo_ros_pkgs, navigation2, nav2_bringup, slam_toolbox,
  turtlebot3, turtlebot3_simulations
- export TURTLEBOT3_MODEL=waffle

## Uso

### 1. Lanzar la simulación
\`\`\`bash
ros2 launch ./launch/turtlebot3_house_precise_delayed.launch.py
\`\`\`

### 2. Navegación autónoma (con el mapa ya generado)
\`\`\`bash
ros2 launch turtlebot3_navigation2 navigation2.launch.py \
map:=./maps/mi_mapa_casa_definicion_alta.yaml \
params_file:=./params/waffle_custom.yaml
\`\`\`

### 3. (Opcional) Generar el mapa desde cero
\`\`\`bash
ros2 launch slam_toolbox online_async_launch.py \
slam_params_file:=./params/slam_params_custom.yaml
\`\`\`

## Autor
Ivan Rony Condori Inquilla — Universidad Nacional del Altiplano — Curso: Robótica
