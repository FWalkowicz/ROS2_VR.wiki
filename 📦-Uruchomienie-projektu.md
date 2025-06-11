# Część Unity
Upewnij się że masz wtyczkę [ROS-TCP-Connector](https://github.com/Unity-Technologies/ROS-TCP-Connector), w zakładce `Robotics` powinieneś widzieć sekcję z ROS2 connector, po której kliknięciu pokaże Ci się następujące okienko:

![Screenshot from 2025-06-11 21-08-07](https://github.com/user-attachments/assets/15fa5df0-7a94-4d47-80cb-6a488d10cc4f)


# Część ROS2
Żeby następowała komunikacja pomiędzy ROS2 a Unity należy uruchomić:
```
ros2 run ros_tcp_endpoint default_server_endpoint
```
Powinno pokazać się że zaczęto serwer:

![image](https://github.com/user-attachments/assets/406807c9-257e-4c59-bf93-c2a446ef0a11)
