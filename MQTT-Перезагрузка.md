## Запрос
`/reset`
### Например
### (Уровень устройства)
` Topic /home/room1/socket/sonoff-s20/reset   `                  

#### (Уровень комнаты)
`Topic /home/room1/sonoff-s20/reset`

#### (Уровень дома)
- Перезагружаются устройства только sonoff-s20

`Topic /home/sonoff-s20/reset`

#### Ответ 
` Topic /home/room1/socket/sonoff-s20/reset/status`

` Message {"status":"1"}`