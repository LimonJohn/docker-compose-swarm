# Развёртывание приложения из семи сервисов через Docker Compose и Swarm

[English version](README.md)

Java-приложение из семи сервисов: локальный Docker Compose и Docker Swarm из трёх узлов с nginx и Portainer.

Исходники Java-приложения — стартовые материалы Школы 21; Docker, Compose, Swarm и nginx — реализация в этом репозитории. См. [NOTICE](NOTICE).

Важно: исходный публичный образ `elinorco/session-service:v3.0` содержит утёкший JWT private key. Использовать его нельзя: ключ нужно ротировать, а образы собирать свои.

## Обзор

Сервисы: `session-service` 8081, `hotel-service` 8082, `booking-service` 8083, `payment-service` 8084, `loyalty-service` 8085, `report-service` 8086, `gateway-service` 8087.

| | Docker Compose | Docker Swarm |
|---|---|---|
| Хосты | Один Docker-хост | `manager01`, `worker01`, `worker02` |
| Образы | Собираются из `src/services` | Собираются и публикуются из `src/services` |
| Вход в API | Порты сервисов напрямую | nginx на `:8000` |
| Дополнительный UI | — | Portainer на `:8001` |
| Прямой доступ к 8081/8087 | Открыт | Закрыт, порты не публикуются |

## Стек

| Уровень | Компоненты |
|---|---|
| Контейнеры | Docker, Docker Compose, многоэтапные Dockerfile'ы |
| Оркестрация | Docker Swarm, три Debian VM |
| Приложение | 7 Java-сервисов, PostgreSQL 15.1, RabbitMQ 3 |
| Прокси и UI | nginx, Portainer |
| Подготовка инфраструктуры | Vagrant, libvirt/QEMU |
| Тесты | newman/Postman, end-to-end интеграция |

## Результаты

- Семь образов сервисов собираются из многоэтапных Dockerfile'ов.
- session-service: 304 МБ runtime-образ, 654 МБ builder-стадия.
- Compose собирает и поднимает весь стек; для аутентификации нужна рабочая JWT-пара.
- Swarm: один менеджер и два воркера, все `Ready`.
- nginx публикует API на `:8000`; 8081 и 8087 закрыты.
- Portainer работает на `manager01`; контейнеры распределены по трём узлам.
- newman: 5 запросов, 5 проверок, 0 ошибок в исходном прогоне Swarm.

## Структура репозитория

```text
.
├── Vagrantfile
├── LICENSE
├── NOTICE
└── src
    ├── services
    ├── nginx
    ├── scripts
    ├── screenshots
    ├── docker-compose.yml
    ├── docker-compose.swarm.yml
    ├── application_tests.postman_collection.json
    └── REPORT.MD
```

## Быстрый старт

### Требования

- Docker с Compose для локального пути.
- Linux-хост с `/dev/kvm` для Swarm.
- Vagrant и `vagrant-libvirt`.
- 6 потоков CPU и 8 ГБ RAM: по 2 vCPU, `manager01` 2 ГБ, воркеры по 3 ГБ.
- Реестр образов для своих образов.
- newman.

### Настройка

- Заменить JWT-ключи `CHANGE_ME` в `src/services/*/src/main/resources/application.properties` на рабочую RSA-пару.
- Задать `IMAGE_REGISTRY` для Swarm.
- Задать `VAGRANT_DOTFILE_PATH`, если Vagrant хранит dotfiles вне каталога проекта.

### Развёртывание через Docker Compose

```bash
cd src
docker compose up -d --build
docker compose ps
```

Запустить коллекцию:

```bash
newman run application_tests.postman_collection.json \
  --env-var API_HOST=http://localhost \
  --env-var USERS_PORT=8081 \
  --env-var GATEWAY_PORT=8087
```

### Развёртывание через Docker Swarm

Поднять VM:

```bash
vagrant up --no-parallel
vagrant status
vagrant ssh manager01 -c 'docker node ls'
```

Собрать и опубликовать образы:

```bash
export IMAGE_REGISTRY=registry.example.com/you
for svc in booking-service gateway-service hotel-service loyalty-service payment-service report-service session-service; do
  docker build -t "$IMAGE_REGISTRY/$svc:v3.0" "src/services/$svc"
  docker push "$IMAGE_REGISTRY/$svc:v3.0"
done
```

Загрузить файлы стека:

```bash
vagrant ssh manager01 -c 'mkdir -p /vagrant/nginx /vagrant/services/database'
vagrant upload src/docker-compose.swarm.yml /vagrant/docker-compose.swarm.yml manager01
vagrant upload src/nginx/nginx.conf /vagrant/nginx/nginx.conf manager01
vagrant upload src/services/database/init.sql /vagrant/services/database/init.sql manager01
```

Развернуть и проверить:

```bash
vagrant ssh manager01 -c 'cd /vagrant && IMAGE_REGISTRY=registry.example.com/you docker stack deploy -c docker-compose.swarm.yml do7'
newman run src/application_tests.postman_collection.json \
  --env-var API_HOST=http://localhost \
  --env-var USERS_PORT=8000 \
  --env-var GATEWAY_PORT=8000
```

API — `http://localhost:8000`, Portainer — `http://localhost:8001`.

### Проверка

```bash
docker compose ps
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8000/api/v1/gateway/hotels
vagrant ssh manager01 -c 'docker node ls'
vagrant ssh manager01 -c 'docker stack services do7'
```

### Сброс

```bash
docker compose down
vagrant ssh manager01 -c 'docker stack rm do7'
vagrant destroy -f
```

## Что реализовано

- Многоэтапные Dockerfile'ы для семи Java-сервисов.
- Compose-стек с приложением, PostgreSQL и RabbitMQ.
- Swarm-стек с приложением, PostgreSQL, RabbitMQ, nginx и Portainer.
- nginx с двумя маршрутами и резолвом через Docker DNS.
- Vagrantfile для трёх Debian VM и идемпотентные скрипты Docker/Swarm.
- Portainer закреплён на `manager01`, потому что его том локален для узла.

## Проблемы и решения

| Проблема | Причина | Решение |
|---|---|---|
| Docker предупреждал о секрете в слое образа | `POSTGRES_PASSWORD` задаётся через `ENV` в Dockerfile | Только для демо; в продакшене пароль базы передаётся в runtime |
| Первый newman после деплоя вернул 502 и 500 | JVM-сервисы ещё стартовали, а Swarm игнорирует `depends_on` | Дождаться готовности и повторить; второй прогон прошёл 5/5 |
| Provisioner воркера не находил SSH-ключ менеджера | Dotfiles Vagrant были вне каталога проекта | Задать `VAGRANT_DOTFILE_PATH` с фактическим каталогом |
| Стеку нужен `init.sql` на менеджере | Compose configs разрешаются относительно файла стека | Загрузить `init.sql` в `/vagrant/services/database/` до деплоя |

## Скриншоты

| | |
|---|---|
| ![Сборка образа](src/screenshots/Pt1_build-1.png) | ![Размер образов](src/screenshots/Pt1_img-size.png) |
| ![Локальный стек](src/screenshots/Pt1_ps.png) | ![Локальный newman](src/screenshots/Pt1_postman2.png) |
| ![Swarm-кластер](src/screenshots/Pt3_swarm-cluster.png) | ![Прокси nginx](src/screenshots/Pt3_proxy.png) |
| ![Распределение контейнеров](src/screenshots/Pt3_distribution.png) | ![Portainer](src/screenshots/Pt3_portainer.png) |
| ![Swarm newman](src/screenshots/Pt3_newman.png) | |

Скриншоты сделаны в исходной лабораторной среде; теги образов, пути и имена VM там исторические.

## Ограничения

- Исходники Java — стартовые материалы Школы 21.
- Пароли баз и JWT-ключи в репозитории — плейсхолдеры или демо-значения.
- Публичный `elinorco/session-service:v3.0` небезопасен; собирайте свои образы.
- Swarm-стек ожидает `init.sql` по фиксированному пути на `manager01`.
- Portainer использует тег `latest`.
- Лабораторная среда, не продакшен-развёртывание.

## Документация

Подробный журнал сборки: [`src/REPORT.MD`](src/REPORT.MD) (русский).

## Лицензия

MIT для конфигурации Docker, Compose, Swarm и nginx. См. [LICENSE](LICENSE) и [NOTICE](NOTICE).
