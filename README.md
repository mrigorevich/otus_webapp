# Развертывание веб приложения
### Описание/Пошаговая инструкция выполнения домашнего задания:
Варианты стенда:<br>
nginx + php-fpm (laravel/wordpress) + python (flask/django) + js(react/angular); :heavy_check_mark: <br>
nginx + java (tomcat/jetty/netty) + go + ruby;<br>
можно свои комбинации.<br>
Реализации на выбор:<br>
на хостовой системе через конфиги в /etc; :heavy_check_mark: <br>
деплой через docker-compose.<br>
________________________________________________________________________
Разворачивать сервисы будем конфигами на живой ВМ без использования docker (по возможности).<br>
Поднимаем стенд из [Vagrantfile](https://github.com/mrigorevich/otus_webapp/blob/main/Vagrantfile) .<br>
`vagrant up`<br><br>
На хостовой машине скопируем в shared ключи, созданные vagrant и перейдем в ВМ ansible.<br>
`cd shared && cp webapp_key ~/.ssh/`<br>
`chmod 600 ~/.ssh/*key`<br><br>
<img width="974" height="244" alt="image" src="https://github.com/user-attachments/assets/b25d1f1e-fa6d-443f-908d-a6185b394c6b" /><br><br>
Запускаем установку Laravel из [плейбука](https://github.com/mrigorevich/otus_webapp/blob/main/playbook.yml):<br>
`ansible-playbook -i hosts.ini playbook.yml -t laravel`<br><br>
После установки проверяем на ВМ webapp:<br>
`php -v && composer -V && laravel -V`<br><br>
<img width="711" height="249" alt="image" src="https://github.com/user-attachments/assets/99a1be3a-b799-4dbc-8461-53b9958ad075" /><br><br>
С хостовой машины зайдем на http://192.168.57.10 <br><br>
<img width="754" height="448" alt="image" src="https://github.com/user-attachments/assets/4ec90996-2340-46b3-9ecc-b789b6b1bf8a" /><br><br>
Сайт работает, первая часть готова.<br><br>
Запустим плей flaskr на ВМ ansible:<br>
`ansible-playbook -i hosts.ini playbook.yml -t flaskr`<br><br>
По окончании проверим на хостовой машине:<br><br>
<img width="974" height="207" alt="image" src="https://github.com/user-attachments/assets/fbed57ac-0723-44db-80a9-a903581356b0" /><br><br>
Вторая часть готова.<br><br>
Запустим плей react на ВМ ansible:<br>
`ansible-playbook -i hosts.ini playbook.yml -t react`<br><br>

И проверим на хостовой машине:<br><br>
<img width="974" height="736" alt="image" src="https://github.com/user-attachments/assets/ab8a0f4e-1bb9-4d0a-9288-4ab85241edd9" /><br><br>
На ВМ webapp посмотрим состояние всех трёх сайтов:<br><br>
<img width="974" height="154" alt="image" src="https://github.com/user-attachments/assets/8bef835b-593f-4597-9f4d-6e266b672287" /><br><br>
Все три сайта работают – задача выполнена.
