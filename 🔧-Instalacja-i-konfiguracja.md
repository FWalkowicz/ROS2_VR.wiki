1. Instalacja ROS2 Humble

Instrukcja instalacji znajduje się w oficjalnej dokumentacji [ROS2](https://docs.ros.org/en/humble/Installation.html).
Po instalacji pamiętaj o dodaniu do .bashrc/.zshrc:
```
source /opt/ros/humble/setup.bash
```

2. Instalacja Unity
Zainstaluj [Unity Hub](https://unity.com/download). Przez Unity Hub zainstaluj wersję 6000.1.2f1. W Unity dodaj następujące moduły:

- Linux Build Support
- WebGL Build Support 
- XR Plugin Management

3. Konfiguracja ROS2 workspace

Stwórz wokspace:
```
mkdir -p ~/vr_ros2_ws/
cd ~/vr_ros2_ws
```
Sklonuj repo:
```
git clone <repo_with_moveo_or_interfaces>
```
Zbuduj paczki ROS2:
```
colcon build
source install/setup.bash
```