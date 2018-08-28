- Кнопку можно выключить и тогда она не будет реагировать на нажатие
- Состояние кнопки не сохраняется при перезагрузке 

## Нажатие на кнопку  при подключенном mqtt
#### Включение  
` Topic /home/room1/socket/sonoff-s20/relay/status`

`Message  {"status":"1","activated":"0"} `
#### Выключение
` Topic /home/room1/socket/sonoff-s20/relay/status`  

`Message  {"status":"0","activated":"0"}`

## Управление  кнопкой
## Запрос
`/button`

## Параметры 
- status 0 - OFF 1 - ON

## Например
### (Уровень устройства)
#### Включение 
``` Topic /home/room1/socket/sonoff-s20/button ```

``` Message {"status":"1"} ```

#### Ответ
``` Topic /home/room1/socket/sonoff-s20/button/status ```
   
``` Message {"status":"1","activated":"2"} ```

#### Выключение
``` Topic /home/room1/socket/sonoff-s20/button  ```    

``` Message {"status":"0"} ```

#### Ответ
``` Topic /home/room1/socket/sonoff-s20/button/status  ```

``` Message {"status":"0","activated":"2"} ```

### (Уровень комнаты)
#### Включение 
``` Topic /home/room1/sonoff-s20/button ``` 
  
``` Message {"status":"1"} ```

#### Ответ
``` Topic /home/room1/socket/sonoff-s20/button/status ```

``` Message {"status":"1","activated":"2"} ```

#### Выключение 
``` Topic /home/room1/sonoff-s20/button ```     

``` Message {"status":"0"} ```

#### Ответ 
``` Topic /home/room1/socket/sonoff-s20/button/status ``` 
  
``` Message {"status":"0","activated":"2"} ```

###  (Уровень дома)
#### Включение 
```Topic /home/sonoff-s20/button ``` 
  
``` Message {"status":"1"}```

#### Ответ 
``` Topic /home/room1/socket/sonoff-s20/button/status ``` 

``` Message {"status":"1","activated":"2"} ```

#### Выключение
` Topic /home/sonoff-s20/button  `

``` Message {"status":"0"} ```

#### Ответ 
` Topic /home/room1/socket/sonoff-s20/button/status  `

` Message {"status":"0","activated":"2"} `
