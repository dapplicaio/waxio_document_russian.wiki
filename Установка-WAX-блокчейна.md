GitHub Хранилище исходного кода  WAX блокчейна загружается в каталог **wax-blockchain**. Процесс загрузки и сборки может занять от нескольких минут до нескольких часов, в зависимости от вашего интернет-соединения, операционной системы и технических характеристик оборудования.

Чтобы загрузить репозиторий исходного кода блокчейна WAX:

1. Из командной строки клонируйте репозиторий Git.

`git clone https://github.com/worldwide-asset-exchange/wax-blockchain.git`

2. Измените каталог на wax-blockchain.

`cd wax-blockchain`

3. Обновите подмодули Git.

`git submodule update --init --recursive`

## Создайте блокчейн WAX
Если вы используете наши образы Docker, вам **не** нужно выполнять эти шаги.

Чтобы создать блокчейн WAX из исходного кода, вы можете использовать следующие шаги. Если у вас установлена предыдущая версия, сначала вам нужно удалить ее. Обратитесь к разделу "[Деинсталлировать WAX](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%94%D0%B5%D0%B8%D0%BD%D1%81%D1%82%D0%B0%D0%BB%D0%BB%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D1%82%D1%8C-WAX)" для получения дополнительной информации.

> **Важное замечание:** Обратитесь к разделу "[Известные проблемы](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%98%D0%B7%D0%B2%D0%B5%D1%81%D1%82%D0%BD%D1%8B%D0%B5-%D0%BF%D1%80%D0%BE%D0%B1%D0%BB%D0%B5%D0%BC%D1%8B)", если вы столкнулись с проблемой при сборке или использовали вместо этого наши [образы Docker](https://github.com/dapplicaio/waxio_document_russian/wiki/P%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE-%D0%BF%D0%BE-%D0%B1%D1%8B%D1%81%D1%82%D1%80%D0%BE%D0%BC%D1%83-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA%D1%83-Docker) (рекомендуется). Сборка из источника не поддерживается.

1. Запустите скрипт сборки и установите каталог установки.

`./wax_build.sh -i ~/wax-blockchain`

> **Примечание:** Действия в этому пункте устанавливают [Блокчейн Инструменты](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%91%D0%BB%D0%BE%D0%BA%D1%87%D0%B5%D0%B9%D0%BD-%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B) в каталог **wax-blockchain/bin**.

2. Установите WAX в каталог, который вы указали в шаге 4.

`./wax_install.sh`

3. Необязательный. Добавьте каталог блокчейн инструментов к своему пути.

`echo "export PATH=~/wax-blockchain/bin:$PATH" >> ~/.bashrc && source ~/.bashrc`

## Что дальше?
***
[**Проверка установки WAX блокчейна**](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%9F%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B8-WAX-%D0%B1%D0%BB%D0%BE%D0%BA%D1%87%D0%B5%D0%B9%D0%BD%D0%B0)
***






