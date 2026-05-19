# Задание №2. Pipeline-сборка в Jenkins

Автор: Зарипов Марат.

Решение учебного задания, описанного в `docs/Инструкция.docx`. В рамках
работы:

1. в Jenkins создаётся учётная запись пользователя (имя содержит фамилию);
2. для подключения к GitHub оформляется отдельный набор учётных данных
   (`Credentials`);
3. создаётся Pipeline-сборка, использующая Groovy-скрипт `Jenkinsfile`,
   расположенный в репозитории GitHub;
4. при запуске сборки в журнал выводится состояние дисковой подсистемы и
   процесс, занимающий наибольший объём оперативной памяти.

## Содержимое каталога

| Файл          | Описание                                                  |
|---------------|-----------------------------------------------------------|
| `Jenkinsfile` | Декларативный Groovy-pipeline, исполняемый Jenkins.       |
| `README.md`   | Настоящий документ.                                       |

## Структура Jenkinsfile

Pipeline построен по модели `Declarative Pipeline`. Использованы блоки
`parameters`, `environment`, `options` и `post`.

| Стадия                            | Назначение                                                                                |
|-----------------------------------|--------------------------------------------------------------------------------------------|
| **Подготовка**                    | Печать контекста сборки: пользователь, ветка, коммит, значения параметров.                |
| **Анализ дисковой подсистемы**    | Вывод `df -Ph`, опционально `lsblk`; сводная таблица по точкам монтирования.              |
| **Анализ оперативной памяти**     | `free -h` или `vm_stat`; топ процессов по RSS; идентификация процесса-лидера в МБ.        |

Параметры сборки:

| Имя           | Тип     | Значение по умолчанию | Назначение                                        |
|---------------|---------|-----------------------|---------------------------------------------------|
| `TOP_LIMIT`   | string  | `10`                  | Количество процессов в таблице верхних по памяти. |
| `PRINT_LSBLK` | boolean | `true`                | Печатать ли расширенный вывод `lsblk`.            |

В блоке `environment` принудительно установлена локаль `C`, чтобы вывод
утилит был воспроизводим между агентами с разной настройкой `LC_ALL`.

В блоке `options` включены `timestamps`, ограничение времени сборки
(5 минут), ротация старых сборок и запрет параллельного запуска. Опция
`ansiColor('xterm')` была удалена: на учебном стенде Jenkins не установлен
плагин AnsiColor, поэтому компилятор Groovy падает с `Invalid option type
"ansiColor"`.

В блоке `post` определены ответвления `success`, `unstable`, `failure` и
`always`, последнее очищает рабочий каталог.

## Порядок выполнения задания

### 1. Вход в Jenkins

URL стенда из инструкции:

```
http://176.12.69.23:8080/
```

Первичный вход выполняется учётной записью `admin` с паролем `adminpas123`.

### 2. Создание пользователя

`Manage Jenkins` → `Users` → `Create User`. Имя пользователя обязательно
содержит фамилию: например, `zaripov-marat` или `m.zaripov`. После создания
выполнить выход и повторный вход под собственной учётной записью.
Дальнейшие шаги выполняются от имени пользователя.

### 3. Создание Credentials для GitHub

`Manage Jenkins` → `Credentials` → пользовательский домен → `(global)` →
`Add Credentials`. Тип — `Username with password`. В поле `Username`
указывается логин GitHub, в поле `Password` — Personal Access Token (PAT)
с правом `repo:read`. Фактические значения:

| Поле          | Значение                                                  |
|---------------|-----------------------------------------------------------|
| `Username`    | GitHub-логин Зарипова Марата                              |
| `Password`    | Personal Access Token (PAT)                               |
| `ID`          | `GitHub-Zaripov`                                          |
| `Description` | Учётные данные GitHub для Pipeline `Zaripov-Jenkins-pipeline`. |

### 4. Создание Pipeline

`New Item` → имя `Zaripov-Jenkins-pipeline` → тип `Pipeline` → `OK`. В
разделе `Pipeline`:

- `Definition` — `Pipeline script from SCM`;
- `SCM` — `Git`;
- `Repository URL` — `https://github.com/Lutichek/DevOps-Jenkins.git`;
- `Credentials` — `GitHub-Zaripov` (созданные на предыдущем шаге);
- `Branches to build` — `*/main`;
- `Script Path` — `Jenkinsfile` (лежит в корне репозитория).

Сохранить → `Build Now`.

### 5. Фактический вывод сборки

Сборка `#1` пайплайна `Zaripov-Jenkins-pipeline` (commit
`6e31ff8d3ec4e70f98dfe643701702b9b5caa020`, ветка `origin/main`,
параметры `TOP_LIMIT=10`, `PRINT_LSBLK=true`) завершилась со статусом
**SUCCESS**. Ключевые фрагменты журнала:

```
─── Размер и использование разделов (df) ───
Filesystem      Size  Used Avail Use% Mounted on
overlay          15G  6.5G  7.4G  47% /
tmpfs            64M     0   64M   0% /dev
shm              64M     0   64M   0% /dev/shm
/dev/vda3        15G  6.5G  7.4G  47% /var/jenkins_home
tmpfs           479M     0  479M   0% /proc/acpi
tmpfs           479M     0  479M   0% /proc/scsi
tmpfs           479M     0  479M   0% /sys/firmware

─── Дерево блочных устройств (lsblk) ───
NAME    SIZE FSTYPE FSUSED FSUSE% MOUNTPOINT UUID
sr0    1024M
zram0   478M                      [SWAP]
vda      15G
|-vda1    2M
|-vda2  100M
`-vda3 14.9G          6.5G    44% /etc/hosts

─── Сводная таблица: точка монтирования и заполненность ───
  /                  размер=15G   занято=6.5G  свободно=7.4G  заполненность=47%
  /dev               размер=64M   занято=0     свободно=64M   заполненность=0%
  /dev/shm           размер=64M   занято=0     свободно=64M   заполненность=0%
  /var/jenkins_home  размер=15G   занято=6.5G  свободно=7.4G  заполненность=47%
  /proc/acpi         размер=479M  занято=0     свободно=479M  заполненность=0%
  /proc/scsi         размер=479M  занято=0     свободно=479M  заполненность=0%
  /sys/firmware     размер=479M  занято=0     свободно=479M  заполненность=0%

─── Общее состояние памяти (free / vm_stat) ───
              total        used        free      shared  buff/cache   available
Mem:           956Mi       911Mi        70Mi       3.9Mi        92Mi        45Mi
Swap:          477Mi       477Mi       136Ki

─── Топ процессов по потреблению памяти (RSS) ───
    PID USER       RSS %MEM COMMAND
      6 jenkins  599364 61.2 java
  13082 jenkins    3788  0.3 ps
  13075 jenkins    1780  0.1 sh
  13084 jenkins    1692  0.1 sort
  13044 jenkins    1576  0.1 sleep
  13066 jenkins    1568  0.1 sleep
  13077 jenkins    1536  0.1 sleep
  13083 jenkins    1532  0.1 tail
  13032 jenkins    1532  0.1 sleep
  13054 jenkins    1416  0.1 sleep

─── Процесс-лидер по потреблению памяти ───
    PID USER       RSS %MEM COMMAND
      6 jenkins  599364 61.2 java

Итог: процесс "java" использует 585 МБ оперативной памяти (RSS).
```

Интерпретация: Jenkins работает в контейнере на overlayfs (15 ГБ,
заполненность 47%); основной потребитель оперативной памяти — сама
JVM Jenkins (`java`, RSS ≈ 585 МБ при общем объёме памяти агента
≈ 956 МБ).

## Ссылки на решение

- **Jenkinsfile в GitHub:**
  https://github.com/Lutichek/DevOps-Jenkins/blob/main/Jenkinsfile
- **Pipeline в Jenkins:**
  http://176.12.69.23:8080/job/Zaripov-Jenkins-pipeline/
- **Последняя успешная сборка:**
  http://176.12.69.23:8080/job/Zaripov-Jenkins-pipeline/lastSuccessfulBuild/console
