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

## 8. Компиляция boost
```bash
$ wget https://archives.boost.io/release/1.85.0/source/boost_1_85_0.tar.gz
$ tar -xzf boost_1_85_0.tar.gz
$ cd boost_1_85_0
$ ./bootstrap.sh --prefix=~/boost-build
$ ./b2

/очень много строчек
очень долго ждём/

wowtt@LAPTOP-78USCNFN:~/wowtt/boost/BB/boost_1_85_0$ ./b2
Performing configuration checks

    - default address-model    : 64-bit [1]
    - default architecture     : x86 [1]

Building the Boost C++ Libraries.


    - compiler supports SSE2   : yes [2]
    - compiler supports SSE4.1 : yes [2]
    - cxx11_static_assert      : yes [2]
    - cxx11_variadic_templates : yes [2]
    - cxx11_decltype           : yes [2]
    - GCC libquadmath and __float128 support : yes [2]
    - cxx11_hdr_ratio          : yes [2]
    - cxx11_template_aliases   : yes [2]
    - cxx11_char16_t           : yes [2]
    - cxx11_char32_t           : yes [2]
    - cxx20_hdr_concepts       : no [2]
    - cxx20_hdr_concepts       : no [3]
    - has std::atomic_ref      : no [2]
    - has -Wl,--no-undefined   : yes [2]
    - has statx                : yes [2]
    - cxx11_rvalue_references  : yes [2]
    - cxx11_scoped_enums       : yes [2]
    - cxx11_noexcept           : yes [2]
    - cxx11_nullptr            : yes [2]
    - cxx11_defaulted_functions : yes [2]
    - cxx11_defaulted_moves    : yes [2]
    - cxx11_deleted_functions  : yes [2]
    - cxx11_function_template_default_args : yes [2]
    - cxx11_final              : yes [2]
    - cxx11_override           : yes [2]
    - has init_priority attribute : yes [2]
    - has stat::st_blksize     : yes [2]
    - has stat::st_mtim        : yes [2]
    - has stat::st_mtimensec   : no [2]
    - has stat::st_mtimespec   : no [2]
    - has stat::st_birthtim    : no [2]
    - has stat::st_birthtimensec : no [2]
    - has stat::st_birthtimespec : no [2]
    - has fdopendir(O_NOFOLLOW) : yes [2]
    - has dirent::d_type       : yes [2]
    - has POSIX *at APIs       : yes [2]
    - has fallocate            : yes [2]
    - cxx11_auto_declarations  : yes [2]
    - cxx11_constexpr          : yes [2]
    - cxx11_hdr_mutex          : yes [2]
    - cxx11_hdr_tuple          : yes [2]
    - cxx11_lambdas            : yes [2]
    - cxx11_thread_local       : yes [2]
    - has_icu builds           : yes [2]
warning: Graph library does not contain MPI-based parallel components.
note: to enable them, add "using mpi ;" to your user-config.jam.
note: to suppress this message, pass "--without-graph_parallel" to bjam.
    - zlib                     : yes
    - bzip2                    : yes
    - lzma                     : no
    - zstd                     : no
    - has_lzma_cputhreads builds : no [2]
    - cxx11_basic_alignas      : yes [2]
    - icu                      : yes [2]
    - iconv (libc)             : yes [2]
    - cxx11_hdr_functional     : yes [2]
    - cxx11_hdr_type_traits    : yes [2]
    - cxx11_range_based_for    : yes [2]
    - cxx11_smart_ptr          : yes [2]
    - lockfree boost::atomic_flag : yes [2]
    - native atomic int32 supported : yes [2]
    - native syslog supported  : yes [2]
    - pthread supports robust mutexes : yes [2]
    - Boost.Regex is header-only : yes [2]
    - compiler supports SSSE3  : yes [2]
    - compiler supports AVX2   : yes [2]
    - gcc visibility           : yes [2]
    - sfinae_expr              : yes [2]
    - cxx11_unified_initialization_syntax : yes [2]
    - cxx11_hdr_initializer_list : yes [2]
    - cxx11_hdr_chrono         : yes [2]
    - cxx11_numeric_limits     : yes [2]
    - cxx11_hdr_array          : yes [2]
    - cxx11_hdr_atomic         : yes [2]
    - cxx11_allocator          : yes [2]
    - cxx11_explicit_conversion_operators : yes [2]
    - cxx14_decltype_auto      : yes [2]
    - cxx14_generic_lambdas    : yes [2]
    - cxx14_return_type_deduction : yes [2]
    - cxx14_variable_templates : yes [2]
    - long double support      : yes [2]
warning: skipping optional Message Passing Interface (MPI) library.
note: to enable MPI support, add "using mpi ;" to user-config.jam.
note: to suppress this message, pass "--without-mpi" to bjam.
note: otherwise, you can safely ignore this message.
    - Has Large File Support   : yes [2]
    - Has attribute init_priority : yes [2]
warning: No python installation configured and autoconfiguration
note: failed.  See http://www.boost.org/libs/python/doc/building.html
note: for configuration instructions or pass --without-python to
note: suppress this message and silently skip all Boost.Python targets
    - std_wstreambuf builds    : yes [2]
    - std_wstreambuf           : yes [2]
    - cxx11_rvalue_references  : yes [4]
    - libbacktrace builds      : yes [2]
    - addr2line builds         : yes [2]
    - WinDbg builds            : no [2]
    - cxx11_rvalue_references  : yes [3]
    - WinDbg builds            : no [3]
    - WinDbgCached builds      : no [2]
    - WinDbgCached builds      : no [3]
    - BOOST_COMP_GNUC >= 4.3.0 : no [2]
    - BOOST_COMP_GNUC >= 4.3.0 : no [4]
    - cxx11_hdr_thread         : yes [2]
    - cxx11_hdr_regex          : yes [2]
    - compiler supports SSE2   : yes [4]
    - compiler supports SSE4.1 : yes [4]
    - cxx11_static_assert      : yes [4]
    - cxx11_variadic_templates : yes [4]
    - cxx11_decltype           : yes [4]
    - GCC libquadmath and __float128 support : yes [4]
    - cxx11_hdr_ratio          : yes [4]
    - cxx11_template_aliases   : yes [4]
    - cxx11_char16_t           : yes [4]
    - cxx11_char32_t           : yes [4]
    - cxx20_hdr_concepts       : no [4]
    - cxx20_hdr_concepts       : no [5]
    - has std::atomic_ref      : no [4]
    - has statx                : yes [4]
    - cxx11_scoped_enums       : yes [4]
    - cxx11_noexcept           : yes [4]
    - cxx11_nullptr            : yes [4]
    - cxx11_defaulted_functions : yes [4]
    - cxx11_defaulted_moves    : yes [4]
    - cxx11_deleted_functions  : yes [4]
    - cxx11_function_template_default_args : yes [4]
    - cxx11_final              : yes [4]
    - cxx11_override           : yes [4]
    - has init_priority attribute : yes [4]
    - has stat::st_blksize     : yes [4]
    - has stat::st_mtim        : yes [4]
    - has stat::st_mtimensec   : no [4]
    - has stat::st_mtimespec   : no [4]
    - has stat::st_birthtim    : no [4]
    - has stat::st_birthtimensec : no [4]
    - has stat::st_birthtimespec : no [4]
    - has fdopendir(O_NOFOLLOW) : yes [4]
    - has dirent::d_type       : yes [4]
    - has POSIX *at APIs       : yes [4]
    - has fallocate            : yes [4]
    - cxx11_auto_declarations  : yes [4]
    - cxx11_constexpr          : yes [4]
    - cxx11_hdr_mutex          : yes [4]
    - cxx11_hdr_tuple          : yes [4]
    - cxx11_lambdas            : yes [4]
    - cxx11_thread_local       : yes [4]
    - has_icu builds           : yes [4]
    - zlib                     : yes [6]
    - bzip2                    : yes [6]
    - lzma                     : no [6]
    - zstd                     : no [6]
    - has_lzma_cputhreads builds : no [4]
    - cxx11_basic_alignas      : yes [4]
    - icu                      : yes [4]
    - iconv (libc)             : yes [4]
    - cxx11_hdr_functional     : yes [4]
    - cxx11_hdr_type_traits    : yes [4]
    - cxx11_range_based_for    : yes [4]
    - cxx11_smart_ptr          : yes [4]
    - lockfree boost::atomic_flag : yes [4]
    - native atomic int32 supported : yes [4]
    - native syslog supported  : yes [4]
    - pthread supports robust mutexes : yes [4]
    - Boost.Regex is header-only : yes [4]
    - compiler supports SSSE3  : yes [4]
    - compiler supports AVX2   : yes [4]
    - gcc visibility           : yes [4]
    - sfinae_expr              : yes [4]
    - cxx11_unified_initialization_syntax : yes [4]
    - cxx11_hdr_initializer_list : yes [4]
    - cxx11_hdr_chrono         : yes [4]
    - cxx11_numeric_limits     : yes [4]
    - cxx11_hdr_array          : yes [4]
    - cxx11_hdr_atomic         : yes [4]
    - cxx11_allocator          : yes [4]
    - cxx11_explicit_conversion_operators : yes [4]
    - cxx14_decltype_auto      : yes [4]
    - cxx14_generic_lambdas    : yes [4]
    - cxx14_return_type_deduction : yes [4]
    - cxx14_variable_templates : yes [4]
    - long double support      : yes [4]
    - Has Large File Support   : yes [4]
    - Has attribute init_priority : yes [4]
    - std_wstreambuf builds    : yes [4]
    - std_wstreambuf           : yes [4]
    - libbacktrace builds      : yes [4]
    - addr2line builds         : yes [4]
    - WinDbg builds            : no [4]
    - cxx11_rvalue_references  : yes [5]
    - WinDbg builds            : no [5]
    - WinDbgCached builds      : no [4]
    - WinDbgCached builds      : no [5]
    - cxx11_hdr_thread         : yes [4]
    - cxx11_hdr_regex          : yes [4]

[1] gcc-13
[2] gcc-13/release/threading-multi/visibility-hidden
[3] gcc-13/release/build-no/threading-multi/visibility-hidden
[4] gcc-13/release/link-static/threading-multi/visibility-hidden
[5] gcc-13/release/build-no/link-static/threading-multi/visibility-hidden
[6] link-static

Component configuration:

    - atomic                   : building
    - charconv                 : building
    - chrono                   : building
    - cobalt                   : building
    - container                : building
    - context                  : building
    - contract                 : building
    - coroutine                : building
    - date_time                : building
    - exception                : building
    - fiber                    : building
    - filesystem               : building
    - graph                    : building
    - graph_parallel           : building
    - headers                  : building
    - iostreams                : building
    - json                     : building
    - locale                   : building
    - log                      : building
    - math                     : building
    - mpi                      : building
    - nowide                   : building
    - program_options          : building
    - python                   : building
    - random                   : building
    - regex                    : building
    - serialization            : building
    - stacktrace               : building
    - system                   : building
    - test                     : building
    - thread                   : building
    - timer                    : building
    - type_erasure             : building
    - url                      : building
    - wave                     : building

...patience...
...patience...
...patience...
...patience...
...patience...
...found 15835 targets...
...updating 1843 targets...
boost-install.generate-cmake-config- bin.v2/libs/filesystem/build/stage/boost_filesystem-config.cmake
boost-install.generate-cmake-config- bin.v2/libs/fiber/build/stage/boost_fiber-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/fiber/build/stage/boost_fiber-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/graph/build/stage/boost_graph-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/graph/build/stage/boost_graph-config-version.cmake
gcc.compile.c++ bin.v2/libs/regex/build/gcc-13/release/threading-multi/visibility-hidden/static_mutex.o
gcc.compile.c++ bin.v2/libs/regex/build/gcc-13/release/threading-multi/visibility-hidden/regex_debug.o
gcc.compile.c++ bin.v2/libs/regex/build/gcc-13/release/threading-multi/visibility-hidden/regex.o
gcc.compile.c++ bin.v2/libs/atomic/build/gcc-13/release/threading-multi/visibility-hidden/find_address_sse41.o
gcc.compile.c++ bin.v2/libs/atomic/build/gcc-13/release/threading-multi/visibility-hidden/find_address_sse2.o
gcc.compile.c++ bin.v2/libs/atomic/build/gcc-13/release/threading-multi/visibility-hidden/lock_pool.o
gcc.link.dll bin.v2/libs/atomic/build/gcc-13/release/threading-multi/visibility-hidden/libboost_atomic.so.1.85.0
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/algo/algorithm.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/algo/round_robin.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/condition_variable.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/barrier.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/algo/shared_work.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/algo/work_stealing.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/fiber.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/future.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/context.o
gcc.compile.asm bin.v2/libs/context/build/gcc-13/release/threading-multi/visibility-hidden/asm/make_x86_64_sysv_elf_gas.o
gcc.compile.asm bin.v2/libs/context/build/gcc-13/release/threading-multi/visibility-hidden/asm/jump_x86_64_sysv_elf_gas.o
gcc.compile.asm bin.v2/libs/context/build/gcc-13/release/threading-multi/visibility-hidden/asm/ontop_x86_64_sysv_elf_gas.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/properties.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/mutex.o
gcc.compile.c++ bin.v2/libs/context/build/gcc-13/release/threading-multi/visibility-hidden/posix/stack_traits.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/recursive_mutex.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/waker.o
In file included from ./boost/context/fiber.hpp:12,
                 from ./boost/fiber/context.hpp:28,
                 from libs/fiber/src/waker.cpp:3:
./boost/context/fiber_fcontext.hpp:52: warning: "__NR_map_shadow_stack" redefined
   52 | #  define __NR_map_shadow_stack 451
      |
In file included from /usr/include/x86_64-linux-gnu/asm/unistd.h:20,
                 from /usr/include/x86_64-linux-gnu/sys/syscall.h:24,
                 from ./boost/fiber/detail/futex.hpp:22,
                 from ./boost/fiber/detail/spinlock_ttas_adaptive_futex.hpp:18,
                 from ./boost/fiber/detail/spinlock.hpp:19,
                 from ./boost/fiber/waker.hpp:8,
                 from libs/fiber/src/waker.cpp:2:
/usr/include/x86_64-linux-gnu/asm/unistd_64.h:368: note: this is the location of the previous definition
  368 | #define __NR_map_shadow_stack 453
      |
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/recursive_timed_mutex.o
gcc.link.dll bin.v2/libs/context/build/gcc-13/release/threading-multi/visibility-hidden/libboost_context.so.1.85.0
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/timed_mutex.o
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/threading-multi/visibility-hidden/codecvt_error_category.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/scheduler.o
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/threading-multi/visibility-hidden/path_traits.o
boost-install.generate-cmake-config-version- bin.v2/libs/filesystem/build/stage/boost_filesystem-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_fiber-1.85.0/boost_fiber-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_fiber-1.85.0/boost_fiber-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_filesystem-1.85.0/boost_filesystem-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_filesystem-1.85.0/boost_filesystem-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_graph-1.85.0/boost_graph-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_graph-1.85.0/boost_graph-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/regex/build/stage/boost_regex-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_regex-1.85.0/boost_regex-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/regex/build/stage/boost_regex-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_regex-1.85.0/boost_regex-config-version.cmake
...on 100th target...
boost-install.generate-cmake-config- bin.v2/libs/graph_parallel/build/stage/boost_graph_parallel-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_graph_parallel-1.85.0/boost_graph_parallel-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/graph_parallel/build/stage/boost_graph_parallel-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_graph_parallel-1.85.0/boost_graph_parallel-config-version.cmake
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/threading-multi/visibility-hidden/portability.o
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/threading-multi/visibility-hidden/exception.o
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/threading-multi/visibility-hidden/path.o
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/threading-multi/visibility-hidden/directory.o
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/threading-multi/visibility-hidden/utf8_codecvt_facet.o
boost-install.generate-cmake-config- bin.v2/libs/iostreams/build/stage/boost_iostreams-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_iostreams-1.85.0/boost_iostreams-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/iostreams/build/stage/boost_iostreams-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_iostreams-1.85.0/boost_iostreams-config-version.cmake
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/threading-multi/visibility-hidden/unique_path.o
gcc.compile.c++ bin.v2/libs/iostreams/build/gcc-13/release/threading-multi/visibility-hidden/file_descriptor.o
gcc.compile.c++ bin.v2/libs/container/build/gcc-13/release/threading-multi/visibility-hidden/dlmalloc.o
gcc.compile.c++ bin.v2/libs/container/build/gcc-13/release/threading-multi/visibility-hidden/global_resource.o
gcc.compile.c++ bin.v2/libs/iostreams/build/gcc-13/release/threading-multi/visibility-hidden/bzip2.o
gcc.compile.c++ bin.v2/libs/container/build/gcc-13/release/threading-multi/visibility-hidden/monotonic_buffer_resource.o
gcc.compile.c++ bin.v2/libs/iostreams/build/gcc-13/release/threading-multi/visibility-hidden/zlib.o
gcc.compile.c++ bin.v2/libs/iostreams/build/gcc-13/release/threading-multi/visibility-hidden/gzip.o
boost-install.generate-cmake-config- bin.v2/libs/json/build/stage/boost_json-config.cmake
gcc.compile.c++ bin.v2/libs/container/build/gcc-13/release/threading-multi/visibility-hidden/unsynchronized_pool_resource.o
boost-install.generate-cmake-config-version- bin.v2/libs/json/build/stage/boost_json-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_json-1.85.0/boost_json-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_json-1.85.0/boost_json-config.cmake
gcc.compile.c++ bin.v2/libs/container/build/gcc-13/release/threading-multi/visibility-hidden/synchronized_pool_resource.o
gcc.compile.c++ bin.v2/libs/iostreams/build/gcc-13/release/threading-multi/visibility-hidden/mapped_file.o
gcc.compile.c++ bin.v2/libs/container/build/gcc-13/release/threading-multi/visibility-hidden/pool_resource.o
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/threading-multi/visibility-hidden/operations.o
gcc.link.dll bin.v2/libs/iostreams/build/gcc-13/release/threading-multi/visibility-hidden/libboost_iostreams.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_iostreams.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_iostreams.so
boost-install.generate-cmake-variant- bin.v2/libs/iostreams/build/gcc-13/release/threading-multi/visibility-hidden/libboost_iostreams-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_iostreams-1.85.0/libboost_iostreams-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/regex/build/gcc-13/release/threading-multi/visibility-hidden/posix_api.o
gcc.link.dll bin.v2/libs/filesystem/build/gcc-13/release/threading-multi/visibility-hidden/libboost_filesystem.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_filesystem.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_filesystem.so
gcc.compile.c++ bin.v2/libs/thread/build/gcc-13/release/threading-multi/visibility-hidden/pthread/once.o
boost-install.generate-cmake-variant- bin.v2/libs/filesystem/build/gcc-13/release/threading-multi/visibility-hidden/libboost_filesystem-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_filesystem-1.85.0/libboost_filesystem-variant-shared.cmake
gcc.link.dll bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/libboost_fiber.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_fiber.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_fiber.so
boost-install.generate-cmake-variant- bin.v2/libs/fiber/build/gcc-13/release/threading-multi/visibility-hidden/libboost_fiber-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/thread/build/gcc-13/release/threading-multi/visibility-hidden/future.o
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_fiber-1.85.0/libboost_fiber-variant-shared.cmake
gcc.compile.c bin.v2/libs/container/build/gcc-13/release/threading-multi/visibility-hidden/alloc_lib.o
In file included from libs/container/src/dlmalloc_ext_2_8_6.c:52,
                 from libs/container/src/alloc_lib.c:24:
In function ‘internal_multialloc_arrays’,
    inlined from ‘boost_cont_multialloc_arrays’ at libs/container/src/dlmalloc_ext_2_8_6.c:1112:13:
libs/container/src/dlmalloc_ext_2_8_6.c:1085:41: warning: iteration 2305843009213693951 invokes undefined behavior [-Waggressive-loop-optimizations]
 1085 |                size = request2size(sizes[i]*element_size);
      |                                         ^
libs/container/src/dlmalloc_2_8_6.c:2231:6: note: in definition of macro ‘request2size’
 2231 |   (((req) < MIN_REQUEST)? MIN_CHUNK_SIZE : pad_request(req))
      |      ^~~
libs/container/src/dlmalloc_ext_2_8_6.c:1083:24: note: within this loop
 1083 |             for(++i; i != next_i; ++i) {
      |                      ~~^~~~~~~~~
gcc.link.dll bin.v2/libs/container/build/gcc-13/release/threading-multi/visibility-hidden/libboost_container.so.1.85.0
gcc.compile.c++ bin.v2/libs/regex/build/gcc-13/release/threading-multi/visibility-hidden/wide_posix_api.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/shared/formatting.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/shared/iconv_codecvt.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/shared/format.o
gcc.link.dll bin.v2/libs/regex/build/gcc-13/release/threading-multi/visibility-hidden/libboost_regex.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_regex.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_regex.so
boost-install.generate-cmake-variant- bin.v2/libs/regex/build/gcc-13/release/threading-multi/visibility-hidden/libboost_regex-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_regex-1.85.0/libboost_regex-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/graph/build/gcc-13/release/threading-multi/visibility-hidden/graphml.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/shared/ids.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/util/default_locale.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/encoding/codepage.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/shared/date_time.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/util/encoding.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/util/info.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/shared/mo_lambda.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/util/locale_data.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/util/codecvt_converter.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/shared/generator.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/icu/codecvt.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/icu/boundary.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/shared/localization_backend.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/icu/conversion.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/icu/time_zone.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/icu/formatters_cache.o
gcc.compile.c++ bin.v2/libs/thread/build/gcc-13/release/threading-multi/visibility-hidden/pthread/thread.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/posix/codecvt.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/shared/message.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/icu/icu_backend.o
...on 200th target...
gcc.link.dll bin.v2/libs/thread/build/gcc-13/release/threading-multi/visibility-hidden/libboost_thread.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_thread.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_thread.so
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/posix/collate.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/posix/converter.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/icu/formatter.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/std/codecvt.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/std/collate.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/std/converter.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/posix/posix_backend.o
gcc.compile.c++ bin.v2/libs/chrono/build/gcc-13/release/threading-multi/visibility-hidden/thread_clock.o
boost-install.generate-cmake-config- bin.v2/libs/locale/build/stage/boost_locale-config.cmake
gcc.compile.c++ bin.v2/libs/chrono/build/gcc-13/release/threading-multi/visibility-hidden/chrono.o
boost-install.generate-cmake-config-version- bin.v2/libs/locale/build/stage/boost_locale-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_locale-1.85.0/boost_locale-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_locale-1.85.0/boost_locale-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/thread/build/stage/boost_thread-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/thread/build/stage/boost_thread-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_thread-1.85.0/boost_thread-config-version.cmake
boost-install.generate-cmake-variant- bin.v2/libs/thread/build/gcc-13/release/threading-multi/visibility-hidden/libboost_thread-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_thread-1.85.0/boost_thread-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_thread-1.85.0/libboost_thread-variant-shared.cmake
boost-install.generate-cmake-config- bin.v2/libs/log/build/stage/boost_log-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_log-1.85.0/boost_log-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/log/build/stage/boost_log-config-version.cmake
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/std/std_backend.o
gcc.compile.c++ bin.v2/libs/chrono/build/gcc-13/release/threading-multi/visibility-hidden/process_cpu_clocks.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/icu/collator.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/util/gregorian.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/icu/date_time.o
gcc.link.dll bin.v2/libs/chrono/build/gcc-13/release/threading-multi/visibility-hidden/libboost_chrono.so.1.85.0
gcc.compile.c++ bin.v2/libs/graph/build/gcc-13/release/threading-multi/visibility-hidden/read_graphviz_new.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/attribute_set.o
gcc.link.dll bin.v2/libs/graph/build/gcc-13/release/threading-multi/visibility-hidden/libboost_graph.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_graph.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_graph.so
boost-install.generate-cmake-variant- bin.v2/libs/graph/build/gcc-13/release/threading-multi/visibility-hidden/libboost_graph-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_graph-1.85.0/libboost_graph-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/icu/numeric.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/attribute_value_set.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/code_conversion.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/process_id.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/attribute_name.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/named_scope.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/process_name.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/severity_level.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/posix/numeric.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/thread_id.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/default_attribute_names.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/global_logger_storage.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/once_block.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/timer.o
gcc.compile.c++ bin.v2/libs/json/build/gcc-13/release/threading-multi/visibility-hidden/src.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/std/numeric.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/thread_specific.o
gcc.link.dll bin.v2/libs/json/build/gcc-13/release/threading-multi/visibility-hidden/libboost_json.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_json.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_json.so
boost-install.generate-cmake-variant- bin.v2/libs/json/build/gcc-13/release/threading-multi/visibility-hidden/libboost_json-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_json-1.85.0/libboost_json-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/timestamp.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/text_ostream_backend.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/record_ostream.o
gcc.link.dll bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/libboost_locale.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_locale.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_locale.so
boost-install.generate-cmake-variant- bin.v2/libs/locale/build/gcc-13/release/threading-multi/visibility-hidden/libboost_locale-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/text_multifile_backend.o
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_locale-1.85.0/libboost_locale-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/permissions.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/event.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/dump.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/threadsafe_queue.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/core.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/trivial.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/spirit_encoding.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/default_sink.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/dump_ssse3.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/dump_avx2.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/exceptions.o
...on 300th target...
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/setup/parser_utils.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/setup/init_from_stream.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/posix/ipc_reliable_message_queue.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/posix/object_name.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/format_parser.o
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_log-1.85.0/boost_log-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/log/build/stage/boost_log_setup-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_log_setup-1.85.0/boost_log_setup-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/log/build/stage/boost_log_setup-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_log_setup-1.85.0/boost_log_setup-config-version.cmake
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/date_time_format_parser.o
boost-install.generate-cmake-config- bin.v2/libs/math/build/stage/boost_math_c99-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_c99-1.85.0/boost_math_c99-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/math/build/stage/boost_math_c99-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_c99-1.85.0/boost_math_c99-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/math/build/stage/boost_math_c99f-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_c99f-1.85.0/boost_math_c99f-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/math/build/stage/boost_math_c99f-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_c99f-1.85.0/boost_math_c99f-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/math/build/stage/boost_math_c99l-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_c99l-1.85.0/boost_math_c99l-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/math/build/stage/boost_math_c99l-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_c99l-1.85.0/boost_math_c99l-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/math/build/stage/boost_math_tr1-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_tr1-1.85.0/boost_math_tr1-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/math/build/stage/boost_math_tr1-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_tr1-1.85.0/boost_math_tr1-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/math/build/stage/boost_math_tr1f-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_tr1f-1.85.0/boost_math_tr1f-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/math/build/stage/boost_math_tr1f-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_tr1f-1.85.0/boost_math_tr1f-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/math/build/stage/boost_math_tr1l-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_tr1l-1.85.0/boost_math_tr1l-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/math/build/stage/boost_math_tr1l-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_tr1l-1.85.0/boost_math_tr1l-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/mpi/build/stage/boost_mpi-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_mpi-1.85.0/boost_mpi-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/mpi/build/stage/boost_mpi-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_mpi-1.85.0/boost_mpi-config-version.cmake
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/named_scope_format_parser.o
gcc.compile.c++ bin.v2/libs/nowide/build/gcc-13/release/threading-multi/visibility-hidden/console_buffer.o
gcc.compile.c++ bin.v2/libs/nowide/build/gcc-13/release/threading-multi/visibility-hidden/cstdlib.o
gcc.compile.c++ bin.v2/libs/nowide/build/gcc-13/release/threading-multi/visibility-hidden/cstdio.o
gcc.compile.c++ bin.v2/libs/nowide/build/gcc-13/release/threading-multi/visibility-hidden/filebuf.o
gcc.compile.c++ bin.v2/libs/nowide/build/gcc-13/release/threading-multi/visibility-hidden/stat.o
boost-install.generate-cmake-config- bin.v2/libs/nowide/build/stage/boost_nowide-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_nowide-1.85.0/boost_nowide-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/nowide/build/stage/boost_nowide-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_nowide-1.85.0/boost_nowide-config-version.cmake
gcc.compile.c++ bin.v2/libs/nowide/build/gcc-13/release/threading-multi/visibility-hidden/iostream.o
gcc.link.dll bin.v2/libs/nowide/build/gcc-13/release/threading-multi/visibility-hidden/libboost_nowide.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_nowide.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_nowide.so
boost-install.generate-cmake-variant- bin.v2/libs/nowide/build/gcc-13/release/threading-multi/visibility-hidden/libboost_nowide-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_nowide-1.85.0/libboost_nowide-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/syslog_backend.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/setup/filter_parser.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/text_file_backend.o
gcc.link.dll bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/libboost_log.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_log.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_log.so
boost-install.generate-cmake-variant- bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/libboost_log-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_log-1.85.0/libboost_log-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/setup/settings_parser.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/setup/formatter_parser.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/threading-multi/visibility-hidden/positional_options.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/threading-multi/visibility-hidden/config_file.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/threading-multi/visibility-hidden/utf8_codecvt_facet.o
gcc.compile.c++.pch bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/pch.gch
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/threading-multi/visibility-hidden/variables_map.o
...on 400th target...
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/acosh.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/threading-multi/visibility-hidden/cmdline.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/threading-multi/visibility-hidden/convert.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/threading-multi/visibility-hidden/options_description.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/asinh.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/atanh.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/copysign.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/setup/default_formatter_factory.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/cbrt.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/threading-multi/visibility-hidden/winmain.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/erfc.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/erf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/expm1.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/fmax.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/fmin.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/fpclassify.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/hypot.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/lgamma.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/llround.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/log1p.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/lround.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/nextafter.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/nexttoward.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/round.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/trunc.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/threading-multi/visibility-hidden/parsers.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/tgamma.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/acoshf.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/threading-multi/visibility-hidden/value_semantic.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/atanhf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/copysignf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/asinhf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/cbrtf.o
gcc.link.dll bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/libboost_math_c99.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_c99.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_c99.so
boost-install.generate-cmake-variant- bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/libboost_math_c99-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_c99-1.85.0/libboost_math_c99-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/erfcf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/expm1f.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/erff.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/fmaxf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/fminf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/fpclassifyf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/hypotf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/llroundf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/lgammaf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/log1pf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/lroundf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/nextafterf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/roundf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/nexttowardf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/truncf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/tgammaf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/acoshl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/atanhl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/asinhl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/cbrtl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/copysignl.o
gcc.link.dll bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/libboost_math_c99f.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_c99f.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_c99f.so
boost-install.generate-cmake-variant- bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/libboost_math_c99f-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_c99f-1.85.0/libboost_math_c99f-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/expm1l.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/erfcl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/erfl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/fmaxl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/fminl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/fpclassifyl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/hypotl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/llroundl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/log1pl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/lroundl.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/setup/default_filter_factory.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/nextafterl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/lgammal.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/roundl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/nexttowardl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/truncl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/tgammal.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/assoc_laguerre.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/beta.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/comp_ellint_1.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/comp_ellint_2.o
gcc.link.dll bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/libboost_math_c99l.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_c99l.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_c99l.so
boost-install.generate-cmake-variant- bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/libboost_math_c99l-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_c99l-1.85.0/libboost_math_c99l-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/assoc_legendre.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/comp_ellint_3.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/hermite.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/cyl_bessel_i.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/expint.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/laguerre.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/ellint_1.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/ellint_2.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/cyl_bessel_k.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/legendre.o
...on 500th target...
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/setup/init_from_settings.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/assoc_laguerref.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/ellint_3.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/cyl_bessel_j.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/sph_legendre.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/cyl_neumann.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/betaf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/comp_ellint_1f.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/comp_ellint_2f.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/assoc_legendref.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/riemann_zeta.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/comp_ellint_3f.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/sph_neumann.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/sph_bessel.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/expintf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/ellint_1f.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/cyl_bessel_if.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/hermitef.o
gcc.link.dll bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/libboost_math_tr1.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_tr1.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_tr1.so
boost-install.generate-cmake-variant- bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/libboost_math_tr1-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_tr1-1.85.0/libboost_math_tr1-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/cyl_bessel_kf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/laguerref.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/ellint_2f.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/legendref.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/assoc_laguerrel.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/betal.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/ellint_3f.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/comp_ellint_1l.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/cyl_bessel_jf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/riemann_zetaf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/cyl_neumannf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/sph_legendref.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/assoc_legendrel.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/comp_ellint_2l.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/sph_besself.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/comp_ellint_3l.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/sph_neumannf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/ellint_1l.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/expintl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/ellint_2l.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/cyl_bessel_il.o
gcc.link.dll bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/libboost_math_tr1f.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_tr1f.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_tr1f.so
boost-install.generate-cmake-variant- bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/libboost_math_tr1f-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/hermitel.o
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_tr1f-1.85.0/libboost_math_tr1f-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/laguerrel.o
boost-install.generate-cmake-config- bin.v2/libs/program_options/build/stage/boost_program_options-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_program_options-1.85.0/boost_program_options-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/program_options/build/stage/boost_program_options-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_program_options-1.85.0/boost_program_options-config-version.cmake
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/cyl_bessel_kl.o
boost-install.generate-cmake-config- bin.v2/libs/random/build/stage/boost_random-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_random-1.85.0/boost_random-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/random/build/stage/boost_random-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_random-1.85.0/boost_random-config-version.cmake
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/legendrel.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/basic_archive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/archive_exception.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/basic_iserializer.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/ellint_3l.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/cyl_bessel_jl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/cyl_neumannl.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/basic_pointer_iserializer.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/sph_legendrel.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/basic_pointer_oserializer.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/basic_oserializer.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/riemann_zetal.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/basic_xml_archive.o
gcc.compile.c++ bin.v2/libs/random/build/gcc-13/release/threading-multi/visibility-hidden/random_device.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/basic_serializer_map.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/sph_bessell.o
gcc.link.dll bin.v2/libs/random/build/gcc-13/release/threading-multi/visibility-hidden/libboost_random.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_random.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_random.so
boost-install.generate-cmake-variant- bin.v2/libs/random/build/gcc-13/release/threading-multi/visibility-hidden/libboost_random-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_random-1.85.0/libboost_random-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/sph_neumannl.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/basic_iarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/extended_type_info.o
...on 600th target...
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/basic_text_iprimitive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/stl_port.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/basic_text_oprimitive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/basic_oarchive.o
gcc.link.dll bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/libboost_math_tr1l.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_tr1l.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_tr1l.so
boost-install.generate-cmake-variant- bin.v2/libs/math/build/gcc-13/release/threading-multi/visibility-hidden/libboost_math_tr1l-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_tr1l-1.85.0/libboost_math_tr1l-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/extended_type_info_no_rtti.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/extended_type_info_typeid.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/threading-multi/visibility-hidden/split.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/binary_iarchive.o
gcc.link.dll bin.v2/libs/program_options/build/gcc-13/release/threading-multi/visibility-hidden/libboost_program_options.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_program_options.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_program_options.so
boost-install.generate-cmake-variant- bin.v2/libs/program_options/build/gcc-13/release/threading-multi/visibility-hidden/libboost_program_options-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_program_options-1.85.0/libboost_program_options-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/polymorphic_iarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/binary_oarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/polymorphic_oarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/polymorphic_text_iarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/text_iarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/polymorphic_text_oarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/polymorphic_binary_oarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/polymorphic_binary_iarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/text_oarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/xml_archive_exception.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/setup/matches_relation_factory.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/polymorphic_xml_iarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/codecvt_null.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/void_cast.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/utf8_codecvt_facet.o
gcc.link.dll bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/libboost_log_setup.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_log_setup.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_log_setup.so
boost-install.generate-cmake-variant- bin.v2/libs/log/build/gcc-13/release/threading-multi/visibility-hidden/libboost_log_setup-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/polymorphic_xml_oarchive.o
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_log_setup-1.85.0/libboost_log_setup-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/basic_text_wiprimitive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/basic_text_woprimitive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/xml_iarchive.o
boost-install.generate-cmake-config- bin.v2/libs/serialization/build/stage/boost_serialization-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_serialization-1.85.0/boost_serialization-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/serialization/build/stage/boost_serialization-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_serialization-1.85.0/boost_serialization-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/serialization/build/stage/boost_wserialization-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_wserialization-1.85.0/boost_wserialization-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/serialization/build/stage/boost_wserialization-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_wserialization-1.85.0/boost_wserialization-config-version.cmake
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/text_wiarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/xml_oarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/polymorphic_text_wiarchive.o
gcc.compile.c++ bin.v2/libs/stacktrace/build/gcc-13/release/threading-multi/visibility-hidden/noop.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/polymorphic_text_woarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/text_woarchive.o
boost-install.generate-cmake-config- bin.v2/libs/stacktrace/build/stage/boost_stacktrace_noop-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_noop-1.85.0/boost_stacktrace_noop-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/stacktrace/build/stage/boost_stacktrace_noop-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_noop-1.85.0/boost_stacktrace_noop-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/stacktrace/build/stage/boost_stacktrace_backtrace-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_backtrace-1.85.0/boost_stacktrace_backtrace-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/stacktrace/build/stage/boost_stacktrace_backtrace-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_backtrace-1.85.0/boost_stacktrace_backtrace-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/stacktrace/build/stage/boost_stacktrace_addr2line-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_addr2line-1.85.0/boost_stacktrace_addr2line-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/stacktrace/build/stage/boost_stacktrace_addr2line-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_addr2line-1.85.0/boost_stacktrace_addr2line-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/stacktrace/build/stage/boost_stacktrace_basic-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_basic-1.85.0/boost_stacktrace_basic-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/stacktrace/build/stage/boost_stacktrace_basic-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_basic-1.85.0/boost_stacktrace_basic-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/stacktrace/build/stage/boost_stacktrace_from_exception-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_from_exception-1.85.0/boost_stacktrace_from_exception-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/stacktrace/build/stage/boost_stacktrace_from_exception-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_from_exception-1.85.0/boost_stacktrace_from_exception-config-version.cmake
gcc.compile.c++ bin.v2/libs/stacktrace/build/gcc-13/release/threading-multi/visibility-hidden/from_exception.o
gcc.compile.c++ bin.v2/libs/system/build/gcc-13/release/threading-multi/visibility-hidden/error_code.o
gcc.link.dll bin.v2/libs/stacktrace/build/gcc-13/release/threading-multi/visibility-hidden/libboost_stacktrace_noop.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_stacktrace_noop.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_stacktrace_noop.so
boost-install.generate-cmake-variant- bin.v2/libs/stacktrace/build/gcc-13/release/threading-multi/visibility-hidden/libboost_stacktrace_noop-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_noop-1.85.0/libboost_stacktrace_noop-variant-shared.cmake
boost-install.generate-cmake-config- bin.v2/libs/system/build/stage/boost_system-config.cmake
...on 700th target...
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_system-1.85.0/boost_system-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/system/build/stage/boost_system-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_system-1.85.0/boost_system-config-version.cmake
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/polymorphic_xml_wiarchive.o
gcc.compile.c++ bin.v2/libs/stacktrace/build/gcc-13/release/threading-multi/visibility-hidden/backtrace.o
gcc.compile.c++ bin.v2/libs/stacktrace/build/gcc-13/release/threading-multi/visibility-hidden/basic.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/polymorphic_xml_woarchive.o
gcc.link.dll bin.v2/libs/system/build/gcc-13/release/threading-multi/visibility-hidden/libboost_system.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_system.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_system.so
boost-install.generate-cmake-variant- bin.v2/libs/system/build/gcc-13/release/threading-multi/visibility-hidden/libboost_system-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_system-1.85.0/libboost_system-variant-shared.cmake
gcc.link.dll bin.v2/libs/stacktrace/build/gcc-13/release/threading-multi/visibility-hidden/libboost_stacktrace_from_exception.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_stacktrace_from_exception.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_stacktrace_from_exception.so
boost-install.generate-cmake-variant- bin.v2/libs/stacktrace/build/gcc-13/release/threading-multi/visibility-hidden/libboost_stacktrace_from_exception-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_from_exception-1.85.0/libboost_stacktrace_from_exception-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/xml_woarchive.o
In file included from ./boost/archive/impl/xml_woarchive_impl.ipp:42,
                 from libs/serialization/src/xml_woarchive.cpp:28:
./boost/archive/iterators/wchar_from_mb.hpp: In instantiation of ‘boost::archive::iterators::wchar_from_mb<Base>::sliding_buffer<T>::sliding_buffer() [with T = char; Base = boost::archive::iterators::xml_escape<const char*>]’:
./boost/archive/iterators/wchar_from_mb.hpp:131:31:   required from ‘boost::archive::iterators::wchar_from_mb<Base>::wchar_from_mb(T) [with T = const char*; Base = boost::archive::iterators::xml_escape<const char*>]’
./boost/archive/impl/xml_woarchive_impl.ipp:59:9:   required from ‘void boost::archive::save_iterator(std::wostream&, InputIterator, InputIterator) [with InputIterator = const char*; std::wostream = std::basic_ostream<wchar_t>]’
./boost/archive/impl/xml_woarchive_impl.ipp:100:17:   required from ‘void boost::archive::xml_woarchive_impl<Archive>::save(const char*) [with Archive = boost::archive::xml_woarchive]’
libs/serialization/src/xml_woarchive.cpp:35:16:   required from here
./boost/archive/iterators/wchar_from_mb.hpp:103:30: warning: member ‘boost::archive::iterators::wchar_from_mb<boost::archive::iterators::xml_escape<const char*> >::sliding_buffer<char>::m_buffer’ is used uninitialized [-Wuninitialized]
  103 |             m_next_available(m_buffer.begin()),
      |                              ^~~~~~~~
./boost/archive/iterators/wchar_from_mb.hpp: In instantiation of ‘boost::archive::iterators::wchar_from_mb<Base>::sliding_buffer<T>::sliding_buffer() [with T = wchar_t; Base = boost::archive::iterators::xml_escape<const char*>]’:
./boost/archive/iterators/wchar_from_mb.hpp:131:31:   required from ‘boost::archive::iterators::wchar_from_mb<Base>::wchar_from_mb(T) [with T = const char*; Base = boost::archive::iterators::xml_escape<const char*>]’
./boost/archive/impl/xml_woarchive_impl.ipp:59:9:   required from ‘void boost::archive::save_iterator(std::wostream&, InputIterator, InputIterator) [with InputIterator = const char*; std::wostream = std::basic_ostream<wchar_t>]’
./boost/archive/impl/xml_woarchive_impl.ipp:100:17:   required from ‘void boost::archive::xml_woarchive_impl<Archive>::save(const char*) [with Archive = boost::archive::xml_woarchive]’
libs/serialization/src/xml_woarchive.cpp:35:16:   required from here
./boost/archive/iterators/wchar_from_mb.hpp:103:30: warning: member ‘boost::archive::iterators::wchar_from_mb<boost::archive::iterators::xml_escape<const char*> >::sliding_buffer<wchar_t>::m_buffer’ is used uninitialized [-Wuninitialized]
gcc.link.dll bin.v2/libs/stacktrace/build/gcc-13/release/threading-multi/visibility-hidden/libboost_stacktrace_backtrace.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_stacktrace_backtrace.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_stacktrace_backtrace.so
boost-install.generate-cmake-variant- bin.v2/libs/stacktrace/build/gcc-13/release/threading-multi/visibility-hidden/libboost_stacktrace_backtrace-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_backtrace-1.85.0/libboost_stacktrace_backtrace-variant-shared.cmake
gcc.link.dll bin.v2/libs/stacktrace/build/gcc-13/release/threading-multi/visibility-hidden/libboost_stacktrace_basic.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_stacktrace_basic.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_stacktrace_basic.so
boost-install.generate-cmake-variant- bin.v2/libs/stacktrace/build/gcc-13/release/threading-multi/visibility-hidden/libboost_stacktrace_basic-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_basic-1.85.0/libboost_stacktrace_basic-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/xml_wiarchive.o
gcc.compile.c++ bin.v2/libs/stacktrace/build/gcc-13/release/threading-multi/visibility-hidden/addr2line.o
gcc.link.dll bin.v2/libs/stacktrace/build/gcc-13/release/threading-multi/visibility-hidden/libboost_stacktrace_addr2line.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_stacktrace_addr2line.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_stacktrace_addr2line.so
boost-install.generate-cmake-variant- bin.v2/libs/stacktrace/build/gcc-13/release/threading-multi/visibility-hidden/libboost_stacktrace_addr2line-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_addr2line-1.85.0/libboost_stacktrace_addr2line-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/debug.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/test_framework_init_observer.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/compiler_log_formatter.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/results_collector.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/xml_grammar.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/progress_monitor.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/execution_monitor.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/decorator.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/results_reporter.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/execution_monitor.o
gcc.link.dll bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/libboost_serialization.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_serialization.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_serialization.so
boost-install.generate-cmake-variant- bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/libboost_serialization-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_serialization-1.85.0/libboost_serialization-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/plain_report_formatter.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/xml_wgrammar.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/test_main.o
gcc.link.dll bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/libboost_wserialization.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_wserialization.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_wserialization.so
boost-install.generate-cmake-variant- bin.v2/libs/serialization/build/gcc-13/release/threading-multi/visibility-hidden/libboost_wserialization-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_wserialization-1.85.0/libboost_wserialization-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/xml_report_formatter.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/unit_test_monitor.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/xml_log_formatter.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/unit_test_main.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/unit_test_log.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/cpp_main.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/debug.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/test_tree.o
gcc.link.dll bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/libboost_prg_exec_monitor.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_prg_exec_monitor.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_prg_exec_monitor.so
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/test_framework_init_observer.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/compiler_log_formatter.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/decorator.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/test_tools.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/results_collector.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/progress_monitor.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/results_reporter.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/junit_log_formatter.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/plain_report_formatter.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/framework.o
boost-install.generate-cmake-config- bin.v2/libs/test/build/stage/boost_prg_exec_monitor-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_prg_exec_monitor-1.85.0/boost_prg_exec_monitor-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/test/build/stage/boost_prg_exec_monitor-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_prg_exec_monitor-1.85.0/boost_prg_exec_monitor-config-version.cmake
boost-install.generate-cmake-variant- bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/libboost_prg_exec_monitor-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_prg_exec_monitor-1.85.0/libboost_prg_exec_monitor-variant-shared.cmake
boost-install.generate-cmake-config- bin.v2/libs/test/build/stage/boost_test_exec_monitor-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_test_exec_monitor-1.85.0/boost_test_exec_monitor-config.cmake
...on 800th target...
boost-install.generate-cmake-config-version- bin.v2/libs/test/build/stage/boost_test_exec_monitor-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_test_exec_monitor-1.85.0/boost_test_exec_monitor-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/test/build/stage/boost_unit_test_framework-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_unit_test_framework-1.85.0/boost_unit_test_framework-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/test/build/stage/boost_unit_test_framework-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_unit_test_framework-1.85.0/boost_unit_test_framework-config-version.cmake
gcc.compile.c++ bin.v2/libs/timer/build/gcc-13/release/threading-multi/visibility-hidden/auto_timers_construction.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/xml_report_formatter.o
boost-install.generate-cmake-config- bin.v2/libs/timer/build/stage/boost_timer-config.cmake
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/unit_test_monitor.o
boost-install.generate-cmake-config-version- bin.v2/libs/timer/build/stage/boost_timer-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_timer-1.85.0/boost_timer-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_timer-1.85.0/boost_timer-config-version.cmake
boost-install.generate-cmake-config- bin.v2/libs/type_erasure/build/stage/boost_type_erasure-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_type_erasure-1.85.0/boost_type_erasure-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/type_erasure/build/stage/boost_type_erasure-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_type_erasure-1.85.0/boost_type_erasure-config-version.cmake
gcc.compile.c++ bin.v2/libs/timer/build/gcc-13/release/threading-multi/visibility-hidden/cpu_timer.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/xml_log_formatter.o
gcc.link.dll bin.v2/libs/timer/build/gcc-13/release/threading-multi/visibility-hidden/libboost_timer.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_timer.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_timer.so
boost-install.generate-cmake-variant- bin.v2/libs/timer/build/gcc-13/release/threading-multi/visibility-hidden/libboost_timer-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_timer-1.85.0/libboost_timer-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/unit_test_main.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/unit_test_log.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/test_tree.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/url_view_base.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/url_view.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/url.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/static_url.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/test_tools.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/segments_view.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/junit_log_formatter.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/framework.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/segments_ref.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/scheme.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/segments_encoded_view.o
gcc.compile.c++ bin.v2/libs/type_erasure/build/gcc-13/release/threading-multi/visibility-hidden/dynamic_binding.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/segments_encoded_base.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/segments_base.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/segments_encoded_ref.o
gcc.link.dll bin.v2/libs/type_erasure/build/gcc-13/release/threading-multi/visibility-hidden/libboost_type_erasure.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_type_erasure.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_type_erasure.so
boost-install.generate-cmake-variant- bin.v2/libs/type_erasure/build/gcc-13/release/threading-multi/visibility-hidden/libboost_type_erasure-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_type_erasure-1.85.0/libboost_type_erasure-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/url_base.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/pct_string_view.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/parse_query.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/unit_test_parameters.o
gcc.archive bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_test_exec_monitor.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_test_exec_monitor.a
boost-install.generate-cmake-variant- bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/libboost_test_exec_monitor-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_test_exec_monitor-1.85.0/libboost_test_exec_monitor-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/parse.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/params_view.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/encoding_opts.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/parse_path.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/params_encoded_view.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/params_ref.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/params_encoded_base.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/params_encoded_ref.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/params_base.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/error.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/ipv6_address.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/decode_view.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/uri_reference_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/ipv4_address.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/uri_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/grammar/string_view_base.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/ipv6_address_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/authority_view.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/query_rule.o
...on 900th target...
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/ipv4_address_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/origin_form_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/relative_ref_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/authority_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/grammar/error.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/absolute_uri_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/grammar/literal_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/grammar/ci_string.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/grammar/dec_octet_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/grammar/delim_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/detail/segments_iter_impl.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/detail/url_impl.o
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/unit_test_parameters.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/detail/decode.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/detail/vformat.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/detail/params_iter_impl.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/detail/pct_format.o
gcc.link.dll bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/libboost_unit_test_framework.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_unit_test_framework.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_unit_test_framework.so
boost-install.generate-cmake-variant- bin.v2/libs/test/build/gcc-13/release/threading-multi/visibility-hidden/libboost_unit_test_framework-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_unit_test_framework-1.85.0/libboost_unit_test_framework-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/detail/except.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/detail/replacement_field_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/detail/normalize.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/detail/any_segments_iter.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/detail/scheme_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/detail/format_args.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/detail/any_params_iter.o
boost-install.generate-cmake-config- bin.v2/libs/url/build/stage/boost_url-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_url-1.85.0/boost_url-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/url/build/stage/boost_url-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_url-1.85.0/boost_url-config-version.cmake
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/grammar/detail/recycled.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/detail/userinfo_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/detail/port_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/detail/relative_part_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/detail/pattern.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/detail/ipv6_addrz_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/detail/ipvfuture_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/detail/h16_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/detail/host_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/detail/hier_part_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/rfc/detail/ip_literal_rule.o
gcc.link.dll bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/libboost_url.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_url.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_url.so
boost-install.generate-cmake-variant- bin.v2/libs/url/build/gcc-13/release/threading-multi/visibility-hidden/libboost_url-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_url-1.85.0/libboost_url-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/threading-multi/visibility-hidden/token_ids.o
boost-install.generate-cmake-config- bin.v2/libs/wave/build/stage/boost_wave-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_wave-1.85.0/boost_wave-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/wave/build/stage/boost_wave-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_wave-1.85.0/boost_wave-config-version.cmake
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/threading-multi/visibility-hidden/wave_config_constant.o
gcc.compile.c++ bin.v2/libs/atomic/build/gcc-13/release/link-static/threading-multi/visibility-hidden/find_address_sse2.o
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/threading-multi/visibility-hidden/cpplexer/re2clex/aq.o
gcc.compile.c++ bin.v2/libs/atomic/build/gcc-13/release/link-static/threading-multi/visibility-hidden/find_address_sse41.o
gcc.compile.c++ bin.v2/libs/atomic/build/gcc-13/release/link-static/threading-multi/visibility-hidden/lock_pool.o
gcc.archive bin.v2/libs/atomic/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_atomic.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_atomic.a
boost-install.generate-cmake-variant- bin.v2/libs/atomic/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_atomic-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_atomic-1.85.0/libboost_atomic-variant-static.cmake
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/threading-multi/visibility-hidden/cpplexer/re2clex/cpp_re.o
gcc.compile.c++ bin.v2/libs/chrono/build/gcc-13/release/link-static/threading-multi/visibility-hidden/chrono.o
gcc.compile.c++ bin.v2/libs/chrono/build/gcc-13/release/link-static/threading-multi/visibility-hidden/thread_clock.o
...on 1000th target...
gcc.compile.c++ bin.v2/libs/chrono/build/gcc-13/release/link-static/threading-multi/visibility-hidden/process_cpu_clocks.o
gcc.archive bin.v2/libs/chrono/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_chrono.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_chrono.a
boost-install.generate-cmake-variant- bin.v2/libs/chrono/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_chrono-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_chrono-1.85.0/libboost_chrono-variant-static.cmake
gcc.compile.c++ bin.v2/libs/container/build/gcc-13/release/link-static/threading-multi/visibility-hidden/dlmalloc.o
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/threading-multi/visibility-hidden/instantiate_cpp_literalgrs.o
gcc.compile.c++ bin.v2/libs/container/build/gcc-13/release/link-static/threading-multi/visibility-hidden/global_resource.o
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/threading-multi/visibility-hidden/instantiate_defined_grammar.o
gcc.compile.c++ bin.v2/libs/container/build/gcc-13/release/link-static/threading-multi/visibility-hidden/monotonic_buffer_resource.o
gcc.compile.c++ bin.v2/libs/container/build/gcc-13/release/link-static/threading-multi/visibility-hidden/synchronized_pool_resource.o
gcc.compile.asm bin.v2/libs/context/build/gcc-13/release/link-static/threading-multi/visibility-hidden/asm/make_x86_64_sysv_elf_gas.o
gcc.compile.asm bin.v2/libs/context/build/gcc-13/release/link-static/threading-multi/visibility-hidden/asm/jump_x86_64_sysv_elf_gas.o
gcc.compile.c++ bin.v2/libs/container/build/gcc-13/release/link-static/threading-multi/visibility-hidden/pool_resource.o
gcc.compile.asm bin.v2/libs/context/build/gcc-13/release/link-static/threading-multi/visibility-hidden/asm/ontop_x86_64_sysv_elf_gas.o
gcc.compile.c++ bin.v2/libs/container/build/gcc-13/release/link-static/threading-multi/visibility-hidden/unsynchronized_pool_resource.o
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/threading-multi/visibility-hidden/instantiate_has_include_grammar.o
gcc.compile.c++ bin.v2/libs/coroutine/build/gcc-13/release/link-static/threading-multi/visibility-hidden/detail/coroutine_context.o
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/threading-multi/visibility-hidden/instantiate_predef_macros.o
gcc.compile.c++ bin.v2/libs/context/build/gcc-13/release/link-static/threading-multi/visibility-hidden/posix/stack_traits.o
gcc.archive bin.v2/libs/context/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_context.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_context.a
boost-install.generate-cmake-variant- bin.v2/libs/context/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_context-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_context-1.85.0/libboost_context-variant-static.cmake
gcc.compile.c++ bin.v2/libs/date_time/build/gcc-13/release/link-static/threading-multi/visibility-hidden/gregorian/greg_month.o
gcc.archive bin.v2/libs/date_time/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_date_time.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_date_time.a
boost-install.generate-cmake-variant- bin.v2/libs/date_time/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_date_time-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_date_time-1.85.0/libboost_date_time-variant-static.cmake
gcc.compile.c bin.v2/libs/container/build/gcc-13/release/link-static/threading-multi/visibility-hidden/alloc_lib.o
In file included from libs/container/src/dlmalloc_ext_2_8_6.c:52,
                 from libs/container/src/alloc_lib.c:24:
In function ‘internal_multialloc_arrays’,
    inlined from ‘boost_cont_multialloc_arrays’ at libs/container/src/dlmalloc_ext_2_8_6.c:1112:13:
libs/container/src/dlmalloc_ext_2_8_6.c:1085:41: warning: iteration 2305843009213693951 invokes undefined behavior [-Waggressive-loop-optimizations]
 1085 |                size = request2size(sizes[i]*element_size);
      |                                         ^
libs/container/src/dlmalloc_2_8_6.c:2231:6: note: in definition of macro ‘request2size’
 2231 |   (((req) < MIN_REQUEST)? MIN_CHUNK_SIZE : pad_request(req))
      |      ^~~
libs/container/src/dlmalloc_ext_2_8_6.c:1083:24: note: within this loop
 1083 |             for(++i; i != next_i; ++i) {
      |                      ~~^~~~~~~~~
gcc.archive bin.v2/libs/container/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_container.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_container.a
boost-install.generate-cmake-variant- bin.v2/libs/container/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_container-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_container-1.85.0/libboost_container-variant-static.cmake
gcc.compile.c++ bin.v2/libs/coroutine/build/gcc-13/release/link-static/threading-multi/visibility-hidden/posix/stack_traits.o
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/threading-multi/visibility-hidden/instantiate_cpp_grammar.o
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/threading-multi/visibility-hidden/instantiate_cpp_exprgrammar.o
gcc.compile.c++ bin.v2/libs/coroutine/build/gcc-13/release/link-static/threading-multi/visibility-hidden/exceptions.o
gcc.archive bin.v2/libs/coroutine/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_coroutine.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_coroutine.a
boost-install.generate-cmake-variant- bin.v2/libs/coroutine/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_coroutine-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_coroutine-1.85.0/libboost_coroutine-variant-static.cmake
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/link-static/threading-multi/visibility-hidden/codecvt_error_category.o
gcc.compile.c++ bin.v2/libs/charconv/build/gcc-13/release/link-static/threading-multi/visibility-hidden/to_chars.o
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/link-static/threading-multi/visibility-hidden/exception.o
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/link-static/threading-multi/visibility-hidden/portability.o
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/link-static/threading-multi/visibility-hidden/utf8_codecvt_facet.o
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/link-static/threading-multi/visibility-hidden/path_traits.o
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/link-static/threading-multi/visibility-hidden/directory.o
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/link-static/threading-multi/visibility-hidden/unique_path.o
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/link-static/threading-multi/visibility-hidden/path.o
gcc.compile.c++ bin.v2/libs/charconv/build/gcc-13/release/link-static/threading-multi/visibility-hidden/from_chars.o
gcc.archive bin.v2/libs/charconv/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_charconv.a
...on 1100th target...
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_charconv.a
boost-install.generate-cmake-variant- bin.v2/libs/charconv/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_charconv-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_charconv-1.85.0/libboost_charconv-variant-static.cmake
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/algo/algorithm.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/algo/round_robin.o
gcc.compile.c++ bin.v2/libs/filesystem/build/gcc-13/release/link-static/threading-multi/visibility-hidden/operations.o
gcc.archive bin.v2/libs/filesystem/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_filesystem.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_filesystem.a
gcc.compile.c++ bin.v2/libs/contract/build/gcc-13/release/link-static/threading-multi/visibility-hidden/contract.o
gcc.archive bin.v2/libs/contract/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_contract.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_contract.a
boost-install.generate-cmake-variant- bin.v2/libs/contract/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_contract-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_contract-1.85.0/libboost_contract-variant-static.cmake
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/algo/shared_work.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/condition_variable.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/barrier.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/algo/work_stealing.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/fiber.o
boost-install.generate-cmake-variant- bin.v2/libs/filesystem/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_filesystem-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_filesystem-1.85.0/libboost_filesystem-variant-static.cmake
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/future.o
gcc.compile.c++ bin.v2/libs/regex/build/gcc-13/release/link-static/threading-multi/visibility-hidden/regex.o
gcc.compile.c++ bin.v2/libs/regex/build/gcc-13/release/link-static/threading-multi/visibility-hidden/regex_debug.o
gcc.compile.c++ bin.v2/libs/regex/build/gcc-13/release/link-static/threading-multi/visibility-hidden/static_mutex.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/context.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/waker.o
In file included from ./boost/context/fiber.hpp:12,
                 from ./boost/fiber/context.hpp:28,
                 from libs/fiber/src/waker.cpp:3:
./boost/context/fiber_fcontext.hpp:52: warning: "__NR_map_shadow_stack" redefined
   52 | #  define __NR_map_shadow_stack 451
      |
In file included from /usr/include/x86_64-linux-gnu/asm/unistd.h:20,
                 from /usr/include/x86_64-linux-gnu/sys/syscall.h:24,
                 from ./boost/fiber/detail/futex.hpp:22,
                 from ./boost/fiber/detail/spinlock_ttas_adaptive_futex.hpp:18,
                 from ./boost/fiber/detail/spinlock.hpp:19,
                 from ./boost/fiber/waker.hpp:8,
                 from libs/fiber/src/waker.cpp:2:
/usr/include/x86_64-linux-gnu/asm/unistd_64.h:368: note: this is the location of the previous definition
  368 | #define __NR_map_shadow_stack 453
      |
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/properties.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/mutex.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/recursive_mutex.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/recursive_timed_mutex.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/timed_mutex.o
gcc.compile.c++ bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/scheduler.o
gcc.archive bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_fiber.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_fiber.a
boost-install.generate-cmake-variant- bin.v2/libs/fiber/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_fiber-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_fiber-1.85.0/libboost_fiber-variant-static.cmake
gcc.compile.c++ bin.v2/libs/iostreams/build/gcc-13/release/link-static/threading-multi/visibility-hidden/file_descriptor.o
gcc.compile.c++ bin.v2/libs/iostreams/build/gcc-13/release/link-static/threading-multi/visibility-hidden/bzip2.o
gcc.compile.c++ bin.v2/libs/iostreams/build/gcc-13/release/link-static/threading-multi/visibility-hidden/gzip.o
gcc.compile.c++ bin.v2/libs/iostreams/build/gcc-13/release/link-static/threading-multi/visibility-hidden/zlib.o
gcc.compile.c++ bin.v2/libs/iostreams/build/gcc-13/release/link-static/threading-multi/visibility-hidden/mapped_file.o
gcc.archive bin.v2/libs/iostreams/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_iostreams.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_iostreams.a
boost-install.generate-cmake-variant- bin.v2/libs/iostreams/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_iostreams-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_iostreams-1.85.0/libboost_iostreams-variant-static.cmake
gcc.compile.c++ bin.v2/libs/thread/build/gcc-13/release/link-static/threading-multi/visibility-hidden/pthread/once.o
gcc.compile.c++ bin.v2/libs/thread/build/gcc-13/release/link-static/threading-multi/visibility-hidden/future.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/shared/formatting.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/shared/format.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/encoding/codepage.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/shared/iconv_codecvt.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/shared/date_time.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/shared/ids.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/shared/generator.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/shared/mo_lambda.o
gcc.compile.c++ bin.v2/libs/thread/build/gcc-13/release/link-static/threading-multi/visibility-hidden/pthread/thread.o
gcc.compile.c++ bin.v2/libs/regex/build/gcc-13/release/link-static/threading-multi/visibility-hidden/posix_api.o
gcc.archive bin.v2/libs/thread/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_thread.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_thread.a
gcc.compile.c++ bin.v2/libs/regex/build/gcc-13/release/link-static/threading-multi/visibility-hidden/wide_posix_api.o
gcc.archive bin.v2/libs/regex/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_regex.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_regex.a
boost-install.generate-cmake-variant- bin.v2/libs/regex/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_regex-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_regex-1.85.0/libboost_regex-variant-static.cmake
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/shared/localization_backend.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/util/default_locale.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/util/encoding.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/util/info.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/util/locale_data.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/util/codecvt_converter.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/icu/codecvt.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/shared/message.o
gcc.compile.c++ bin.v2/libs/graph/build/gcc-13/release/link-static/threading-multi/visibility-hidden/graphml.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/icu/boundary.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/icu/conversion.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/icu/time_zone.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/icu/formatters_cache.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/posix/codecvt.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/icu/icu_backend.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/posix/collate.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/icu/formatter.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/posix/converter.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/std/codecvt.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/posix/posix_backend.o
...on 1200th target...
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/std/collate.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/std/converter.o
boost-install.generate-cmake-variant- bin.v2/libs/thread/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_thread-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_thread-1.85.0/libboost_thread-variant-static.cmake
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/icu/collator.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/icu/date_time.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/std/std_backend.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/util/gregorian.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/attribute_name.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/attribute_set.o
gcc.compile.c++ bin.v2/libs/json/build/gcc-13/release/link-static/threading-multi/visibility-hidden/src.o
gcc.archive bin.v2/libs/json/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_json.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_json.a
boost-install.generate-cmake-variant- bin.v2/libs/json/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_json-variant-static.cmake
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/icu/numeric.o
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_json-1.85.0/libboost_json-variant-static.cmake
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/attribute_value_set.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/code_conversion.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/named_scope.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/process_id.o
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/posix/numeric.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/process_name.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/severity_level.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/thread_id.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/global_logger_storage.o
gcc.compile.c++ bin.v2/libs/graph/build/gcc-13/release/link-static/threading-multi/visibility-hidden/read_graphviz_new.o
gcc.archive bin.v2/libs/graph/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_graph.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_graph.a
boost-install.generate-cmake-variant- bin.v2/libs/graph/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_graph-variant-static.cmake
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/default_attribute_names.o
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_graph-1.85.0/libboost_graph-variant-static.cmake
gcc.compile.c++ bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/std/numeric.o
gcc.archive bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_locale.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_locale.a
boost-install.generate-cmake-variant- bin.v2/libs/locale/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_locale-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_locale-1.85.0/libboost_locale-variant-static.cmake
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/once_block.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/timer.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/thread_specific.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/text_ostream_backend.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/record_ostream.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/timestamp.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/text_multifile_backend.o
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/threading-multi/visibility-hidden/instantiate_re2c_lexer.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/event.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/permissions.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/core.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/threadsafe_queue.o
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/threading-multi/visibility-hidden/instantiate_re2c_lexer_str.o
gcc.link.dll bin.v2/libs/wave/build/gcc-13/release/threading-multi/visibility-hidden/libboost_wave.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_wave.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_wave.so
boost-install.generate-cmake-variant- bin.v2/libs/wave/build/gcc-13/release/threading-multi/visibility-hidden/libboost_wave-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_wave-1.85.0/libboost_wave-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/dump.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/trivial.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/spirit_encoding.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/default_sink.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/exceptions.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/dump_ssse3.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/dump_avx2.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/setup/parser_utils.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/setup/init_from_stream.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/posix/ipc_reliable_message_queue.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/posix/object_name.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/format_parser.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/date_time_format_parser.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/named_scope_format_parser.o
gcc.compile.c++ bin.v2/libs/nowide/build/gcc-13/release/link-static/threading-multi/visibility-hidden/console_buffer.o
gcc.compile.c++ bin.v2/libs/nowide/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cstdlib.o
gcc.compile.c++ bin.v2/libs/nowide/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cstdio.o
gcc.compile.c++ bin.v2/libs/nowide/build/gcc-13/release/link-static/threading-multi/visibility-hidden/iostream.o
gcc.compile.c++ bin.v2/libs/nowide/build/gcc-13/release/link-static/threading-multi/visibility-hidden/stat.o
gcc.compile.c++ bin.v2/libs/nowide/build/gcc-13/release/link-static/threading-multi/visibility-hidden/filebuf.o
gcc.archive bin.v2/libs/nowide/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_nowide.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_nowide.a
boost-install.generate-cmake-variant- bin.v2/libs/nowide/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_nowide-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_nowide-1.85.0/libboost_nowide-variant-static.cmake
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/syslog_backend.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/text_file_backend.o
gcc.archive bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_log.a
...on 1300th target...
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_log.a
boost-install.generate-cmake-variant- bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_log-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_log-1.85.0/libboost_log-variant-static.cmake
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/setup/filter_parser.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/setup/settings_parser.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/setup/formatter_parser.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/link-static/threading-multi/visibility-hidden/positional_options.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/link-static/threading-multi/visibility-hidden/config_file.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/link-static/threading-multi/visibility-hidden/utf8_codecvt_facet.o
gcc.compile.c++.pch bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/pch.gch
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/link-static/threading-multi/visibility-hidden/convert.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/link-static/threading-multi/visibility-hidden/options_description.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/setup/default_formatter_factory.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/acosh.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/link-static/threading-multi/visibility-hidden/variables_map.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cmdline.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/asinh.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/link-static/threading-multi/visibility-hidden/winmain.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/atanh.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/copysign.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cbrt.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/erfc.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/erf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/fmax.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/expm1.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/fmin.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/fpclassify.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/hypot.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/llround.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/log1p.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/lround.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/lgamma.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/nextafter.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/round.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/nexttoward.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/trunc.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/tgamma.o
gcc.archive bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_math_c99.a
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/acoshf.o
boost-install.generate-cmake-variant- bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_math_c99-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_c99.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_c99-1.85.0/libboost_math_c99-variant-static.cmake
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/asinhf.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/link-static/threading-multi/visibility-hidden/value_semantic.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/atanhf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/copysignf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cbrtf.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/link-static/threading-multi/visibility-hidden/parsers.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/erfcf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/expm1f.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/erff.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/fmaxf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/fminf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/fpclassifyf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/hypotf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/llroundf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/lgammaf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/log1pf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/lroundf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/nextafterf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/roundf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/truncf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/nexttowardf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/tgammaf.o
gcc.archive bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_math_c99f.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_c99f.a
boost-install.generate-cmake-variant- bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_math_c99f-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_c99f-1.85.0/libboost_math_c99f-variant-static.cmake
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/acoshl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/atanhl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/asinhl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cbrtl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/copysignl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/erfcl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/erfl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/expm1l.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/fmaxl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/fminl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/fpclassifyl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/hypotl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/llroundl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/log1pl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/lroundl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/lgammal.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/nextafterl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/nexttowardl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/roundl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/tgammal.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/truncl.o
gcc.archive bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_math_c99l.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_c99l.a
boost-install.generate-cmake-variant- bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_math_c99l-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_c99l-1.85.0/libboost_math_c99l-variant-static.cmake
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/assoc_laguerre.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/beta.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/comp_ellint_1.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/setup/default_filter_factory.o
...on 1400th target...
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/comp_ellint_2.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/assoc_legendre.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/comp_ellint_3.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/hermite.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cyl_bessel_i.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/expint.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/ellint_1.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/laguerre.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/ellint_2.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cyl_bessel_k.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/setup/init_from_settings.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/legendre.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/assoc_laguerref.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/ellint_3.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/betaf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cyl_bessel_j.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cyl_neumann.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/comp_ellint_1f.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/sph_legendre.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/assoc_legendref.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/riemann_zeta.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/comp_ellint_2f.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/comp_ellint_3f.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/sph_neumann.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/sph_bessel.o
gcc.archive bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_math_tr1.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_tr1.a
boost-install.generate-cmake-variant- bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_math_tr1-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_tr1-1.85.0/libboost_math_tr1-variant-static.cmake
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/ellint_1f.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/expintf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cyl_bessel_if.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cyl_bessel_kf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/ellint_2f.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/hermitef.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/laguerref.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/legendref.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/assoc_laguerrel.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cyl_bessel_jf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/ellint_3f.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cyl_neumannf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/betal.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/sph_legendref.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/comp_ellint_1l.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/riemann_zetaf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/assoc_legendrel.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/comp_ellint_2l.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/sph_neumannf.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/sph_besself.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/comp_ellint_3l.o
gcc.archive bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_math_tr1f.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_tr1f.a
boost-install.generate-cmake-variant- bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_math_tr1f-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_tr1f-1.85.0/libboost_math_tr1f-variant-static.cmake
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/ellint_1l.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/ellint_2l.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cyl_bessel_il.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/hermitel.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/expintl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/laguerrel.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/legendrel.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cyl_bessel_kl.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/basic_archive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/archive_exception.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cyl_bessel_jl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cyl_neumannl.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/ellint_3l.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/basic_iserializer.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/basic_pointer_iserializer.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/basic_pointer_oserializer.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/sph_legendrel.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/basic_oserializer.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/riemann_zetal.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/basic_xml_archive.o
gcc.compile.c++ bin.v2/libs/random/build/gcc-13/release/link-static/threading-multi/visibility-hidden/random_device.o
gcc.archive bin.v2/libs/random/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_random.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_random.a
boost-install.generate-cmake-variant- bin.v2/libs/random/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_random-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_random-1.85.0/libboost_random-variant-static.cmake
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/basic_serializer_map.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/sph_bessell.o
gcc.compile.c++ bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/sph_neumannl.o
gcc.archive bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_math_tr1l.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_math_tr1l.a
boost-install.generate-cmake-variant- bin.v2/libs/math/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_math_tr1l-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_math_tr1l-1.85.0/libboost_math_tr1l-variant-static.cmake
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/extended_type_info.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/basic_iarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/stl_port.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/basic_text_iprimitive.o
...on 1500th target...
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/extended_type_info_typeid.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/basic_text_oprimitive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/basic_oarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/extended_type_info_no_rtti.o
gcc.compile.c++ bin.v2/libs/program_options/build/gcc-13/release/link-static/threading-multi/visibility-hidden/split.o
gcc.archive bin.v2/libs/program_options/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_program_options.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_program_options.a
boost-install.generate-cmake-variant- bin.v2/libs/program_options/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_program_options-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_program_options-1.85.0/libboost_program_options-variant-static.cmake
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/binary_iarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/polymorphic_oarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/polymorphic_iarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/binary_oarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/polymorphic_text_iarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/polymorphic_binary_iarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/polymorphic_text_oarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/text_iarchive.o
gcc.compile.c++ bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/setup/matches_relation_factory.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/polymorphic_binary_oarchive.o
gcc.archive bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_log_setup.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_log_setup.a
boost-install.generate-cmake-variant- bin.v2/libs/log/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_log_setup-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_log_setup-1.85.0/libboost_log_setup-variant-static.cmake
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/text_oarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/xml_archive_exception.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/codecvt_null.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/utf8_codecvt_facet.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/polymorphic_xml_iarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/basic_text_wiprimitive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/void_cast.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/basic_text_woprimitive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/text_wiarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/polymorphic_xml_oarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/xml_iarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/polymorphic_text_wiarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/text_woarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/polymorphic_text_woarchive.o
gcc.compile.c++ bin.v2/libs/stacktrace/build/gcc-13/release/link-static/threading-multi/visibility-hidden/noop.o
gcc.compile.c++ bin.v2/libs/stacktrace/build/gcc-13/release/link-static/threading-multi/visibility-hidden/from_exception.o
gcc.archive bin.v2/libs/stacktrace/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_stacktrace_noop.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_stacktrace_noop.a
boost-install.generate-cmake-variant- bin.v2/libs/stacktrace/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_stacktrace_noop-variant-static.cmake
gcc.archive bin.v2/libs/stacktrace/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_stacktrace_from_exception.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_stacktrace_from_exception.a
boost-install.generate-cmake-variant- bin.v2/libs/stacktrace/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_stacktrace_from_exception-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_noop-1.85.0/libboost_stacktrace_noop-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_from_exception-1.85.0/libboost_stacktrace_from_exception-variant-static.cmake
gcc.compile.c++ bin.v2/libs/system/build/gcc-13/release/link-static/threading-multi/visibility-hidden/error_code.o
gcc.archive bin.v2/libs/system/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_system.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_system.a
boost-install.generate-cmake-variant- bin.v2/libs/system/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_system-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_system-1.85.0/libboost_system-variant-static.cmake
gcc.archive bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_unit_test_framework.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_unit_test_framework.a
boost-install.generate-cmake-variant- bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_test_exec_monitor-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_test_exec_monitor-1.85.0/libboost_test_exec_monitor-variant-static.cmake
boost-install.generate-cmake-variant- bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_unit_test_framework-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_unit_test_framework-1.85.0/libboost_unit_test_framework-variant-static.cmake
gcc.compile.c++ bin.v2/libs/stacktrace/build/gcc-13/release/link-static/threading-multi/visibility-hidden/backtrace.o
gcc.archive bin.v2/libs/stacktrace/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_stacktrace_backtrace.a
gcc.compile.c++ bin.v2/libs/stacktrace/build/gcc-13/release/link-static/threading-multi/visibility-hidden/basic.o
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_stacktrace_backtrace.a
boost-install.generate-cmake-variant- bin.v2/libs/stacktrace/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_stacktrace_backtrace-variant-static.cmake
gcc.archive bin.v2/libs/stacktrace/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_stacktrace_basic.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_backtrace-1.85.0/libboost_stacktrace_backtrace-variant-static.cmake
boost-install.generate-cmake-variant- bin.v2/libs/stacktrace/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_stacktrace_basic-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_stacktrace_basic.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_basic-1.85.0/libboost_stacktrace_basic-variant-static.cmake
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/polymorphic_xml_wiarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/polymorphic_xml_woarchive.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/xml_oarchive.o
gcc.compile.c++ bin.v2/libs/timer/build/gcc-13/release/link-static/threading-multi/visibility-hidden/auto_timers_construction.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/xml_wiarchive.o
gcc.compile.c++ bin.v2/libs/stacktrace/build/gcc-13/release/link-static/threading-multi/visibility-hidden/addr2line.o
gcc.archive bin.v2/libs/stacktrace/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_stacktrace_addr2line.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_stacktrace_addr2line.a
boost-install.generate-cmake-variant- bin.v2/libs/stacktrace/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_stacktrace_addr2line-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_stacktrace_addr2line-1.85.0/libboost_stacktrace_addr2line-variant-static.cmake
gcc.compile.c++ bin.v2/libs/timer/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cpu_timer.o
...on 1600th target...
gcc.archive bin.v2/libs/timer/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_timer.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_timer.a
boost-install.generate-cmake-variant- bin.v2/libs/timer/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_timer-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_timer-1.85.0/libboost_timer-variant-static.cmake
gcc.compile.c++ bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cpp_main.o
gcc.archive bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_prg_exec_monitor.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_prg_exec_monitor.a
boost-install.generate-cmake-variant- bin.v2/libs/test/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_prg_exec_monitor-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_prg_exec_monitor-1.85.0/libboost_prg_exec_monitor-variant-static.cmake
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/xml_woarchive.o
In file included from ./boost/archive/impl/xml_woarchive_impl.ipp:42,
                 from libs/serialization/src/xml_woarchive.cpp:28:
./boost/archive/iterators/wchar_from_mb.hpp: In instantiation of ‘boost::archive::iterators::wchar_from_mb<Base>::sliding_buffer<T>::sliding_buffer() [with T = char; Base = boost::archive::iterators::xml_escape<const char*>]’:
./boost/archive/iterators/wchar_from_mb.hpp:131:31:   required from ‘boost::archive::iterators::wchar_from_mb<Base>::wchar_from_mb(T) [with T = const char*; Base = boost::archive::iterators::xml_escape<const char*>]’
./boost/archive/impl/xml_woarchive_impl.ipp:59:9:   required from ‘void boost::archive::save_iterator(std::wostream&, InputIterator, InputIterator) [with InputIterator = const char*; std::wostream = std::basic_ostream<wchar_t>]’
./boost/archive/impl/xml_woarchive_impl.ipp:100:17:   required from ‘void boost::archive::xml_woarchive_impl<Archive>::save(const char*) [with Archive = boost::archive::xml_woarchive]’
libs/serialization/src/xml_woarchive.cpp:35:16:   required from here
./boost/archive/iterators/wchar_from_mb.hpp:103:30: warning: member ‘boost::archive::iterators::wchar_from_mb<boost::archive::iterators::xml_escape<const char*> >::sliding_buffer<char>::m_buffer’ is used uninitialized [-Wuninitialized]
  103 |             m_next_available(m_buffer.begin()),
      |                              ^~~~~~~~
./boost/archive/iterators/wchar_from_mb.hpp: In instantiation of ‘boost::archive::iterators::wchar_from_mb<Base>::sliding_buffer<T>::sliding_buffer() [with T = wchar_t; Base = boost::archive::iterators::xml_escape<const char*>]’:
./boost/archive/iterators/wchar_from_mb.hpp:131:31:   required from ‘boost::archive::iterators::wchar_from_mb<Base>::wchar_from_mb(T) [with T = const char*; Base = boost::archive::iterators::xml_escape<const char*>]’
./boost/archive/impl/xml_woarchive_impl.ipp:59:9:   required from ‘void boost::archive::save_iterator(std::wostream&, InputIterator, InputIterator) [with InputIterator = const char*; std::wostream = std::basic_ostream<wchar_t>]’
./boost/archive/impl/xml_woarchive_impl.ipp:100:17:   required from ‘void boost::archive::xml_woarchive_impl<Archive>::save(const char*) [with Archive = boost::archive::xml_woarchive]’
libs/serialization/src/xml_woarchive.cpp:35:16:   required from here
./boost/archive/iterators/wchar_from_mb.hpp:103:30: warning: member ‘boost::archive::iterators::wchar_from_mb<boost::archive::iterators::xml_escape<const char*> >::sliding_buffer<wchar_t>::m_buffer’ is used uninitialized [-Wuninitialized]
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/url_view_base.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/url_view.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/segments_view.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/static_url.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/segments_ref.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/url.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/scheme.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/segments_encoded_view.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/segments_encoded_base.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/segments_base.o
gcc.compile.c++ bin.v2/libs/type_erasure/build/gcc-13/release/link-static/threading-multi/visibility-hidden/dynamic_binding.o
gcc.archive bin.v2/libs/type_erasure/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_type_erasure.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_type_erasure.a
boost-install.generate-cmake-variant- bin.v2/libs/type_erasure/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_type_erasure-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_type_erasure-1.85.0/libboost_type_erasure-variant-static.cmake
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/segments_encoded_ref.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/xml_wgrammar.o
gcc.archive bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_wserialization.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_wserialization.a
boost-install.generate-cmake-variant- bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_wserialization-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_wserialization-1.85.0/libboost_wserialization-variant-static.cmake
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/parse_query.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/pct_string_view.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/parse.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/url_base.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/encoding_opts.o
gcc.compile.c++ bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/xml_grammar.o
gcc.archive bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_serialization.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_serialization.a
boost-install.generate-cmake-variant- bin.v2/libs/serialization/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_serialization-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_serialization-1.85.0/libboost_serialization-variant-static.cmake
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/params_encoded_view.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/parse_path.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/params_ref.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/params_view.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/params_encoded_ref.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/params_base.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/ipv6_address.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/params_encoded_base.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/ipv4_address.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/error.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/decode_view.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/grammar/string_view_base.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/query_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/uri_reference_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/authority_view.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/relative_ref_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/uri_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/ipv6_address_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/ipv4_address_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/authority_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/absolute_uri_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/grammar/ci_string.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/origin_form_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/grammar/literal_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/grammar/error.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/grammar/dec_octet_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/grammar/delim_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/detail/url_impl.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/detail/segments_iter_impl.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/detail/vformat.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/detail/decode.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/detail/params_iter_impl.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/detail/except.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/detail/pct_format.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/detail/any_segments_iter.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/detail/replacement_field_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/detail/normalize.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/detail/format_args.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/detail/scheme_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/detail/userinfo_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/grammar/detail/recycled.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/detail/port_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/detail/any_params_iter.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/detail/relative_part_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/detail/ipv6_addrz_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/detail/pattern.o
...on 1700th target...
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/detail/ipvfuture_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/detail/ip_literal_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/detail/h16_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/detail/host_rule.o
gcc.compile.c++ bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/rfc/detail/hier_part_rule.o
gcc.archive bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_url.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_url.a
boost-install.generate-cmake-variant- bin.v2/libs/url/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_url-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_url-1.85.0/libboost_url-variant-static.cmake
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/link-static/threading-multi/visibility-hidden/wave_config_constant.o
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_atomic.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_atomic.so
boost-install.generate-cmake-config- bin.v2/libs/atomic/build/stage/boost_atomic-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_atomic-1.85.0/boost_atomic-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/atomic/build/stage/boost_atomic-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_atomic-1.85.0/boost_atomic-config-version.cmake
boost-install.generate-cmake-variant- bin.v2/libs/atomic/build/gcc-13/release/threading-multi/visibility-hidden/libboost_atomic-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_atomic-1.85.0/libboost_atomic-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/BoostDetectToolset-1.85.0.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/Boost-1.85.0/BoostConfig.cmake
boost-install.generate-cmake-config-version- bin.v2/tools/boost_install/BoostConfigVersion.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/Boost-1.85.0/BoostConfigVersion.cmake
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/link-static/threading-multi/visibility-hidden/token_ids.o
boost-install.generate-cmake-config- bin.v2/libs/headers/build/stage/boost_headers-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/headers/build/stage/boost_headers-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_headers-1.85.0/boost_headers-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_headers-1.85.0/boost_headers-config-version.cmake
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cpplexer/re2clex/aq.o
boost-install.generate-cmake-config- bin.v2/libs/charconv/build/stage/boost_charconv-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_charconv-1.85.0/boost_charconv-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/charconv/build/stage/boost_charconv-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_charconv-1.85.0/boost_charconv-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_chrono.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_chrono.so
boost-install.generate-cmake-config- bin.v2/libs/chrono/build/stage/boost_chrono-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_chrono-1.85.0/boost_chrono-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/chrono/build/stage/boost_chrono-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_chrono-1.85.0/boost_chrono-config-version.cmake
boost-install.generate-cmake-variant- bin.v2/libs/chrono/build/gcc-13/release/threading-multi/visibility-hidden/libboost_chrono-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_chrono-1.85.0/libboost_chrono-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_container.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_container.so
boost-install.generate-cmake-config- bin.v2/libs/container/build/stage/boost_container-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_container-1.85.0/boost_container-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/container/build/stage/boost_container-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_container-1.85.0/boost_container-config-version.cmake
boost-install.generate-cmake-variant- bin.v2/libs/container/build/gcc-13/release/threading-multi/visibility-hidden/libboost_container-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_container-1.85.0/libboost_container-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_context.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_context.so
boost-install.generate-cmake-config- bin.v2/libs/context/build/stage/boost_context-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_context-1.85.0/boost_context-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/context/build/stage/boost_context-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_context-1.85.0/boost_context-config-version.cmake
boost-install.generate-cmake-variant- bin.v2/libs/context/build/gcc-13/release/threading-multi/visibility-hidden/libboost_context-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_context-1.85.0/libboost_context-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/link-static/threading-multi/visibility-hidden/cpplexer/re2clex/cpp_re.o
boost-install.generate-cmake-config- bin.v2/libs/contract/build/stage/boost_contract-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_contract-1.85.0/boost_contract-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/contract/build/stage/boost_contract-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_contract-1.85.0/boost_contract-config-version.cmake
gcc.compile.c++ bin.v2/libs/coroutine/build/gcc-13/release/threading-multi/visibility-hidden/detail/coroutine_context.o
gcc.compile.c++ bin.v2/libs/coroutine/build/gcc-13/release/threading-multi/visibility-hidden/exceptions.o
gcc.compile.c++ bin.v2/libs/coroutine/build/gcc-13/release/threading-multi/visibility-hidden/posix/stack_traits.o
gcc.link.dll bin.v2/libs/coroutine/build/gcc-13/release/threading-multi/visibility-hidden/libboost_coroutine.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_coroutine.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_coroutine.so
boost-install.generate-cmake-config- bin.v2/libs/coroutine/build/stage/boost_coroutine-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_coroutine-1.85.0/boost_coroutine-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/coroutine/build/stage/boost_coroutine-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_coroutine-1.85.0/boost_coroutine-config-version.cmake
boost-install.generate-cmake-variant- bin.v2/libs/coroutine/build/gcc-13/release/threading-multi/visibility-hidden/libboost_coroutine-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_coroutine-1.85.0/libboost_coroutine-variant-shared.cmake
...on 1800th target...
gcc.compile.c++ bin.v2/libs/date_time/build/gcc-13/release/threading-multi/visibility-hidden/gregorian/greg_month.o
gcc.link.dll bin.v2/libs/date_time/build/gcc-13/release/threading-multi/visibility-hidden/libboost_date_time.so.1.85.0
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_date_time.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_date_time.so
boost-install.generate-cmake-config- bin.v2/libs/date_time/build/stage/boost_date_time-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_date_time-1.85.0/boost_date_time-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/date_time/build/stage/boost_date_time-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_date_time-1.85.0/boost_date_time-config-version.cmake
boost-install.generate-cmake-variant- bin.v2/libs/date_time/build/gcc-13/release/threading-multi/visibility-hidden/libboost_date_time-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_date_time-1.85.0/libboost_date_time-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/exception/build/gcc-13/release/link-static/threading-multi/visibility-hidden/clone_current_exception_non_intrusive.o
gcc.archive bin.v2/libs/exception/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_exception.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_exception.a
boost-install.generate-cmake-config- bin.v2/libs/exception/build/stage/boost_exception-config.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_exception-1.85.0/boost_exception-config.cmake
boost-install.generate-cmake-config-version- bin.v2/libs/exception/build/stage/boost_exception-config-version.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_exception-1.85.0/boost_exception-config-version.cmake
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/link-static/threading-multi/visibility-hidden/instantiate_cpp_literalgrs.o
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/link-static/threading-multi/visibility-hidden/instantiate_defined_grammar.o
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/link-static/threading-multi/visibility-hidden/instantiate_has_include_grammar.o
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/link-static/threading-multi/visibility-hidden/instantiate_predef_macros.o
gcc.compile.c++ bin.v2/libs/contract/build/gcc-13/release/threading-multi/visibility-hidden/contract.o
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/link-static/threading-multi/visibility-hidden/instantiate_cpp_grammar.o
gcc.link.dll bin.v2/libs/contract/build/gcc-13/release/threading-multi/visibility-hidden/libboost_contract.so.1.85.0
boost-install.generate-cmake-variant- bin.v2/libs/contract/build/gcc-13/release/threading-multi/visibility-hidden/libboost_contract-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_contract.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_contract.so
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_contract-1.85.0/libboost_contract-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/charconv/build/gcc-13/release/threading-multi/visibility-hidden/from_chars.o
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/link-static/threading-multi/visibility-hidden/instantiate_cpp_exprgrammar.o
gcc.compile.c++ bin.v2/libs/charconv/build/gcc-13/release/threading-multi/visibility-hidden/to_chars.o
gcc.link.dll bin.v2/libs/charconv/build/gcc-13/release/threading-multi/visibility-hidden/libboost_charconv.so.1.85.0
boost-install.generate-cmake-variant- bin.v2/libs/charconv/build/gcc-13/release/threading-multi/visibility-hidden/libboost_charconv-variant-shared.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_charconv.so.1.85.0
ln-UNIX /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_charconv.so
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_charconv-1.85.0/libboost_charconv-variant-shared.cmake
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/link-static/threading-multi/visibility-hidden/instantiate_re2c_lexer.o
gcc.compile.c++ bin.v2/libs/wave/build/gcc-13/release/link-static/threading-multi/visibility-hidden/instantiate_re2c_lexer_str.o
gcc.archive bin.v2/libs/wave/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_wave.a
boost-install.generate-cmake-variant- bin.v2/libs/wave/build/gcc-13/release/link-static/threading-multi/visibility-hidden/libboost_wave-variant-static.cmake
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/libboost_wave.a
common.copy /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib/cmake/boost_wave-1.85.0/libboost_wave-variant-static.cmake

...updated 1843 targets...


The Boost C++ Libraries were successfully built!

The following directory should be added to compiler include paths:

    /home/wowtt/wowtt/boost/BB/boost_1_85_0

The following directory should be added to linker library paths:

    /home/wowtt/wowtt/boost/BB/boost_1_85_0/stage/lib

```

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

