Тут я вкратце опишу что есть и что работает из всего этого нафантанированного бреда:

## Client(агент):

**/actuator/client/src/client/chaser.go** - Здесь вы можете следить за состоянием выбранной директории или файла. Уровень вложенности изменений не имеет значения. Информация об изменении отправляется на application-сервер. Также слушаются сообщения с application-сервера.


**/actuator/client/src/client/test_cuda*** - тут я играюсь с парсерами 

## Wengine(application-сервер):

**/actuator/wengine/src/wengine/wengine.go**