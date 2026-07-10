## Part 1. Инструмент ipcalc

#### 1.1
1) 192.160.0.0
2) /24 или 11111111.11111111.11111111.00000000, 255.254.0.0 или 11111111.11111110.00000000.00000000, 255.255.255.240 или /28
3) 12.0.0.1 и 12.255.255.254, 12.167.0.1 и 12.167.255.254, 12.167.38.1 и 12.167.39.254, 0.0.0.1 и 15.255.255.254

#### 1.2
нет, да, да, нет

#### 1.3
1) 10.0.0.45, 192.168.4.2, 172.20.250.4, 172.16.255.255, 10.10.10.10 - только частные; 134.43.0.2, 172.0.2.1, 192.172.0.1, 172.68.0.2, 192.169.168.1 - можно публичные
2) 10.10.0.2, 10.10.10.10, 10.10.1.255


## Part 2. Статическая маршрутизация между двумя машинами

- Сетевые интерфейсы ![](screenshots/image-1.png) на ws1 ![](screenshots/image-2.png) и на ws2
- Измененный файл ![](screenshots/image-3.png) на ws1 ![](screenshots/image-4.png) и на ws2
- Перезапуск ![](screenshots/image-5.png)

#### 2.1
Статический маршрут и пинг ![](screenshots/image-6.png) на ws 1 ![](screenshots/image-7.png) и на ws2

#### 2.2
- Измененный файл ![](screenshots/image-8.png) на ws1 ![](screenshots/image-9.png) и на ws2
- Пинг ![](screenshots/image-10.png) на ws1 ![](screenshots/image-11.png) и на ws2


## Part 3. Утилита iperf3

#### 3.1
1 MB/s, 800000 Kbps, 1000 Mbps

#### 3.2
Измерение скорости ![](screenshots/image-12.png) на ws1 ![](screenshots/image-13.png) и на ws2


## Part 4. Сетевой экран

#### 4.1
- Файл ![](screenshots/image-14.png) на ws1 ![](screenshots/image-15.png) и на ws2
- Запуск ![](screenshots/image-16.png) на ws1 ![](screenshots/image-17.png) и на ws2
- На ws1 первым записано запрещающее правило, поэтому оно будет всегда выполняться (выполняется первое, под которое подходит пакет). На ws2 всегда разрешающее, то есть ws2 можно пингануть

#### 4.2
- Вывод команд ![](screenshots/image-18.png)


## Part 5. Статическая маршрутизация сети

#### 5.1
- Файл ![](screenshots/image-19.png) на ws11, ![](screenshots/image-20.png) на ws21, ![](screenshots/image-21.png) на ws22, ![](screenshots/image-22.png) на r1 ![](screenshots/image-23.png) и на r2
- Вывод команд ![](screenshots/image-24.png) на ws11, ![](screenshots/image-25.png) на ws21, ![](screenshots/image-26.png) на ws22, ![](screenshots/image-27.png) на r1 ![](screenshots/image-28.png) и на r2

#### 5.2
- Вывод команды ![](screenshots/image-29.png)
- Содержание файла ![](screenshots/image-30.png)

#### 5.3
- Содержимое файла ![](screenshots/image-31.png) на ws11, ![](screenshots/image-32.png) на ws21 ![](screenshots/image-33.png) и на ws22
- Вывод команд ![](screenshots/image-34.png) на ws11, ![](screenshots/image-35.png) на ws21 ![](screenshots/image-36.png) и на ws22
- Пинг ![](screenshots/image-37.png) на ws11 ![](screenshots/image-38.png) и на r2

#### 5.4
- Содержание файла ![](screenshots/image-39.png) на r1 ![](screenshots/image-40.png) и на r2
К примеру из задания надо также дописать маску сети!
- Вывод команды ![](screenshots/image-41.png) на r1 ![](screenshots/image-42.png) и на r2
- Команда ![](screenshots/image-43.png) на ws11
- Они на одном интерфейсе. Но для всех известных адресов отправка идет в их направлении, и только для неизвестных в направлении default gateway

#### 5.5
- Трассировка ![](screenshots/image-44.png) на ws11 ![](screenshots/image-45.png) и на r1
- TTL увеличивается на 1 для определения каждого последующего узла

#### 5.6
- Пинг ![](screenshots/image-46.png) на ws11 ![](screenshots/image-47.png) и на r1


## Part 6. Динамическая настройка IP с помощью DHCP

- Измененные файлы ![](screenshots/image-48.png) dhcpd.conf ![](screenshots/image-49.png) и resolv.conf
- Вывод команд ![](screenshots/image-50.png)
- Содержание файла ![](screenshots/image-51.png)
- Настройка r1 и ws11: ![](screenshots/image-52.png) dhcpd.conf, ![](screenshots/image-53.png) resolv.conf ![](screenshots/image-54.png) и тесты
- Обновление ip адреса ![](screenshots/image-55.png)
- Освободили текущий адрес и запросили новый


## Part 7. NAT

- Содержание файла ![](screenshots/image-56.png)
- Вывод команды ![](screenshots/image-57.png)
- Проверка соединения ![](screenshots/image-58.png)
- Проверка с доп. правилом ![](screenshots/image-59.png)
- Содержание файла ![](screenshots/image-60.png)
- Подключение ![](screenshots/image-61.png) с ws22 ![](screenshots/image-62.png) и с r1


## Part 8. Дополнительно. Знакомство с SSH Tunnels

- Local TCP forwarding ![](screenshots/image-63.png) первый терминал ![](screenshots/image-64.png) и второй
После успешного подключения к SSH-серверу на ws22, на ws21 SSH-клиент начинает слушать порт 9999. При подключении к порту 9999 на ws21, SSH-сервер на ws22 устанавливает соединение с localhost (коим и является для себя самого ws22) на порт 80 и передает по этому соединению данные, принятые ssh-клиентом на ws21 на порт 9999.
- Remote TCP forwarding ![](screenshots/image-65.png) на ws22 ![](screenshots/image-66.png) и на ws11
После успешного подключения, на ws11 SSH-сервер начинает слушать порт 9999. При подключении к порту 9999 на ws11, SSH-клиент на ws22 устанавливает соединение с localhost (коим и является для себя самого ws22) на порт 80 и передает по этому соединению данные, принятые ssh-сервером на ws11 на порт 9999.