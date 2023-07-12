Отрекдактируйте путь к serial порту в файле `booblik/booblik/ping.py`
``` python
self.config = PingConfig(
  '/dev/ttyUSB0', #вставьте порт к которому подключен эхолот
  115200,
  500,
  1490
)
```
Запустите ноду
```
ros2 run booblik ping
``` 
Проверка получения данных в rqt
![image](https://github.com/Bogdanov-am/vrp/assets/51376798/caa64ef1-3e0f-422c-9c40-fe954ad50017)
