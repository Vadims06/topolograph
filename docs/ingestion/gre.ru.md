---
description: "Режим GRE у OSPF и IS-IS watcher-ов: соседство через GRE-туннель передаёт изменения состояния каналов в Topolograph в реальном времени, с фильтром анонсов."
---

# Сессия GRE

В **режиме GRE** Watcher устанавливает настоящее соседство OSPF/IS-IS с одним из
маршрутизаторов через **туннель GRE**
([RFC 2784](https://datatracker.ietf.org/doc/html/rfc2784)) и отправляет каждое
изменение LSDB в Topolograph. В отличие от текстового файла, это *живой* поток:
граф и временная шкала событий обновляются по мере изменений в сети.

```mermaid
flowchart LR
    R[Маршрутизатор] <-->|Туннель GRE<br/>соседство OSPF / IS-IS| W[Watcher<br/>FRR + фильтр анонсов]
    W -->|снимок + события| T[Topolograph]
```

## Как это работает

- Watcher запускает FRR в собственном network namespace, поэтому не меняет
  маршрутизацию хоста и не влияет на другие watcher-ы.
- FRR устанавливает соседство OSPF или IS-IS с маршрутизатором через туннель, и
  маршрутизатор рассылает ему свою LSDB так же, как любому соседу.
- Watcher превращает каждое изменение в событие для Topolograph.

!!! warning "Watcher пассивен"
    Фильтр анонсов на туннеле watcher-а отбрасывает всё, что FRR попытался бы
    анонсировать сверх собственной сети туннеля watcher-а. См.
    [Режим только для прослушивания](../monitoring/ospf-watcher.md#listen-only-mode-xdp).

## 1. Добавление watcher-а

На странице **Мониторинг** нужно нажать **+ Добавить watcher**, выбрать **OSPF
Watcher** или **IS-IS Watcher**, затем **GRE** и заполнить адреса. Команду,
которую покажет страница, нужно запустить на хосте watcher-а. См.
[установку watcher-а](../monitoring/index.md#deployment-sizes).

Хосту нужен модуль ядра `ip_gre`, а его firewall должен пропускать GRE
(IP protocol 47) от маршрутизатора. Для комплекта Docker compose также нужны
`iptables` и `conntrack`.

## 2. Настройка туннеля на маршрутизаторе

Страница показывает конфигурацию с уже подставленными адресами. Пример Cisco IOS
для OSPF:

```text
interface Tunnel0
 ip address <tunnel-ip-on-router> 255.255.255.252
 tunnel mode gre ip
 tunnel source <router-ip>
 tunnel destination <watcher-host-ip>
 ip ospf <process-id> area <area>
 ip ospf network point-to-point
```

Для IS-IS на туннеле задаются `ip router isis <name>` и
`isis network point-to-point`.

## 3. Проверка соседства

На маршрутизаторе:

```text
show ip ospf neighbor      # OSPF
show isis neighbor         # IS-IS
```

Watcher виден как сосед, а на странице **Мониторинг** его статус становится
**подключён**. Если этого не произошло, см. раздел устранения неполадок на
странице [OSPF Watcher](../monitoring/ospf-watcher.md#troubleshooting).

## GRE против BGP-LS

Режиму GRE нужны туннель и соседство IGP на каждую область OSPF или область IS-IS
L1. Если маршрутизаторы умеют экспортировать топологию через **BGP-LS**, в этом
режиме не нужно ни то, ни другое. Если у хоста watcher-а есть интерфейс в
L2-сегменте маршрутизатора, режиму [Pure L2 (macvlan)](index.md#pure-l2-macvlan)
туннель не нужен.

[:octicons-arrow-right-24: Сравнение с BGP-LS](bgp-ls.md)

Для Topolograph 2.x (watcher 3.x) порядок действий описан в README
[OSPF Watcher](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md) или
[IS-IS Watcher](https://github.com/Vadims06/isiswatcher/blob/v3/README.md).

---

**Далее:** что Watcher делает с полученным потоком →
[OSPF Watcher](../monitoring/ospf-watcher.md) ·
[IS-IS Watcher](../monitoring/isis-watcher.md)
