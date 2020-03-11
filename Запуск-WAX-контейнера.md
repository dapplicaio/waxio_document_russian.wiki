Чтобы запустить Docker образ waxteam/dev:

1. Установите [Docker](https://www.docker.com/get-started) (если вы этого еще не сделали).
> **Пользователи Linux:** рекомендуется настроить Docker для работы без sudo, чтобы использовать все наши сценарии **make** с поддержкой Docker. Обратитесь к разделу «[Действия после установки для Linux](https://docs.docker.com/install/linux/linux-postinstall/)» для получения дополнительной информации.

2. Создайте новый каталог с именем **wax**. Вы можете использовать эту папку для хранения исходного кода WAX блокчейна, образцов и каталога ваших смарт-контрактов WAX.

3. Из командной строки запустите контейнеры WAX в интерактивном режиме и предоставьте общий доступ к каталогу wax вашего хоста.

**Linux**

`docker run -it --name waxdev -v /c/wax:/wax waxteam/dev bash`

`docker run -it --name waxcdt -v /c/wax:/wax waxteam/cdt bash`

**Windows 10**

`docker run -it --name waxdev -v c:\wax:/wax waxteam/dev bash`

`docker run -it --name waxcdt -v c:\wax:/wax waxteam/cdt bash`

Введение в консоль что-то похожее на:

`root@b6e444e3cc33:/#`

Теперь у вас должен быть запущенный контейнер с активным сеансом bash . Вы можете использовать эту сессию bash, чтобы следовать нашим руководствам и учебникам по быстрому старту.

## Что дальше?
***
[**Команды запуска**](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%9A%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4%D1%8B-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA%D0%B0)
***


