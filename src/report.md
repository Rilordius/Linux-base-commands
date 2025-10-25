1. Installing Ubuntu OS and Ubuntu version

<img src="./Screenshots/D01 Part1.png" alt="ncdu2" width="500"/>

2. Adding new user, command "cat /etc/passwd"

<img src="./Screenshots/D01 Part 2.png" alt="ncdu2" width="500"/>
<img src="./Screenshots/D01 Part2.2.png" alt="ncdu2" width="500"/>

3. Machine name

<img src="./Screenshots/D01 Part3.png" alt="ncdu2" width="500"/>

3.1 Time zone 

<img src="./Screenshots/D01 Part 3.1.png" alt="ncdu2" width="500"/>

3.2 Links 

<img src="./Screenshots/D01 Part 3.2.png" alt="ncdu2" width="500"/>

lo - loopback - используется для связи системы с самой собой для тестирования сетевых приложений локально. Всегда связан с IP-адресом 127.0.0.1. Не требуется физического сетевого подключения. 

3.3 Ip-address

<img src="./Screenshots/D01 Part 3.3.png" alt="ncdu2" width="500"/>

DHCP - Dynamic Host Configuration Protocol.

3.4 Внешний IP-адрес шлюза

<img src="./Screenshots/D01 Part 3.4.png" alt="ncdu2" width="500"/>

3.5 Внутренний IP-адрес шлюза 

<img src="./Screenshots/D01 Part 3.5.png" alt="ncdu2" width="500"/>

3.6 Установление статичных данных ip, gw, dns

<img src="./Screenshots/D01 Part 3.6.png" alt="ncdu2" width="500"/>

3.7 Перезагрузка виртуальной машины - команда "sudo reboot"

3.7.1 Ping 1.1.1.1

<img src="./Screenshots/D01 Part 3.7.1.png" alt="ncdu2" width="500"/>

3.7.2 Ping ya.ru

<img src="./Screenshots/D01 Part 3.7.2.png" alt="ncdu2" width="500"/>

4. OS update

<img src="./Screenshots/D01 Part4.png" alt="ncdu2" width="500"/>

5. Sudo - позволяет выполнять команды с правами суперпользователя, заправшивая пароль.

<img src="./Screenshots/D01 Part5.png" alt="ncdu2" width="500"/>

6. Time service

<img src="./Screenshots/D01 Part6.png" alt="ncdu2" width="500"/>

<img src="./Screenshots/D01 Part6.1.png" alt="ncdu2" width="500"/>

7. VIM:

<img src="./Screenshots/D01 Part 7.1.png" alt="ncdu2" width="500"/>

Для выхода с сохранением прописал команду :wq

Nano:

<img src="./Screenshots/D01 Part 7.2.png" alt="ncdu2" width="500"/>

Для выхода с сохранием: ctrl+x -> Yes -> Enter

JOE:

<img src="./Screenshots/D01 Part 7.3.png" alt="ncdu2" width="500"/>

Для выхода с сохранением: ctrl+k -> x

VIM.1

<img src="./Screenshots/D01 Part 7.4.png" alt="ncdu2" width="500"/>

Для выхода без сохранения: ESC (выход из режима редактирования) -> :q!

Nano.1:

<img src="./Screenshots/D01 Part 7.5.png" alt="ncdu2" width="500"/>

Для выхода без сохранения: ctrl+x -> No -> Enter

JOE.1: 

<img src="./Screenshots/D01 Part 7.6.png" alt="ncdu2" width="500"/>

Для выхода без сохранения: ctrl+c -> y

VIM.2 
Поиск слова (команда /<искомое_слово>):

<img src="./Screenshots/D01 Part 7.7.png" alt="ncdu2" width="500"/>

Замена слова:

<img src="./Screenshots/D01 Part 7.8.png" alt="ncdu2" width="500"/>

Nano.2

Поиск слова (команда ctrl + W, следующее совпадение alt + W)

<img src="./Screenshots/D01 Part 7.9.png" alt="ncdu2" width="500"/>

Замена слова:

<img src="./Screenshots/D01 Part 7.10.png" alt="ncdu2" width="500"/>

<img src="./Screenshots/D01 Part 7.11.png" alt="ncdu2" width="500"/>

JOE.2
Поиск слова (Команда ctrl+K, F)

<img src="./Screenshots/D01 Part 7.122.png" alt="ncdu2" width="500"/>

Замена слова (заменяемое слово -> новое слово -> y)

<img src="./Screenshots/D01 Part 7.13.png" alt="ncdu2" width="500"/>

8. SSHd download

<img src="./Screenshots/D01 Part 8.png" alt="ncdu2" width="500"/>

Автостарт:

<img src="./Screenshots/D01 Part 8.1.png" alt="ncdu2" width="500"/>

Перенастройка службы SSHdна порт 2022:

<img src="./Screenshots/D01 Part 8.2.png" alt="ncdu2" width="500"/>

<img src="./Screenshots/D01 Part 8.3.png" alt="ncdu2" width="500"/>

ps command:

<img src="./Screenshots/D01 Part 8.4.png" alt="ncdu2" width="500"/>

Команда ps - показывает состояние процессов
Флаг -f -  выводит максимум доступных данных
Флаг -L - показывает количество потоков в колонках LWP и NLWP
Флаг -C - выбирает процессы по имени команды

netstat -ten:

<img src="./Screenshots/D01 Part 8.5.png" alt="ncdu2" width="500"/>

-tan - выводит все активные подключения TCP + показывает сетевые адреса как числа.
Proto - протокол? используемый сокетом.
Recv-Q - счетчик байт, не скопированных программой поьзователя из этого сокета.
Send-Q - счетчик байт, не подтвержденных удаленным узлом.
Local Address - локальный адрес и номер порта сокета.
Foreign Address - удаленный адрес и номер порта сокета.
State - состояние (в нашем случае ожидаем вхядощих соединений)
0.0.0.0 - немаршрутизирумеый адрес IPv4, который можно использовать в разных целях (в основном адрес по умолчанию)

9. Установи и запусти утилиты top и htop.

Для установки команда: sudo apt install top

<img src="./Screenshots/D01 Part9.png" alt="ncdu2" width="500"/>

По выводу команды top определи и напиши в отчёте:

- uptime - 1:22,
- количество авторизованных пользователей - 1 user,
- среднюю загрузку системы - 0,00, 0,00, 0,00,
- общее количество процессов - 94 total,
- загрузку cpu - 0,0 us,
- загрузку памяти - 1971.6 total,
- pid процесса занимающего больше всего памяти - 1,
- pid процесса, занимающего больше всего процессорного времени - %CPU, все по 0.

В отчёт вставь скрин с выводом команды htop:

<img src="./Screenshots/D01 Part9.1.png" alt="ncdu2" width="500"/>

отсортированному по PID, PERCENT_CPU, PERCENT_MEM, TIME (для сортировки F6 и выбираем параметр);

PID

<img src="./Screenshots/D01 Part9.2.png" alt="ncdu2" width="500"/>

PERCENT_CPU

<img src="./Screenshots/D01 Part9.3.png" alt="ncdu2" width="500"/>

PERCENT_MEM

<img src="./Screenshots/D01 Part9.4.png" alt="ncdu2" width="500"/>

TIME

<img src="./Screenshots/D01 Part9.5.png" alt="ncdu2" width="500"/>

отфильтрованному для процесса sshd;

<img src="./Screenshots/D01 Part9.6.png" alt="ncdu2" width="500"/>

с процессом syslog, найденным, используя поиск;

<img src="./Screenshots/D01 Part9.7.png" alt="ncdu2" width="500"/>

с добавленным выводом hostname, clock и uptime.

<img src="./Screenshots/D01 Part9.8.png" alt="ncdu2" width="500"/>

<img src="./Screenshots/D01 Part9.9.png" alt="ncdu2" width="500"/>

10. Использование утилиты fdisk

<img src="./Screenshots/D01 Part10.png" alt="ncdu2" width="500"/>

Название жесткого диска - /dev/sda.

Его размер - 25 GiB (26843545600 bytes)

Количество секторов - 52428800

Раздела подкачки нет - поэтому swap нет.

11. Запусти команду df.

<img src="./Screenshots/D01 Part11.png" alt="ncdu2" width="500"/>

В отчёте напиши для корневого раздела (/):

размер раздела - 1992552 кб,

размер занятого пространства - 116340 кб, 

размер свободного пространства - 1754972 кб,
процент использования - 7%.

Определи и напиши в отчёт единицу измерения в выводе - килобайт.

11.1 Запусти команду df -Th.

<img src="./Screenshots/D01 Part11.1.png" alt="ncdu2" width="500"/>

В отчёте напиши для корневого раздела (/):

размер раздела - 2 Гб,

размер занятого пространства - 114 Мб,

размер свободного пространства 1,7 Гб,

процент использования - 7%.

Определи и напиши в отчёт тип файловой системы для раздела - ext4 (версия журналируемой файловой системы Linux).

12. Запусти команду du.

<img src="./Screenshots/Part12.png" alt="ncdu2" width="500"/>

Выведи размер папок /home, /var, /var/log (в байтах, в человекочитаемом виде).

<img src="./Screenshots/Part12.1.png" alt="ncdu2" width="500"/>

Выведи размер всего содержимого в /var/log (не общее, а каждого вложенного элемента, используя *).

<img src="./Screenshots/Part12.2.png" alt="ncdu2" width="500"/>

13. Установи утилиту ncdu.

<img src="./Screenshots/Part13.png" alt="ncdu2" width="500"/>

Выведи размер папок /home, /var, /var/log.

<img src="./Screenshots/Part13.1.png" alt="ncdu2" width="500"/>

<img src="./Screenshots/Part13.2.png" alt="ncdu2" width="500"/>

<img src="./Screenshots/Part13.3.png" alt="ncdu2" width="500"/>

14. Открой для просмотра:

/var/log/dmesg

<img src="./Screenshots/Part14.png" alt="ncdu2" width="500"/>

/var/log/syslog

<img src="./Screenshots/Part14.1.png" alt="ncdu2" width="500"/>

/var/log/auth.log

<img src="./Screenshots/Part14.2.png" alt="ncdu2" width="500"/>

Напиши в отчёте время последней успешной авторизации, имя пользователя и метод входа в систему - 25 Oct, 10:46:25, LOGIN.

<img src="./Screenshots/Part14.3.png" alt="ncdu2" width="500"/>

Перезапусти службу SSHd.
Вставь в отчёт скрин с сообщением о рестарте службы (искать в логах).

<img src="./Screenshots/Part14.4.png" alt="ncdu2" width="500"/>

15. Используя планировщик заданий, запусти команду uptime через каждые 2 минуты.

<img src="./Screenshots/cron15.png" alt="ncdu2" width="500"/>

<img src="./Screenshots/cron15.1.png" alt="ncdu2" width="500"/>

Дописал в файл */2 * * * *

Найди в системных журналах строчки (минимум две в заданном временном диапазоне) о выполнении.

<img src="./Screenshots/cron15.2.png" alt="ncdu2" width="500"/>

Выведи на экран список текущих заданий для CRON.

<img src="./Screenshots/cron15.3.png" alt="ncdu2" width="500"/>

Удали все задания из планировщика заданий.

<img src="./Screenshots/cron15.4.png" alt="ncdu2" width="500"/>