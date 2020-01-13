WAX-CDT предоставляет каталог **wax-cdt/examples**, в который входят следующие примеры смарт-контрактов:

* Hello World
* Пример multi_index
* Пример встроенной транзакции

Каждый проект включает в себя два файла **CMakeLists.txt**: один в корневом каталоге проекта, а другой в каталоге проектов **src**. Вы можете использовать эти файлы для автоматической генерации файлов WASM и ABI для примеров проектов.

В этом руководстве вы узнаете, как использовать сценарии **make** для создания примера Hello World.

> **Примечание:** Эти образцы были созданы с помощью **eosio-init** (часть набора инструментов "[Опции WAX-CDT](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%9E%D0%BF%D1%86%D0%B8%D0%B8-WAX-CDT)"). Обратитесь к разделу «[Создание смарт-контракта](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D1%81%D0%BC%D0%B0%D1%80%D1%82-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%B0%D0%BA%D1%82%D0%B0)», чтобы настроить эти сценарии для ваших смарт-контрактов.

## Скомпилируйте Hello World

Чтобы скомпилировать пример Hello World:

1. From the command line, navigate to **wax-cdt/examples/hello**.

`cd wax-cdt/examples/hello`

2. Создайте каталог **build**.

`mkdir build`

> **Примечание:** По умолчанию eosio-init создает каталог **build**. Поскольку этот каталог пуст, он не загружен в Git. Если вы используете eosio-init для [Создания смарт-контракта](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D1%81%D0%BC%D0%B0%D1%80%D1%82-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%B0%D0%BA%D1%82%D0%B0), вы сможете пропустить этот шаг.

3. Перейдите в каталог **build**

`cd build`

4. Инициализируйте **cmake** из каталога **wax-cdt/examples/hello**, чтобы записать необходимые файлы сборки в каталог **build**.

`cmake ..`

Консоль выведет следующие задачи сборки:

    -- The C compiler identification is GNU 7.4.0
    -- The CXX compiler identification is GNU 7.4.0
    -- Check for working C compiler: /usr/bin/cc
    -- Check for working C compiler: /usr/bin/cc -- works
    -- Detecting C compiler ABI info
    -- Detecting C compiler ABI info - done
    -- Detecting C compile features
    -- Detecting C compile features - done
    -- Check for working CXX compiler: /usr/bin/c++
    -- Check for working CXX compiler: /usr/bin/c++ -- works
    -- Detecting CXX compiler ABI info
    -- Detecting CXX compiler ABI info - done
    -- Detecting CXX compile features
    -- Detecting CXX compile features - done
    -- Setting up Eosio Wasm Toolchain 1.6.1 at /usr/local/eosio.cdt
    CMake Warning (dev) in CMakeLists.txt:
      No cmake_minimum_required command is present.  A line of code such as

        cmake_minimum_required(VERSION 3.10)

      should be added at the top of the file.  The version specified may be lower
      if you wish to support older CMake versions for this project.  For more
      information run "cmake --help-policy CMP0000".
    This warning is for project developers.  Use -Wno-dev to suppress it.

    -- Configuring done
    -- Generating done
    -- Build files have been written to: waxblockchain/wax-blockchain/wax-cdt/examples/hello/build

5. Сборка скриптов.

`make`

Консоль выведет следующие задачи сборки:

    [  5%] Performing build step for 'hello_project'
    [100%] Built target hello
    [ 11%] No install step for 'hello_project'
    [ 16%] No test step for 'hello_project'
    [ 22%] Completed 'hello_project'
    [ 50%] Built target hello_project
    [ 55%] Performing configure step for 'hello_tests_project'

Создайте сценарии. Теперь вы сможете найти файлы **hello.wasm** и **hello.abi** в каталоге **build/hello**.

## Что дальше?
***
[**Инструменты сборки WAX-CDT**](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8-WAX-CDT)
***

