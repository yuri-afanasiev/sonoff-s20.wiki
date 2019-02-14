## Запрос
`/relay`

## Параметры 
- status 0 - OFF 1 - ON

## Например
### activated - откуда было выполнено действие:
- 0-Кнопка
- 1-Web
- 2-Mqtt
### (Уровень устройства)
#### Включение
`Topic /home/room1/socket/sonoff-s20/relay`

`Message  {"status":"1"}`
#### Ответ 
` Topic /home/room1/socket/sonoff-s20/relay/status `

`Message  {"status":"1","activated":"2"}`
#### Выключение
`Topic /home/room1/socket/sonoff-s20/relay  `

`Message  {"status":"0"}`
#### Ответ 
`Topic /home/room1/socket/sonoff-s20/relay/status  `

` Message  {"status":"0","activated":"2"}`

### (Уровень комнаты)
- На команды реагируют все выключатели которые находятся в комнате
#### Включение
` Topic /home/room1/sonoff-s20/relay `

` Message  {"status":"1"}`
#### Ответ
` Topic /home/room1/socket/sonoff-s20/relay/status  `

` Message  {"status":"1","activated":"2"}`
#### Выключение
` Topic /home/room1/sonoff-s20/relay `   

` Message  {"status":"0"}`
#### Ответ
`Topic /home/room1/socket/sonoff-s20/relay/status`

` Message  {"status":"0","activated":"2"}`

### (Уровень дома)
- На команды реагируют все выключатели которые находятся в доме
#### Включение  
` Topic /home/sonoff-s20/relay`

` Message  {"status":"1"}`
#### Ответ 
`Topic /home/room1/socket/sonoff-s20/relay/status ` 

` Message  {"status":"1","activated":"2"}`
#### Выключение 
`Topic /home/sonoff-s20/relay `      

`Message  {"status":"0"}`
#### Ответ 
` Topic /home/room1/socket/sonoff-s20/relay/status  `

` Message  {"status":"0","activated":"2"}`