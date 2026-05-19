// Декларативный pipeline для учебного задания №2.
// Назначение: вывести в журнал сборки состояние блочных устройств
// и идентифицировать процесс, занимающий наибольший объём оперативной памяти.
//
// Автор: Зарипов Марат.

pipeline {

    agent any

    parameters {
        // Параметр позволяет на этапе запуска выбрать, сколько процессов
        // показывать в табличке. По умолчанию — 10, как в стандартном top.
        string(
            name: 'TOP_LIMIT',
            defaultValue: '10',
            description: 'Количество процессов, отображаемых в таблице верхних по памяти'
        )
        booleanParam(
            name: 'PRINT_LSBLK',
            defaultValue: true,
            description: 'Печатать ли расширенный вывод lsblk (blockdev/uuid/mountpoint)'
        )
    }

    environment {
        // Локаль форсируется, чтобы вывод системных утилит не зависел от
        // настроек агента и был воспроизводим между запусками.
        LC_ALL = 'C'
        LANG   = 'C'
    }

    options {
        timestamps()
        timeout(time: 5, unit: 'MINUTES')
        ansiColor('xterm')
        buildDiscarder(logRotator(numToKeepStr: '20'))
        disableConcurrentBuilds()
    }

    stages {

        stage('Подготовка') {
            steps {
                script {
                    echo "Пользователь сборки: ${env.BUILD_USER ?: 'jenkins'}"
                    echo "Рабочий каталог:     ${env.WORKSPACE}"
                    echo "Ветка / коммит:      ${env.GIT_BRANCH ?: '(нет данных)'} / ${env.GIT_COMMIT ?: '(нет данных)'}"
                    echo "Параметр TOP_LIMIT:  ${params.TOP_LIMIT}"
                    echo "Параметр PRINT_LSBLK: ${params.PRINT_LSBLK}"
                }
            }
        }

        stage('Анализ дисковой подсистемы') {
            steps {
                script {
                    if (isUnix()) {
                        echo '─── Размер и использование разделов (df) ───'
                        sh 'df -Ph'

                        if (params.PRINT_LSBLK) {
                            echo '─── Дерево блочных устройств (lsblk) ───'
                            // lsblk отсутствует на macOS, поэтому в случае ошибки
                            // выводится предупреждение и шаг не считается упавшим.
                            sh '''
                                if command -v lsblk >/dev/null 2>&1; then
                                    lsblk -o NAME,SIZE,FSTYPE,FSUSED,FSUSE%,MOUNTPOINT,UUID
                                else
                                    echo "WARN: утилита lsblk недоступна на данном агенте"
                                fi
                            '''
                        }

                        echo '─── Сводная таблица: точка монтирования и заполненность ───'
                        sh '''
                            df -Ph | awk 'NR>1 {
                                printf "  %-30s размер=%-8s занято=%-8s свободно=%-8s заполненность=%s\\n",
                                    $6, $2, $3, $4, $5
                            }'
                        '''
                    } else {
                        echo '─── Размер и использование разделов (Windows) ───'
                        bat 'wmic logicaldisk get DeviceID,VolumeName,FileSystem,Size,FreeSpace'
                    }
                }
            }
        }

        stage('Анализ оперативной памяти') {
            steps {
                script {
                    if (isUnix()) {
                        echo '─── Общее состояние памяти (free / vm_stat) ───'
                        sh '''
                            if command -v free >/dev/null 2>&1; then
                                free -h
                            else
                                # На macOS аналог free — vm_stat. Выводится как есть.
                                vm_stat 2>/dev/null || echo "WARN: ни free, ни vm_stat не доступны"
                            fi
                        '''

                        echo '─── Топ процессов по потреблению памяти (RSS) ───'
                        sh '''
                            LIMIT=''' + "${params.TOP_LIMIT}" + '''

                            HEADER=$(ps -axo pid,user,rss,pmem,comm | head -n 1)
                            DATA=$(ps -axo pid,user,rss,pmem,comm | tail -n +2 | sort -k3 -n -r)

                            echo "$HEADER"
                            echo "$DATA" | head -n "$LIMIT"

                            echo
                            echo "─── Процесс-лидер по потреблению памяти ───"
                            LEADER=$(echo "$DATA" | head -n 1)
                            echo "$HEADER"
                            echo "$LEADER"

                            NAME=$(echo "$LEADER" | awk '{for (i=5;i<=NF;i++) printf "%s%s", $i, (i==NF?"":" ")}')
                            RSS_KB=$(echo "$LEADER" | awk '{print $3}')
                            RSS_MB=$(( RSS_KB / 1024 ))

                            echo
                            echo "Итог: процесс \\"$NAME\\" использует $RSS_MB МБ оперативной памяти (RSS)."
                        '''
                    } else {
                        echo '─── Топ процессов по потреблению памяти (Windows) ───'
                        bat '''
                            @echo off
                            setlocal enabledelayedexpansion
                            tasklist /FO TABLE /NH | sort /R /+65 > top.txt
                            set /a "i=0"
                            for /f "tokens=1,5*" %%A in (top.txt) do (
                                if !i! lss %TOP_LIMIT% (
                                    echo %%A : %%B
                                    set /a "i+=1"
                                )
                            )
                            echo.
                            for /f "tokens=1,5*" %%A in (top.txt) do (
                                echo Процесс-лидер: %%A , потребление памяти %%B
                                goto :done
                            )
                            :done
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline завершён без ошибок. Журнал содержит результаты анализа.'
        }
        unstable {
            echo 'Pipeline завершён с предупреждениями. См. ::warning:: в журнале.'
        }
        failure {
            echo 'Pipeline завершился ошибкой. См. журнал шага выше.'
        }
        always {
            cleanWs()
        }
    }
}
