[Обзор](../../README.md) · [Пример метрик](wireguard.prom.example) · [Grafana](../grafana/README.md)

# Метрики WireGuard через Node Exporter

На `wg-srv` скрипт `/usr/local/bin/wg_to_prometheus.sh` записывал данные пира в `/var/lib/prometheus/node-exporter/wireguard.prom`. При опросе Node Exporter читал файл через textfile collector и отдавал содержимое вместе с системными метриками на `/metrics`. Для этих данных хватило [существующего задания Prometheus](../../configs/prometheus/README.md).

| Метрика | Как читать на wg-srv |
|---|---|
| `wireguard_handshake_age_seconds` | Сколько секунд прошло с последнего handshake с клиентом |
| `wireguard_rx_bytes_total` | Сколько байт сервер получил от клиента |
| `wireguard_tx_bytes_total` | Сколько байт сервер отправил клиенту |

В [образце выдачи](wireguard.prom.example) сохранён исходный тип `untyped`. Метка `peer` содержит условное имя `peer-01`. Метки `job` и `instance` добавляет Prometheus при опросе.

## Почему данные могут застыть при работающем экспортере

Возраст handshake вычисляет скрипт. Если он перестал обновлять файл, Node Exporter продолжит возвращать последнее записанное число. Даже постоянно низкое значение может оказаться устаревшим.

На сервере можно сравнить время изменения файла, его содержимое и ответ экспортера.

```bash
stat -c '%y' /var/lib/prometheus/node-exporter/wireguard.prom
grep '^wireguard_' /var/lib/prometheus/node-exporter/wireguard.prom
curl -fsS http://127.0.0.1:9100/metrics | grep '^wireguard_'
```

- Если время изменения файла стоит на месте, а `wg show wg0` фиксирует новый обмен, стоит проверить запуск скрипта и права на запись.
- Если файл обновляется, но в ответе нет рядов `wireguard_*`, стоит сверить каталог textfile collector, права на чтение и формат файла.
- Если ряды есть в ответе, но их нет на панели, следующий шаг даст запрос `wireguard_handshake_age_seconds{job="node_exporter_server_vpn"}` в Prometheus.

В архиве сохранились сведения о запуске скрипта на сервере и образец результата. Исходный код, частота запуска и поведение до первого handshake неизвестны.
