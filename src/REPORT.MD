## Отчёт по проекту DO7_Docker_Compose
Выполнил: LimonJohn

## Part 1

> Историческая заметка: команды и имена VM ниже относятся к исходному запуску. Имена доменов зависят от каталога клонирования; проверяйте их через `virsh list --all`.
>
> Отдельное замечание по безопасности: исходный публичный образ `elinorco/session-service:v3.0` содержит реальный JWT private key. Использовать его нельзя: ключ нужно ротировать, а образы пересобрать. В текущих исходниках `privateKey` и `publicKey` заменены на `CHANGE_ME`.

 - Замечания  
Пароль лежит в слое образа, кто угодно сможет его прочитать  
Требование по заданию
```bash
- SecretsUsedInArgOrEnv: Do not use ARG or ENV instructions for sensitive data (ENV "POSTGRES_PASSWORD") (line 13)
```
 - Создать образы session-service
```bash
docker build -t session-service:1.0 .
docker build --target build -t session-service:1.0-builder .
```
 - Отобразить размер собранных образов любого сервиса различными способами
![Pt1_img-size.png](screenshots/Pt1_img-size.png) 
    - session-service:1.0 **304 MB / 102 MB**  
session-service:1.0-builder **654 MB / 241 MB**

 - session-service Dockerfile:
```Dockerfile
FROM eclipse-temurin:8-jdk-alpine AS build
WORKDIR /src
ENV MAVEN_OPTS=-Djdk.tls.client.protocols=TLSv1.2
COPY mvnw pom.xml ./
COPY .mvn ./.mvn/
RUN ./mvnw dependency:go-offline
COPY src ./src
RUN ./mvnw package -DskipTests

FROM eclipse-temurin:8-jre-alpine AS run
WORKDIR /src
RUN apk add --no-cache bash
COPY --from=build /src/target/*.jar ./app.jar
COPY wait-for-it.sh ./
ENV POSTGRES_HOST=127.0.0.1\
    POSTGRES_PORT=5432\
    POSTGRES_USER=postgres\
    POSTGRES_PASSWORD=postgres\
    POSTGRES_DB=users_db
EXPOSE 8081
CMD bash /src/wait-for-it.sh -h 127.0.0.1 -p 5432 -- java -jar app.jar
```

 - hotel-service Dockerfile:
```Dockerfile
FROM eclipse-temurin:8-jdk-alpine AS build
WORKDIR /src
ENV MAVEN_OPTS=-Djdk.tls.client.protocols=TLSv1.2
COPY mvnw pom.xml ./
COPY .mvn ./.mvn/
RUN ./mvnw dependency:go-offline
COPY src ./src
RUN ./mvnw package -DskipTests

FROM eclipse-temurin:8-jre-alpine AS run
WORKDIR /src
RUN apk add --no-cache bash
COPY --from=build /src/target/*.jar ./app.jar
COPY wait-for-it.sh ./
ENV POSTGRES_HOST=127.0.0.1\
    POSTGRES_PORT=5432\
    POSTGRES_USER=postgres\
    POSTGRES_PASSWORD=postgres\
    POSTGRES_DB=hotel_db
EXPOSE 8082
CMD bash /src/wait-for-it.sh -h 127.0.0.1 -p 5432 -- java -jar app.jar
```

 - payment-service Dockerfile:
```Dockerfile
FROM eclipse-temurin:8-jdk-alpine AS build
WORKDIR /src
ENV MAVEN_OPTS=-Djdk.tls.client.protocols=TLSv1.2
COPY mvnw pom.xml ./
COPY .mvn ./.mvn/
RUN ./mvnw dependency:go-offline
COPY src ./src
RUN ./mvnw package -DskipTests

FROM eclipse-temurin:8-jre-alpine AS run
WORKDIR /src
RUN apk add --no-cache bash
COPY --from=build /src/target/*.jar ./app.jar
COPY wait-for-it.sh ./
ENV POSTGRES_HOST=127.0.0.1\
    POSTGRES_PORT=5432\
    POSTGRES_USER=postgres\
    POSTGRES_PASSWORD=postgres\
    POSTGRES_DB=payments_db
EXPOSE 8084
CMD bash /src/wait-for-it.sh -h 127.0.0.1 -p 5432 -- java -jar app.jar
```

 - loyalty-service Dockerfile:
```Dockerfile
FROM eclipse-temurin:8-jdk-alpine AS build
WORKDIR /src
ENV MAVEN_OPTS=-Djdk.tls.client.protocols=TLSv1.2
COPY mvnw pom.xml ./
COPY .mvn ./.mvn/
RUN ./mvnw dependency:go-offline
COPY src ./src
RUN ./mvnw package -DskipTests

FROM eclipse-temurin:8-jre-alpine AS run
WORKDIR /src
RUN apk add --no-cache bash
COPY --from=build /src/target/*.jar ./app.jar
COPY wait-for-it.sh ./
ENV POSTGRES_HOST=127.0.0.1\
    POSTGRES_PORT=5432\
    POSTGRES_USER=postgres\
    POSTGRES_PASSWORD=postgres\
    POSTGRES_DB=balancers_db
EXPOSE 8085
CMD bash /src/wait-for-it.sh -h 127.0.0.1 -p 5432 -- java -jar app.jar
```

 - report-service Dockerfile:
```Dockerfile
FROM eclipse-temurin:8-jdk-alpine AS build
WORKDIR /src
ENV MAVEN_OPTS=-Djdk.tls.client.protocols=TLSv1.2
COPY mvnw pom.xml ./
COPY .mvn ./.mvn/
RUN ./mvnw dependency:go-offline
COPY src ./src
RUN ./mvnw package -DskipTests

FROM eclipse-temurin:8-jre-alpine AS run
WORKDIR /src
RUN apk add --no-cache bash
COPY --from=build /src/target/*.jar ./app.jar
COPY wait-for-it.sh ./
ENV POSTGRES_HOST=127.0.0.1\
    POSTGRES_PORT=5432\
    POSTGRES_USER=postgres\
    POSTGRES_PASSWORD=postgres\
    POSTGRES_DB=statistics_db
EXPOSE 8086
CMD bash /src/wait-for-it.sh -h 127.0.0.1 -p 5432 -- bash /src/wait-for-it.sh -h 127.0.0.1 -p 5672 -- java -jar app.jar
```

 - booking-service Dockerfile:
```Dockerfile
FROM eclipse-temurin:8-jdk-alpine AS build
WORKDIR /src
ENV MAVEN_OPTS=-Djdk.tls.client.protocols=TLSv1.2
COPY mvnw pom.xml ./
COPY .mvn ./.mvn/
RUN ./mvnw dependency:go-offline
COPY src ./src
RUN ./mvnw package -DskipTests

FROM eclipse-temurin:8-jre-alpine AS run
WORKDIR /src
RUN apk add --no-cache bash
COPY --from=build /src/target/*.jar ./app.jar
COPY wait-for-it.sh ./
ENV POSTGRES_HOST=127.0.0.1\
    POSTGRES_PORT=5432\
    POSTGRES_USER=postgres\
    POSTGRES_PASSWORD=postgres\
    POSTGRES_DB=reservations_db
EXPOSE 8083
CMD bash /src/wait-for-it.sh -h 127.0.0.1 -p 5432 -- bash /src/wait-for-it.sh -h 127.0.0.1 -p 5672 -- java -jar app.jar
```

 - gateway-service-service Dockerfile:
```Dockerfile
FROM eclipse-temurin:8-jdk-alpine AS build
WORKDIR /src
ENV MAVEN_OPTS=-Djdk.tls.client.protocols=TLSv1.2
COPY mvnw pom.xml ./
COPY .mvn ./.mvn/
RUN ./mvnw dependency:go-offline
COPY src ./src
RUN ./mvnw package -DskipTests

FROM eclipse-temurin:8-jre-alpine AS run
WORKDIR /src
RUN apk add --no-cache bash
COPY --from=build /src/target/*.jar ./app.jar
COPY wait-for-it.sh ./
EXPOSE 8087
CMD java -jar app.jar
```
 - **Примечание:** в связи с *деятельностью* определённых *формирований*, установка соединения по TLS v1.3 (QUIC) невозможна.  
 **Решение:** использовать уязвимый к перехвату и анализу способ handshake'а `ENV MAVEN_OPTS=-Djdk.tls.client.protocols=TLSv1.2`  

 - docker-compose.yml:
 ```yaml
services:
    booking:
        build: "./services/booking-service"
        environment:
            POSTGRES_HOST: db
            POSTGRES_PORT: 5432
            POSTGRES_USER: postgres
            POSTGRES_PASSWORD: postgres
            POSTGRES_DB: reservations_db
            RABBIT_MQ_HOST: rabbitmq
            RABBIT_MQ_PORT: 5672
            RABBIT_MQ_USER: guest
            RABBIT_MQ_PASSWORD: guest
            RABBIT_MQ_QUEUE_NAME: messagequeue
            RABBIT_MQ_EXCHANGE: messagequeue-exchange
            HOTEL_SERVICE_HOST: hotel
            HOTEL_SERVICE_PORT: 8082
            PAYMENT_SERVICE_HOST: payment
            PAYMENT_SERVICE_PORT: 8084
            LOYALTY_SERVICE_HOST: loyalty
            LOYALTY_SERVICE_PORT: 8085
        command: bash /src/wait-for-it.sh -h db -p 5432 -- bash /src/wait-for-it.sh -h rabbitmq -p 5672 -- java -jar app.jar
        depends_on: [db, rabbitmq]
    gateway:
        build: "./services/gateway-service"
        ports:
            - 8087:8087
        environment:
            SESSION_SERVICE_HOST: session
            SESSION_SERVICE_PORT: 8081
            HOTEL_SERVICE_HOST: hotel
            HOTEL_SERVICE_PORT: 8082
            BOOKING_SERVICE_HOST: booking
            BOOKING_SERVICE_PORT: 8083
            PAYMENT_SERVICE_HOST: payment
            PAYMENT_SERVICE_PORT: 8084
            LOYALTY_SERVICE_HOST: loyalty
            LOYALTY_SERVICE_PORT: 8085
            REPORT_SERVICE_HOST: report
            REPORT_SERVICE_PORT: 8086
        command: java -jar app.jar
        depends_on: [session, hotel, booking, loyalty, report]
    hotel:
        build: "./services/hotel-service"
        environment:
            POSTGRES_HOST: db
            POSTGRES_PORT: 5432
            POSTGRES_USER: postgres
            POSTGRES_PASSWORD: postgres
            POSTGRES_DB: hotels_db
        command: bash /src/wait-for-it.sh -h db -p 5432 -- java -jar app.jar
        depends_on: [db]
    loyalty:
        build: "./services/loyalty-service"
        environment:
            POSTGRES_HOST: db
            POSTGRES_PORT: 5432
            POSTGRES_USER: postgres
            POSTGRES_PASSWORD: postgres
            POSTGRES_DB: balances_db
        command: bash /src/wait-for-it.sh -h db -p 5432 -- java -jar app.jar
        depends_on: [db]
    payment:
        build: "./services/payment-service"
        environment:
            POSTGRES_HOST: db
            POSTGRES_PORT: 5432
            POSTGRES_USER: postgres
            POSTGRES_PASSWORD: postgres
            POSTGRES_DB: payments_db
        command: bash /src/wait-for-it.sh -h db -p 5432 -- java -jar app.jar
        depends_on: [db]
    report:
        build: "./services/report-service"
        environment:
            POSTGRES_HOST: db
            POSTGRES_PORT: 5432
            POSTGRES_USER: postgres
            POSTGRES_PASSWORD: postgres
            POSTGRES_DB: statistics_db
            RABBIT_MQ_HOST: rabbitmq
            RABBIT_MQ_PORT: 5672
            RABBIT_MQ_USER: guest
            RABBIT_MQ_PASSWORD: guest
            RABBIT_MQ_QUEUE_NAME: messagequeue
            RABBIT_MQ_EXCHANGE: messagequeue-exchange
        command: bash /src/wait-for-it.sh -h db -p 5432 -- bash /src/wait-for-it.sh -h rabbitmq -p 5672 -- java -jar app.jar
        depends_on: [db, rabbitmq]
    session:
        build: "./services/session-service"
        ports:
            - 8081:8081
        environment:
            POSTGRES_HOST: db
            POSTGRES_PORT: 5432
            POSTGRES_USER: postgres
            POSTGRES_PASSWORD: postgres
            POSTGRES_DB: users_db
        command: bash /src/wait-for-it.sh -h db -p 5432 -- java -jar app.jar
        depends_on: [db]
    db:
        image: "postgres:15.1-alpine"
        environment:
            POSTGRES_PASSWORD: postgres
            POSTGRES_USER: postgres
            POSTGRES_DB: users_db
        volumes:
            - pg_data:/var/lib/postgresql/data
            - ./services/database/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    rabbitmq:
        image: "rabbitmq:3-management-alpine"
        environment:
            RABBIT_MQ_HOST: rabbitmq
            RABBIT_MQ_PORT: 5672
            RABBIT_MQ_USER: guest
            RABBIT_MQ_PASSWORD: guest

volumes:
    pg_data:      
```
 - К одному из сервисов не указал все переменные для доступа к базе, из-за чего Spring сыпал ошибками, все сервисы валились по цепочке. Поправил.

 - Сборка и развёртывание
```bash
docker-compose build
docker-compose up
```
![docker-compose build1](screenshots/Pt1_build-1.png)
![docker-compose build2](screenshots/Pt1_build-2.png)
![docker-compose build3](screenshots/Pt1_build-3.png)

```bash
docker ps
```
![docker ps](screenshots/Pt1_ps.png)

 - Прогнать тесты
``` bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.8/install.sh | bash 
source ~/.bashrc
nvm install --lts
npm install -g newman
newman run application_tests.postman_collection.json
```
![postman1](screenshots/Pt1_postman1.png)
![postman2](screenshots/Pt1_postman2.png)
 - Почему `postman cli` + `newman`, а не `Postman Desktop`:
   - Требует регистрацию
   - Ограничение на количество тестов
   

## Part 2

#### Пункт 1. Установка и инициализация Vagrant, Vagrantfile для одной виртуальной машины, перенос исходного кода

 - Среда

Окружение - WSL2 (Debian 13). Официальная инструкция HashiCorp на Debian не работает, но Vagrant уже есть в `debian/trixie/main`.

 - Установка

```bash
sudo apt update
sudo apt install -y vagrant libvirt-daemon-system qemu-system-x86 libvirt-clients
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt,kvm "$USER"
vagrant plugin install vagrant-libvirt
```

После `usermod` нужно перелогиниться в WSL, иначе членство в группах не подхватится. Проверка:

```bash
vagrant --version
vagrant plugin list
id -nG | tr ' ' '\n' | grep -E 'kvm|libvirt'
```

 - Переменные окружения в `~/.bashrc`:
   - `VAGRANT_WSL_ENABLE_WINDOWS_ACCESS="1"` - снимает блокировку, которую вносит сам Vagrant.

   - `LIBVIRT_DEFAULT_URI=qemu:///system` - без неё `virsh` по умолчанию смотрит в `qemu:///session`, где сетей нет вообще

   - `VAGRANT_DOTFILE_PATH="$HOME/.vagrant/do7"` - каталог данных Vagrant с приватными ключами.

 - Добавление образа

```bash
vagrant box add debian/bookworm64 --provider libvirt
```

 - Vagrantfile

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"

  config.vm.define "manager01" do |manager01|
    manager01.vm.hostname = "manager01"

    manager01.vm.provider "libvirt" do |lv|
      lv.memory = 2048
      lv.cpus = 2
    end

    manager01.vm.network "private_network", ip: "192.168.122.10"

    manager01.vm.synced_folder ".", "/vagrant", disabled: true
  end
end
```

Замечания по конфигурации:
 - адрес `192.168.122.10` взят из подсети `192.168.122.0/24` стандартной сети libvirt
 - автоматический mount отключён намеренно: плагин `vagrant-libvirt`
 умеет только `9p` и `virtiofs`, а каталог на `/mnt/d` пришлось бы сначала протащить в гостя через 9p хоста WSL, а потом ещё раз в виртуалку
 - Запуск виртуальной машины

```bash
vagrant up
```

Состояние и параметры домена:

```bash
vagrant status
virsh -c qemu:///system list --all
virsh -c qemu:///system dominfo <domain>
```


Адреса внутри гостя:

```bash
vagrant ssh -c 'ip -4 addr show | grep "inet "'
```

`eth0` - служебная сеть управления, которую создаёт `vagrant-libvirt` (`vagrant-libvirt`, `192.168.121.0/24`), по ней идёт SSH. `eth1` - адрес из `private_network`. Обе сети созданы самим плагином:

```bash
virsh -c qemu:///system net-list --all
```

![Pt2_up](screenshots/Pt2_up.png)

#### Пункт 2. Проверка через консоль, остановка и уничтожение виртуальной машины

 - Перенос исходного кода

Так как mount отключён, переношу вручную. Адрес гостя берётся из `vagrant ssh-config`, а не пишется руками - он выдаётся по DHCP и при следующем запуске меняется:

```bash
vagrant ssh -c 'sudo mkdir -p /vagrant && sudo chown vagrant:vagrant /vagrant'
vagrant ssh-config > /tmp/ssh_config_manager01
scp -F /tmp/ssh_config_manager01 -r src manager01:/vagrant/
```
 - Проверка через консоль

```bash
vagrant ssh -c 'ls -la /vagrant/src'
```

![Pt2_ssh1](screenshots/Pt2_ssh1.png)
![Pt2_ssh2](screenshots/Pt2_ssh2.png)
![Pt2_ssh3](screenshots/Pt2_ssh3.png)
![Pt2_ssh4](screenshots/Pt2_ssh4.png)
![Pt2_ssh5](screenshots/Pt2_ssh5.png)
![Pt2_ssh6](screenshots/Pt2_ssh6.png)

 - Остановка и уничтожение виртуальной машины

```bash
vagrant halt
vagrant status
```

```bash
vagrant destroy -f
```

Проверка, что машина удалена полностью:

```bash
vagrant status
virsh -c qemu:///system list --all
```

![Pt2_destroy](screenshots/Pt2_destroy.png)
## Part 3

#### Пункт 1. Модификация Vagrantfile под три машины, установка Docker, инициализация и подключение к Docker Swarm

Три машины: `manager01`, `worker01`, `worker02`. Скрипты лежат в `src/scripts/`, их запускает provisioner.

Все три гостя получают vagrant ssh и интернет через NAT по eth0 в сети `192.168.121.0/24`, которую создаёт `vagrant-libvirt`. Адреса нод Swarm туда не попадают - для них выделена отдельная сеть `192.168.200.0/24` (libvirt-сеть `do7-cluster`, которую провайдер создаёт сам при первом `vagrant up`). В ней отключён DHCP, адреса статические и фиксированные:

```ruby
manager_addr = "192.168.200.101"
worker01_addr = "192.168.200.102"
worker02_addr = "192.168.200.103"

config.vm.network "private_network", ip: manager_addr,
  libvirt__network_name: "do7-cluster",
  libvirt__dhcp_enabled: false
```

Сети намеренно разные подсети: если eth0 (DHCP, `121.0/24`) и eth1 (статика, `200.0/24`) окажутся в одном `121.0/24`, ядро для двух равных маршрутов берёт первый - eth0 - и адрес источника всего кластерного трафика (регистрация ноды в swarm, VXLAN оверлея) становится динамическим. Отдельная подсеть убирает неоднозначность выбора: `--advertise-addr` для `swarm init` и `swarm join` задан явно через переменную окружения, которую provisioner передаёт из Vagrantfile.

Порты пробрасываются с менеджера для доступа из Windows-браузера: `8000` на прокси и `8001` на Portainer. `8081` и `8087` тоже проброшены - чтобы показать, что прямой доступ к session и gateway закрыт.

 - Установка Docker

`src/scripts/install-docker.sh` ставит Docker CE из официального репозитория Debian, запускает его и добавляет пользователя в группу `docker`. Скрипт идемпотентен: при повторном прогоне, который происходит при каждом `vagrant up --provision`, он только проверяет версию и ничего не ломает.

 - Инициализация Swarm

`src/scripts/swarm-init.sh` берёт адрес ноды из обязательной переменной `SWARM_ADVERTISE_ADDR` и инициализирует Swarm, попутно проставляя метку `role=manager`. Метка нужна для `placement.constraints` в compose-файлах - без неё ограничение `node.labels.role == manager` не совпадёт ни с одной нодой и стек не поднимется. Воркерам хватает этой же метки, поэтому ставить `role=worker` вручную не нужно.

```bash
docker swarm init --advertise-addr "$SWARM_ADVERTISE_ADDR"
docker node update --label-add role=manager "$(hostname)"
```

Адрес не вычисляется из маршрута по умолчанию: тогда нода рекламировала бы DHCP-адрес eth0, меняющийся при каждом ребуте, и у менеджера в списке нод появились бы динамические адреса. Статику задаёт Vagrantfile, скрипт просто обязан её получить - при пустой переменной он падает с понятной ошибкой.

Метку ставлю по имени ноды, а не по `self`: на этой версии Docker значение `self` в `node update` не резолвится.

 - Подключение воркеров

Токен воркеры получают сами по ssh с менеджера - так не нужно вручную переносить его между машинами. Так же, как и менеджер, нода рекламирует адрес из переменной окружения - `swarm join --advertise-addr` гарантирует, что менеджер увидит её статический адрес, а не DHCP-адрес eth0:

```bash
docker swarm join --token SWMTKN-1-... --advertise-addr "$SWARM_ADVERTISE_ADDR" \
  192.168.200.101:2377
```

Provisioner'ы могут выполняться параллельно при `vagrant up --parallel`, поэтому скрипт сначала ждёт открытия порта `2377` с повторами, потом забирает `docker swarm join-token`:

 - Запуск кластера

```bash
vagrant up --provision
```

Состав кластера:

```
ID                            HOSTNAME    STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
08yb761s49fglru5je6v2ajxq *   manager01   Ready     Active         Leader           26.1.4
mjy30v6y7rru7ony314t2gca0     worker01    Ready     Active                          26.1.4
dr9g9kn5yjbs8tc484de5wppi     worker02    Ready     Active                          26.1.4
```

На момент инициализации у всех трёх нод `Status.Addr` - статические адреса `192.168.200.101-103`, а не DHCP: это видно и в `docker node ls`, и в записи каждой ноды (`docker node inspect`).

![Pt3_swarm](screenshots/Pt3_swarm.png)

#### Пункт 2. Загрузка образов на Docker Hub и переход Compose на них

Семь образов из Pt1 переименованы и запушены в Docker Hub по одному репозиторию на сервис, тег `v3.0`. Репозитории публичные, чтобы воркеры и Portainer тянули образы без логина:

```bash
docker tag src-gateway:latest elinorco/gateway-service:v3.0
docker push elinorco/gateway-service:v3.0
```

Логин делаю через `--password-stdin`, чтобы токен не попал в историю команд:

```bash
printf '%s' "$TOKEN" | docker login --username elinorco --password-stdin
```

Основной compose для Pt3 лежит отдельно - `src/docker-compose.swarm.yml`, а `src/docker-compose.yml` из Pt1 не тронут. Отличия от него:

 - `build` заменён на `image`: swarm не умеет собирать образы, он их только раздаёт по узлам
 - `depends_on` в swarm игнорируется. `healthcheck` показывает готовность сервиса, но не задаёт порядок запуска; поэтому приложение само ждёт зависимости через `wait-for-it.sh`
 - `init.sql` подключён через `configs`, а не через бинд. В swarm бинд резолвится на том узле, где бежит задача, а не на том, где лежит файл: в Pt2 это было незаметно, потому что хост был один, теперь база уехала бы на воркер и осталась бы пустой. Swarm-конфиг раздаётся через raft на все узлы, поэтому база поднимается где угодно
 - у `gateway` и `session` убран `ports` - они доступны только через прокси

```bash
cd src
sudo docker stack deploy -c docker-compose.swarm.yml do7
```

#### Пункт 3. Подъём виртуальных машин, перенос Compose на менеджер и запуск стека

Compose и его зависимости переношу на менеджер. Адрес гостя берётся из `vagrant ssh-config`, а не пишется руками - на управляющем интерфейсе он выдаётся по DHCP:

```bash
vagrant ssh-config > /tmp/ssh_config_manager01
scp -F /tmp/ssh_config_manager01 -r src manager01:/vagrant/
```

Дальше всё делается на менеджере:

```bash
vagrant ssh manager01 -c 'cd /vagrant/src && sudo docker stack deploy -c docker-compose.swarm.yml do7'
```

Стек поднялся:

![Pt3_push](screenshots/Pt3_push.png)

#### Пункт 4. Прокси на nginx в основном стеке и закрытие прямого доступа к gateway и session

Прокси - обычный сервис основного стека `do7`, в отдельном стеке он больше не нужен: он работает внутри той же оверлейной сети, что и остальные сервисы, а единственное отличие - публичный порт `8000`. Снаружи открыт только nginx, а `gateway` и `session` внутри стека закрыты от прямого обращения. Развожу их по `location`: `/api/v1/auth/*` уходит в session, `/api/v1/gateway/*` - в gateway:

Конфиг `src/nginx/nginx.conf`. Сервисы адресуются переменными с `resolver 127.0.0.11`, а не статическим `upstream` - иначе nginx падал бы на старте, если session или gateway ещё не поднялись:

```nginx
resolver 127.0.0.11 valid=10s ipv6=off;

location /api/v1/gateway/ {
    set $gateway_upstream http://gateway:8087;
    proxy_pass $gateway_upstream$request_uri;
}
```

Прямой доступ закрыт. Публичных портов у `gateway` и `session` нет, поэтому и через пробрасываемые `8081` и `8087` ничего не отвечает:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8081/api/v1/auth/authorize
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8087/api/v1/gateway/hotels
```

Обе команды дают `000` - соединение отклонено. Через прокси тот же запрос отвечает `200`:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/api/v1/gateway/hotels
```

![Pt3_proxy](screenshots/Pt3_proxy.png)

#### Пункт 5. Тестирование через Postman

Коллекция жёстко зашита на `8081` и `8087` - прямые порты сервисов. Обе переменные переопределяю на порт прокси, поэтому запросы идут через nginx, а коллекцию править не нужно:

```bash
newman run src/application_tests.postman_collection.json \
  --env-var API_HOST=127.0.0.1 \
  --env-var USERS_PORT=8000 \
  --env-var GATEWAY_PORT=8000
```

```
→ Login User
  GET 127.0.0.1:8000/api/v1/auth/authorize [200 OK, 910B, 1454ms]
  ✓  Login as a regular user

→ Get Hotles
  GET 127.0.0.1:8000/api/v1/gateway/hotels [200 OK, 902B, 496ms]
  ✓  Get hotels info

→ Get Hotel
  GET 127.0.0.1:8000/api/v1/gateway/hotels/9d05ba36-... [200 OK, 588B, 314ms]
  ✓  Get hotels info

→ Book Hotel
  POST 127.0.0.1:8000/api/v1/gateway/booking [201 Created, 397B, 27.4s]
  ✓  Book hotel

→ Get User's Loyalty Balance
  GET 127.0.0.1:8000/api/v1/gateway/loyalty [200 OK, 467B, 598ms]
  ✓  Get user's loyalty balance

┌─────────────────────────┬───────────────────┬───────────────────┐
│                         │          executed │            failed │
├─────────────────────────┼───────────────────┼───────────────────┤
│              iterations │                 1 │                 0 │
├─────────────────────────┼───────────────────┼───────────────────┤
│                requests │                 5 │                 0 │
├─────────────────────────┼───────────────────┼───────────────────┤
│            test-scripts │                10 │                 0 │
├─────────────────────────┼───────────────────┼───────────────────┤
│      prerequest-scripts │                 5 │                 0 │
├─────────────────────────┼───────────────────┼───────────────────┤
│              assertions │                 5 │                 0 │
├─────────────────────────┴───────────────────┴───────────────────┤
│ total run duration: 30.4s                                       │
├─────────────────────────────────────────────────────────────────┤
│ total data received: 658B (approx)                              │
├─────────────────────────────────────────────────────────────────┤
│ average response time: 6s [min: 314ms, max: 27.4s, s.d.: 10.6s] │
└─────────────────────────────────────────────────────────────────┘
```

Пять запросов, ноль падений. Первый прогон сразу после `stack deploy` дал `502` на authorize и `500` на hotels - сервисы ещё доезжали до рабочих (JVM стартует десятки секунд), а повторный запрос через минуту прошёл целиком. Все запросы идут через прокси, поэтому ответы приходят от nginx-контейнера на manager01, который держит `8000`.

![Pt3_newman](screenshots/Pt3_newman.png)

#### Пункт 6. Распределение контейнеров по узлам

Swarm сам раскладывает задачи по нодам. Смотрю, где физически лежит каждая:

```bash
for s in $(sudo docker service ls -q); do
  echo -n "$(sudo docker service inspect $s --format '{{.Spec.Name}}') -> "
  sudo docker service ps $s --filter desired-state=running --format '{{.Node}}'
done
```

```
manager01 -> manager01
worker01  -> worker01
worker02  -> worker02

do7_booking    -> manager01
do7_db         -> worker01
do7_gateway    -> worker01
do7_hotel      -> worker02
do7_loyalty    -> worker02
do7_nginx      -> manager01
do7_payment    -> worker01
do7_portainer  -> manager01
do7_rabbitmq   -> worker02
do7_report     -> manager01
do7_session    -> worker01
```

Проверяю то же самое глазами на каждой ноде - `docker ps` показывает именно те контейнеры, что Swarm назначил:

```bash
vagrant ssh manager01 -c 'sudo docker ps --format "table {{.Names}}\t{{.Status}}"'
vagrant ssh worker01  -c 'sudo docker ps --format "table {{.Names}}\t{{.Status}}"'
vagrant ssh worker02  -c 'sudo docker ps --format "table {{.Names}}\t{{.Status}}"'
```

manager01 - nginx, Portainer, booking и report:

```
NAMES                                       IMAGE                           STATUS
do7_booking.1.3vh7mogi9q54l5q855ndmyk5p     elinorco/booking-service:v3.0   Up 4 minutes
do7_report.1.qnmasek7cm0fn7ec2szudv7ao      elinorco/report-service:v3.0    Up 4 minutes
do7_portainer.1.t0enui7508tjfh7xf4mietxux   portainer/portainer-ce:latest   Up 4 minutes
do7_nginx.1.kkbva3iuldwsar6qs6pvfvb07       nginx:alpine                    Up 4 minutes
```

worker01 - база, session, gateway и payment:

```
NAMES                                     IMAGE                           STATUS
do7_payment.1.onw85ba1gkfzctf5xf4ejuty3   elinorco/payment-service:v3.0   Up 4 minutes
do7_gateway.1.8wsb82ecq2225i9jxo9n8ft8n   elinorco/gateway-service:v3.0   Up 4 minutes
do7_session.1.ycj4m7zgddd45xmw0xcxpfq8c   elinorco/session-service:v3.0   Up 4 minutes
do7_db.1.n6u7mehr2bmi79wshn4mt679c        postgres:15.1-alpine            Up 4 minutes (healthy)
```

worker02 - hotel, loyalty и rabbitmq:

```
NAMES                                      IMAGE                           STATUS
do7_loyalty.1.4rdfoz5jwxinz149z12rcd40y    elinorco/loyalty-service:v3.0   Up 4 minutes
do7_hotel.1.672il0aofp11g0j4hjvhu6t15      elinorco/hotel-service:v3.0     Up 4 minutes
do7_rabbitmq.1.y1dn6ra39j6ix81m9svw8n31n   rabbitmq:3-management-alpine    Up 4 minutes (healthy)
```

Ни один сервис не закреплён за конкретной нодой, кроме nginx и Portainer - им нужен доступ к файлам на `manager01`. Остальное Swarm раскидал сам: все три ноды загружены примерно одинаково.

![Pt3_distribution](screenshots/Pt3_distribution.png)

#### Пункт 7. Portainer в основном стеке

Отдельного стека для Portainer нет: сервис описан в том же `docker-compose.swarm.yml`, что и приложение. По той же причине, что и nginx, он прибит к менеджеру через `node.labels.role == manager`, а порт `9000` внутри контейнера публикуется как `8001:9000` наружу:

```yaml
portainer:
  image: portainer/portainer-ce:latest
  ports:
    - "8001:9000"
  volumes:
    - /var/run/docker.sock:/var/run/docker.sock
    - portainer_data:/data
  networks: [do7_default]
  deploy:
    placement:
      constraints: [node.labels.role == manager]
```

Portainer подключён к `docker.sock` менеджера, поэтому видит весь кластер, а не одну ноду.

Веб-интерфейс на `http://localhost:8001`. Portainer 2.45 при первом входе просит не просто пароль, а `setup-token` (выдаётся в логах сервиса при старте) и пароль длины не менее заданного минимума - то есть короткий `admin` уже не проходит, нужен длинный пароль. Визуализация задач по узлам - в левом меню окружения `primary` → `Services`, там видны реплики и то, на какой ноде каждая бежит.

Portainer закреплён на менеджере ещё и потому, что его данные лежат в именованном томе, а тома в swarm локальны для узла. Без ограничения задача могла бы переехать на воркер вместе с пустым томом.

![Pt3_portainer](screenshots/Pt3_portainer.png)


 ![Pt3_cluster](screenshots/Pt3_swarm-cluster.png)
