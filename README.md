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
