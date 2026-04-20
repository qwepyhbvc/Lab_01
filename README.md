# Laboratory Work I
## Отчёт по первой лабораторной работе

Данная лабораторная работа посвящена изучению утилит для разработки проектов.

## Tutorial

### 1. Настройка переменных окружения

Задаём переменные для работы с нашим аккаунтом на GitHub, а также создаём псевдоним для команды `edit`. В качестве редактора был выбран `nano`:

```bash
$ export GITHUB_USERNAME=wowtt
$ export GIST_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxx # здесь был сохранённый токен
$ alias edit=nano
```

### 2. Создание рабочей директории

Создаем рабочую папку внутри каталога текущего пользователя и переходим туда, затем проверяем рабочий каталог командой `pwd`. Далее возвращаемся назад на уровень вверх с помощью команды `cd ..` и также проверяем рабочий каталог командой `pwd`:

```bash
$ mkdir -p ${GITHUB_USERNAME}/workspace
$ cd ${GITHUB_USERNAME}/workspace
$ pwd
/home/wowtt/wowtt/workspace
$ cd ..
$ pwd
/home/wowtt/wowtt
```

В моём случае сначала был вывод: `/home/wowtt/wowtt/workspace`, а потом: `/home/wowtt/wowtt`. Остаёмся в этом каталоге.

### 3. Создание структуры подпапок

Создаем структуру подпапок для разделения задач, проектов и отчетов. Затем переходим обратно в рабочую директорию:

```bash
$ mkdir -p workspace/tasks/
$ mkdir -p workspace/projects/
$ mkdir -p workspace/reports/
$ cd workspace
$ pwd
-> /home/wowtt/wowtt/workspace
```

### 4. Установка Node.js

При попытке загрузить Node.js с помощью `wget` возникли проблемы с DNS:

```bash
$ wget https://nodejs.org/dist/v6.11.5/node-v6.11.5-linux-x64.tar.xz
--2026-03-08 16:49:29--  https://nodejs.org/dist/v6.11.5/node-v6.11.5-linux-x64.tar.xz
Resolving nodejs.org (nodejs.org)... failed: Temporary failure in name resolution.
wget: unable to resolve host address ‘nodejs.org’
```

Аналогичная проблема наблюдалась и при использовании `curl`. В связи с временными проблемами с разрешением имён было принято решение скачать архив альтернативным способом.

**Решение:** Архив был скачан вручную через браузер с официального сайта Node.js, после чего перемещён в рабочую директорию (путь мы получили с помощью pwd).

Далее производим распаковку архива и очистку:

```bash
# Проверяем, что архив на месте
$ ls -la node-v6.11.5-linux-x64.tar.xz
-rw-r--r-- 1 wowtt wowtt 8789204 Mar 8 16:30 node-v6.11.5-linux-x64.tar.xz

# Распаковываем архив
$ tar -xf node-v6.11.5-linux-x64.tar.xz

# Удаляем архив
$ rm -rf node-v6.11.5-linux-x64.tar.xz

# Переименовываем распакованную директорию для удобства
$ mv node-v6.11.5-linux-x64 node
```

Посмотрим список файлов в установленной директории Node.js, чтобы убедиться, что всё распаковалось верно:

```bash
$ ls node/bin
node    npm    npx
```

### 5. Настройка PATH для Node.js

Проверим текущее значение переменной PATH:

```bash
$ echo ${PATH}
.../snap/bin
```

Изменяем пути для доступности Node.js, добавляя директорию с бинарниками Node.js в PATH:

```bash
$ export PATH=${PATH}:`pwd`/node/bin
$ echo ${PATH}
.../home/wowtt/wowtt/workspace/node/bin
```

### 6. Создание скрипта активации

Создаём скрипт активации, который будет добавлять путь к Node.js в переменную PATH при каждом запуске:

```bash
$ mkdir scripts
$ cat > scripts/activate<<EOF
>export PATH=\${PATH}:`pwd`/node/bin
>EOF
```

Проверим содержимое созданного скрипта:

```bash
$ cat scripts/activate
export PATH=${PATH}:/home/wowtt/wowtt/workspace/node/bin
```

Активируем скрипт:

```bash
$ source scripts/activate
```

Проверим, что Node.js теперь доступен глобально:

```bash
$ node --version
v6.11.5
$ npm --version
3.10.10
```

### 7. Установка gist (возникли проблемы)

Устанавливаем пакет `gist` с помощью RubyGems. Перед этим убедимся, что Ruby установлен:

```bash
$ sudo apt update
$ sudo apt install ruby
$ ruby --version
ruby 3.2.3 (2024-01-18 revision 52bb2ac0a6) [x86_64-linux-gnu]
$ gem --version
3.4.20
```

Теперь устанавливаем gist:

```bash
$ sudo gem install gist
Fetching gist-6.0.0.gem
Successfully installed gist-6.0.0
Parsing documentation for gist-6.0.0
Installing ri documentation for gist-6.0.0
Done installing documentation for gist after 0 seconds
1 gem installed
```

### 8. Сохранение токена

Назначаем специальные права доступа и помещаем токен в защищённый файл, так как без него невозможно отправлять данные на сервер GitHub:

```bash
$ (umask 0077 && echo ${GIST_TOKEN} > ~/.gist)
```

Проверим, что файл создан с правильными правами доступа:

```bash
$ ls -la ~/.gist
-rw------- 1 wowtt wowtt 1 Mar  9 16:39 /home/wowtt/.gist
```

## Выводы

В ходе выполнения лабораторной работы мы:

1. Познакомились с основными утилитами для разработки проектов
2. Научились работать с переменными окружения и настраивать PATH
3. Освоили установку и настройку Node.js вручную из скачанного архива
4. Научились решать проблемы с сетевым доступом альтернативными методами
5. Закрепил навыки работы с командной строкой и основными командами Linux

Были изучены следующие команды:

| Команда | Назначение |
|---------|------------|
| `export` | установка переменных окружения |
| `mkdir` | создание директорий |
| `cd`, `pwd` | навигация по файловой системе |
| `tar` | распаковка архивов |
| `rm` | удаление файлов |
| `mv` | перемещение/переименование файлов |
| `source` | выполнение скриптов в текущей оболочке |
| `gem` | установка Ruby-пакетов |
| `gist` | публикация данных на GitHub |

## Используемые ссылки и материалы

- [Unix Commands](https://en.wikipedia.org/wiki/List_of_Unix_commands)
- [Package Managers](https://en.wikipedia.org/wiki/Package_manager)
- [Node.js официальный сайт](https://nodejs.org/)
- [Node.js archive downloads](https://nodejs.org/dist/)
- [RubyGems](https://rubygems.org/)
- [GitHub Gist](https://gist.github.com/)

# Laboratory Work I - Homework

## 1. Скачивание библиотеки boost
```bash
$ cd ~
$ wget https://sourceforge.net/projects/boost/files/boost/1.69.0/boost_1_69_0.tar.gz
$ wget -o wget.log https://sourceforge.net/projects/boost/files/boost/1.69.0/boost_1_69_0.tar.gz
$ cat wget.log
--2026-03-10 15:30:01--  https://sourceforge.net/projects/boost/files/boost/1.69.0/boost_1_69_0.tar.gz
Resolving sourceforge.net... 172.64.80.120
Connecting to sourceforge.net|172.64.80.120|:443... connected.
HTTP request sent, awaiting response... 301 Moved Permanently
Location: https://sourceforge.net/projects/boost/files/boost/1.69.0/boost_1_69_0.tar.gz/ [following]
...
Length: 117482920 (112M) [application/x-gzip]
Saving to: ‘boost_1_69_0.tar.gz’

boost_1_69_0.tar.gz 100%[===================>] 112.03M  10.2MB/s   in 13s

2026-03-10 15:30:16 (8.62 MB/s) - ‘boost_1_69_0.tar.gz’ saved [117482920/117482920]
```

## 2. Разархивирование в директорию ~/boost_1_69_0
```bash
$ tar -xzf boost_1_69_0.tar.gz
```

## 3. Подсчет количества файлов в директории ~/boost_1_69_0 не включая вложенные директории
```bash
$ cd ~/boost_1_69_0
$ find . -maxdepth 1 -type f | wc -l
12
```

## 4. Подсчет количества файлов в директории ~/boost_1_69_0 включая вложенные директории
```bash
$ find . -type f | wc -l
61191
```

## 5. Подсчет количества заголовочных файлов, .cpp файлов и остальных

**Заголовочные файлы (.h, .hpp, .hxx):**
```bash
$ find . -type f \( -name "*.h" -o -name "*.hpp" -o -name "*.hxx" \) | wc -l
15208
```

**.cpp файлы:**
```bash
$ find . -type f -name "*.cpp" | wc -l
13774
```

**Остальные файлы:**
```bash
$ find . -type f ! \( -name "*.h" -o -name "*.hpp" -o -name "*.hxx" -o -name "*.cpp" \) | wc -l
32209
```

## 6. Поиск полного пути до файла any.hpp внутри библиотеки boost
```bash
$ find $(pwd) -name "any.hpp" -type f

/home/wowtt/wowtt/boost/BB/boost_1_69_0/boost/fusion/algorithm/query/any.hpp
/home/wowtt/wowtt/boost/BB/boost_1_69_0/boost/fusion/algorithm/query/detail/any.hpp
/home/wowtt/wowtt/boost/BB/boost_1_69_0/boost/fusion/include/any.hpp
/home/wowtt/wowtt/boost/BB/boost_1_69_0/boost/hana/fwd/any.hpp
/home/wowtt/wowtt/boost/BB/boost_1_69_0/boost/hana/any.hpp
/home/wowtt/wowtt/boost/BB/boost_1_69_0/boost/xpressive/detail/utility/any.hpp
/home/wowtt/wowtt/boost/BB/boost_1_69_0/boost/proto/detail/any.hpp
/home/wowtt/wowtt/boost/BB/boost_1_69_0/boost/any.hpp
/home/wowtt/wowtt/boost/BB/boost_1_69_0/boost/spirit/home/support/algorithm/any.hpp
/home/wowtt/wowtt/boost/BB/boost_1_69_0/boost/type_erasure/any.hpp
```

## 7. Поиск всех файлов, где упоминается последовательность boost::asio
```bash
$ grep -r "boost::asio" . > grep_all.log 2>&1
$ grep -r -l "boost::asio" . 2>/dev/null | wc -l
1764
$ head -20 grep_all.log
[indexterm2 consume..basic_flat_buffer]sume]t_buffer;
[indexterm2 operator=..basic_flat_buffer]operator=]uffer;
[heading Description] to the next layer. timeout_socket.next_layer [*next_layer]]]r]]]imeout_socket]]]
./libs/beast/doc/qbk/reference.qbk:Regardless of whether the asynchronous operation completes immediately or not, the handler will not be invoked from within this function. Invocation of the handler will be performed in a manner equivale] ]]o using boost::asio::io\_context::post().
./libs/beast/doc/qbk/reference.qbk:Regardless of whether the asynchronous operation completes immediately or not, the handler will not be invoked from within this function. Invocation of the handler will be performed in a manner equivale] ]]o using boost::asio::io\_context::post().
[indexterm2 protocol_type..basic_timeout_socket]tocol_type]rotocol >;
./libs/beast/doc/qbk/reference.qbk:      boost::asio::post(
./libs/beast/doc/qbk/reference.qbk:              boost::asio::error::operation_aborted, 0));
./libs/beast/doc/qbk/reference.qbk:The use-case for this class is different than that of the `boost::asio::buffered_readstream`. It is designed to facilitate the use of `boost::asio::read_until`, and to allow buffers acquired during detection of handshakes to be made transparently available to callers. A hypothetical implementation of the buffered version of `boost::asio::ssl::stream::async_handshake` could make use of this wrapper.
./libs/beast/doc/qbk/reference.qbk:* Transparently leave untouched input acquired in calls to `boost::asio::read_until` behind for subsequent callers.
./libs/beast/doc/qbk/reference.qbk:          boost::asio::read_until(
./libs/beast/doc/qbk/reference.qbk:Regardless of whether the asynchronous operation completes immediately or not, the handler will not be invoked from within this function. Invocation of the handler will be performed in a manner equivale] ]]o using `boost::asio::io_context::post`.
./libs/beast/doc/qbk/reference.qbk:Regardless of whether the asynchronous operation completes immediately or not, the handler will not be invoked from within this function. Invocation of the handler will be performed in a manner equivale] ]]o using `boost::asio::io_context::post`.
./libs/beast/doc/qbk/reference.qbk:If every buffer sequence in the view is a [*MutableBufferSequence], then `value_type` will be `boost::asio::mutable_buffer`. Otherwise, `value_type` will be `boost::asio::const_buffer`.
[heading Description]nst& buffers);utable_buffer_sequence< BufferSequence >::value, boost::asio::mutable_buffer, boost::asio::const_buffer >::type
````[''''&raquo;''' [link beast.ref.boost__beast__buffers_prefix.overload1 more...]]``
````[''''&raquo;''' [link beast.ref.boost__beast__buffers_prefix.overload2 more...]]``
[heading Description]t_buffer buffer);beast/core/buffers_prefix.hpp]
[heading Description]ble_buffer buffer);ast/core/buffers_prefix.hpp]
[section:boost__beast__buffers_suffix buffers_suffix]]convertible< typename std::iterator_traits< iter_type >::value_type, boost::asio::mutable_buffer >::value, boost::asio::mutable_buffer, boost::asio::const_buffer >::type;
```

## 8. [Компиляция boost](https://github.com/qwepyhbvc/Lab_01/blob/main/b2_log)

## 9. Перенос скомпилированных статических библиотек в ~/boost-libs
```bash
$ mkdir ~/boost-libs
$ cp stage/lib/*.a ~/boost-libs/
```

## 10. Подсчет занимаемого дискового пространства каждым файлом
```bash
$ cd ~/boost-libs
wowtt@LAPTOP-78USCNFN:~/boost-libs$ ls
libboost_atomic.a     libboost_filesystem.a  libboost_math_tr1l.a             libboost_stacktrace_basic.a
libboost_chrono.a     libboost_graph.a       libboost_prg_exec_monitor.a      libboost_stacktrace_noop.a
libboost_container.a  libboost_iostreams.a   libboost_program_options.a       libboost_system.a
libboost_context.a    libboost_math_c99.a    libboost_random.a                libboost_test_exec_monitor.a
libboost_contract.a   libboost_math_c99f.a   libboost_regex.a                 libboost_timer.a
libboost_date_time.a  libboost_math_c99l.a   libboost_serialization.a         libboost_unit_test_framework.a
libboost_exception.a  libboost_math_tr1.a    libboost_stacktrace_addr2line.a  libboost_wave.a
libboost_fiber.a      libboost_math_tr1f.a   libboost_stacktrace_backtrace.a  libboost_wserialization.a

$ ls -la --block-size=MB *.a | sort -k5 -rh

-rw-r--r-- 1 wowtt wowtt 5MB Mar 22 14:45 libboost_wave.a
-rw-r--r-- 1 wowtt wowtt 4MB Mar 22 14:45 libboost_regex.a
-rw-r--r-- 1 wowtt wowtt 3MB Mar 22 14:45 libboost_unit_test_framework.a
-rw-r--r-- 1 wowtt wowtt 3MB Mar 22 14:45 libboost_test_exec_monitor.a
-rw-r--r-- 1 wowtt wowtt 3MB Mar 22 14:45 libboost_math_tr1l.a
-rw-r--r-- 1 wowtt wowtt 3MB Mar 22 14:45 libboost_math_tr1f.a
-rw-r--r-- 1 wowtt wowtt 3MB Mar 22 14:45 libboost_math_tr1.a
-rw-r--r-- 1 wowtt wowtt 2MB Mar 22 14:45 libboost_serialization.a
-rw-r--r-- 1 wowtt wowtt 2MB Mar 22 14:45 libboost_program_options.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_wserialization.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_timer.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_system.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_stacktrace_noop.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_stacktrace_basic.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_stacktrace_backtrace.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_stacktrace_addr2line.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_random.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_prg_exec_monitor.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_math_c99l.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_math_c99f.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_math_c99.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_iostreams.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_graph.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_filesystem.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_fiber.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_exception.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_date_time.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_contract.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_context.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_container.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_chrono.a
-rw-r--r-- 1 wowtt wowtt 1MB Mar 22 14:45 libboost_atomic.a

$ ls -la *.a | awk '{print $5 "\t" $9}' | sort -n -r

4695006 libboost_wave.a
3267384 libboost_regex.a
2795154 libboost_math_tr1.a
2763388 libboost_math_tr1l.a
2709544 libboost_math_tr1f.a
2362508 libboost_test_exec_monitor.a
2342156 libboost_unit_test_framework.a
1611512 libboost_program_options.a
1225992 libboost_serialization.a
865128  libboost_graph.a
811770  libboost_wserialization.a
553092  libboost_math_c99.a
473686  libboost_math_c99l.a
457926  libboost_math_c99f.a
423752  libboost_filesystem.a
363834  libboost_iostreams.a
337898  libboost_contract.a
240214  libboost_chrono.a
236194  libboost_fiber.a
217064  libboost_prg_exec_monitor.a
155374  libboost_date_time.a
151024  libboost_container.a
81174   libboost_random.a
54232   libboost_timer.a
23764   libboost_stacktrace_addr2line.a
20576   libboost_context.a
20442   libboost_stacktrace_backtrace.a
13888   libboost_stacktrace_basic.a
2830    libboost_stacktrace_noop.a
2618    libboost_atomic.a
1654    libboost_exception.a
1436    libboost_system.a
```

## 11. Топ-10 самых "тяжелых" файлов
```bash
$ du -sh *.a | sort -rh | head -10

4.5M    libboost_wave.a
3.2M    libboost_regex.a
2.7M    libboost_math_tr1l.a
2.7M    libboost_math_tr1.a
2.6M    libboost_math_tr1f.a
2.3M    libboost_unit_test_framework.a
2.3M    libboost_test_exec_monitor.a
1.6M    libboost_program_options.a
1.2M    libboost_serialization.a
848K    libboost_graph.a

$ for file in $(ls -S *.a | head -10); do size=$(du -h "$file" | cut -f1); echo -e "$size\t$file"; done

4.5M    libboost_wave.a
3.2M    libboost_regex.a
2.7M    libboost_math_tr1.a
2.7M    libboost_math_tr1l.a
2.6M    libboost_math_tr1f.a
2.3M    libboost_test_exec_monitor.a
2.3M    libboost_unit_test_framework.a
1.6M    libboost_program_options.a
1.2M    libboost_serialization.a
848K    libboost_graph.a

```

