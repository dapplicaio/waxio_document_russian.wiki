[Docker](https://www.docker.com/) - это контейнерная платформа, похожая на виртуальную машину. Docker позволяет запускать программное обеспечение, приложения и даже операционные системы, такие как Ubuntu, из изолированной среды. Обратитесь к руководству [Docker's Overview](https://www.docker.com/why-docker), чтобы узнать больше.

Наши образы Docker для разработки и эксплуатации обеспечивают быстрый и простой способ запуска блокчейна WAX за считанные минуты. Вы также можете использовать образы Docker для создания и развертывания смарт-контрактов.

Использование нашей среды Docker дает следующие преимущества:
* Добавляет удобство и скорость Вашей разработки
* Устраняет необходимость управлять исходным кодом
* Устраняет необходимость соответствовать требованиям [поддерживаемых операционных систем](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%9F%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B8%D0%B2%D0%B0%D0%B5%D0%BC%D1%8B%D0%B5-%D0%BE%D0%BF%D0%B5%D1%80%D0%B0%D1%86%D0%B8%D0%BE%D0%BD%D0%BD%D1%8B%D0%B5-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B)
* Не перезаписывает существующую установку EOSIO
* Упрощает обновление и опробование новых функций
* Упрощает переключение между средой эксплуатации и средой разработки

## Что включено
Ниже приведен список наших основных образов Docker. Полный список можно найти в [waxteam - Docker репозитории](https://hub.docker.com/u/waxteam).

### [waxteam/dev](https://hub.docker.com/r/waxteam/dev)
Этот образ **разработки** включает в себя все необходимое для запуска и запуска блокчейна WAX. Этот образ можно использовать для запуска узла WAX, создания локальной среды разработки, а также для создания и компиляции смарт-контрактов с использованием [инструментария разработки контрактов WAX (WAX CDT)](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%80%D0%B8%D0%B9-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B8-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%B0%D0%BA%D1%82%D0%BE%D0%B2-WAX-(WAX-CDT))

### [waxteam/cdt](https://hub.docker.com/r/waxteam/cdt)
Используйте этот образ для создания и составления смарт-контрактов, используя [инструментарий разработки контрактов WAX (WAX CDT)](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%80%D0%B8%D0%B9-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B8-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%B0%D0%BA%D1%82%D0%BE%D0%B2-WAX-(WAX-CDT)). Этот образ **не позволяет** вам запускать WAX-узел или использовать [Блокчейн инструменты](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%91%D0%BB%D0%BE%D0%BA%D1%87%D0%B5%D0%B9%D0%BD-%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B).

### [waxteam/production](https://hub.docker.com/r/waxteam/production)
Рекомендуется использовать наши [эксплуатационные образы Docker](https://hub.docker.com/r/waxteam/production), чтобы запустить эксплуатационный узел. Обратитесь к ["Запуск узла WAX"](https://github.com/worldwide-asset-exchange/wax-blockchain/tree/develop/samples/mainnet) для получения дополнительной информации.

## Что дальше?
***
[**Запустите WAX-контейнер**](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%97%D0%B0%D0%BF%D1%83%D1%81%D0%BA-WAX-%D0%BA%D0%BE%D0%BD%D1%82%D0%B5%D0%B9%D0%BD%D0%B5%D1%80%D0%B0)
***
