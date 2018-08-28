#### Запрос для записи данных
 ```/api  ```
#### Параметры
- ssid   (SSID точки доступа к которой будет подключение) 
- password   (Пароль от точки доступа)
- apssid     (Название точки доступа, которая раздает модуль)
- appassword    (Пароль от точки доступа модуля)
- connection_time   (Время в период которого модуль будет подключаться к сети. В секундах)
- time_reconnect    (Время в период которого модуль будет подключаться к сети, если связь прервалась. После окончание времени модуль раздаст свою точку доступа)
- www_username   (Логин к web-интерфейсу и REST API)
- www_password   (Пароль к web-интерфейсу и REST API)

#### Например 
```api?ssid=&password=&apssid=ESP8266&appassword=12345678&connection_time=30&time_reconnect=600&www_username=admin&www_password=admin```

#### Запрос для чтения данных 
 ``` /config ```

#### Ответ  ```{"ssid":"test","password":"test","apssid":"ESP8266","appassword":"12345678","www_username":"admin","www_password":"admin","connection_time":"30","time_reconnect":"600"}```

