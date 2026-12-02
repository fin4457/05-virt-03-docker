# Домашнее задание к занятию 4 «Оркестрация группой Docker контейнеров на примере Docker Compose»
## Задача 1

https://hub.docker.com/repository/docker/fin44/custom-nginx/general  
https://hub.docker.com/r/fin44/custom-nginx  

## Задача 2

![alt text](https://github.com/fin4457/05-virt-03-docker/blob/main/images/task2.png)


## Задача 3
Команда docker attach подключает локальный терминал напрямую к стандартным потокам (STDIN, STDOUT, STDERR) главного процесса контейнера с PID 1.  
CTRL+C отправляет этому процессу сигнал прерывания SIGINT. Главный процесс завершил работу, сам контейнер также перешел в состояние Exited.  
![alt text](https://github.com/fin4457/05-virt-03-docker/blob/main/images/task3.png)
![alt text](https://github.com/fin4457/05-virt-03-docker/blob/main/images/task3_1.png)
![alt text](https://github.com/fin4457/05-virt-03-docker/blob/main/images/task3_2.png)
![alt text](https://github.com/fin4457/05-virt-03-docker/blob/main/images/task3_3.png)
![alt text](https://github.com/fin4457/05-virt-03-docker/blob/main/images/task3_4.png)

## Задача 4

![alt text](https://github.com/fin4457/05-virt-03-docker/blob/main/images/task5.png)
![alt text](https://github.com/fin4457/05-virt-03-docker/blob/main/images/task5_1.png)

## Задача 5


После удаления compose.yaml (в котором через include подключался portainer) Docker compose вывел предупреждение Found orphan containers ([task5-portainer-1]) for this project.  
Контейнер task5-portainer-1 всё ещё запущен в рамках этого проекта, но его описание тсутствует в текущем файле конфигурации (docker-compose.yaml), поэтому сompose считает его потерявшим привязку (orphan) и предлагает запустить команду с флагом --remove-orphans, чтобы автоматически остановить и удалить такие лишние контейнеры.  
![alt text](https://github.com/fin4457/05-virt-03-docker/blob/main/images/task6.png)
![alt text](https://github.com/fin4457/05-virt-03-docker/blob/main/images/task6_1.png)
![alt text](https://github.com/fin4457/05-virt-03-docker/blob/main/images/task6_2.png)
![alt text](https://github.com/fin4457/05-virt-03-docker/blob/main/images/task6_3.png)
![alt text](https://github.com/fin4457/05-virt-03-docker/blob/main/images/task6_4.png)
![alt text](https://github.com/fin4457/05-virt-03-docker/blob/main/images/task6_5.png)
![alt text](https://github.com/fin4457/05-virt-03-docker/blob/main/images/task6_6.png)
