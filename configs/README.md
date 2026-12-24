[Обзор](../README.md) · [Сеть](../docs/network.md) · [Проверки](../docs/verification.md)

# Примеры конфигураций

На каждой ВМ два файла отвечают за запуск туннеля. В `wg0.conf` заданы параметры WireGuard, а юнит `wg0.service` создаёт интерфейс и назначает IP-адрес. На сервере отдельный файл задаёт цели Prometheus.

| Узел | Файл | Что в нём проверить |
|---|---|---|
| wg-srv | [server.conf.example](wireguard/server.conf.example) | UDP-порт 51820 и VPN-адрес клиента `203.0.113.2/32` |
| wg-cli | [client.conf.example](wireguard/client.conf.example) | Адрес сервера `192.0.2.1:51820`, VPN-адрес `203.0.113.1/32` и keepalive |
| wg-srv | [Серверный юнит](systemd/server/wg0.service.example) | Адрес `203.0.113.1/24` на `wg0` |
| wg-cli | [Клиентский юнит](systemd/client/wg0.service.example) | Адрес `203.0.113.2/24` на `wg0` |
| wg-srv | [prometheus.yml.example](prometheus/prometheus.yml.example) | Самоопрос Prometheus и отдельные задания для двух экспортеров |

## Перед использованием

Файлы `.example` восстановлены по материалам дипломного проекта. Их повторный запуск на ALT Linux не проверялся. Для другого стенда понадобятся собственные пары ключей, адреса интерфейсов и пути к утилитам. Поля `PrivateKey` и `PublicKey` содержат только заполнители.

В этой схеме используется `wg setconf`. Адрес назначает [юнит systemd](systemd/README.md) командой `ip address replace`, поэтому в файлах WireGuard нет поля `Address`. При изменении адреса нужно сверить юнит, `AllowedIPs` на другой стороне и [цель Prometheus](prometheus/README.md).
