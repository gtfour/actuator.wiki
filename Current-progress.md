Тут я вкратце опишу что есть и что работает из всего этого нафантанированного бреда:

## Client(агент):

**/actuator/client/src/client/chaser.go** - Здесь вы можете следить за состоянием выбранной директории или файла. Уровень вложенности изменений не имеет значения. Информация об изменении отправляется на application-сервер. Также слушаются сообщения с application-сервера.


**/actuator/client/src/client/test_cuda*** - тут я играюсь с парсерами 

## Wengine(application-сервер):

**/actuator/wengine/src/wengine/wengine.go** - это обычный веб-сервер на основе gin-gonic. Тут есть стандартные урл для аутентификации и получения списка моих дашбоардов.

**/actuator/wengine/src/wengine/dbsync.go** - заполнение базы mongoDb пользовательскими данными.

**/actuator/wengine/src/wengine/test_activa.go** - создание таска и запись его в mongodb.


## Wapour(web-сервер):


**/actuator/wapour/src/wapour/wapour.go** - обычный веб-сервер. Логины, логауты и т.д. Была сделана попытка отдачи всей инфа через json.
