# Мониторинг VM

Конфигурация разворачивает Prometheus, Grafana, Node Exporter, cAdvisor и demo через Docker Compose на Ubuntu Server 24.04. Образы закреплены тегами в compose.yml.

## Запуск

Скопируйте каталог в `~/monitoring` на выделенную VM с rootful Docker и Docker Compose V2. Проверьте конфигурации `docker compose config -q` и `docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml`, затем выполните `docker compose up -d`. Экспортируйте проверенный дашборд как `dashboard.json` в этот каталог.

Сервисы слушают только loopback VM. Для доступа используйте локальный SSH-туннель и свободные локальные порты; не открывайте порты в Интернет. Постоянные данные хранятся в именованных томах prometheus-data и grafana-data; `docker compose down` сохраняет их. JSON дашборда не содержит историю метрик. Пароли и секреты в Git не добавляйте.
