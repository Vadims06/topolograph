---
description: "Режим BGP-LS у OSPF и IS-IS watcher-ов (RFC 9552): маршрутизатор экспортирует свою LSDB в watcher без GRE-туннеля и IGP-соседства."
---

# Сессия BGP-LS

**BGP-LS** (BGP Link-State, [RFC 9552](https://datatracker.ietf.org/doc/html/rfc9552))
позволяет маршрутизатору экспортировать свою LSDB OSPF или IS-IS в BGP. В **режиме
BGP-LS** Watcher принимает её и передаёт в Topolograph **без GRE-туннеля и без
IGP-соседства**.

## Как это работает

```mermaid
flowchart LR
    R[Маршрутизатор<br/>OSPF / IS-IS] <-->|Сессия BGP-LS<br/>TCP 179| W[Watcher<br/>OSPF / IS-IS]
    W -->|снимок + события| T[Topolograph]
```

Watcher сам устанавливает BGP-соседство с маршрутизатором. Он получает то, что
экспортирует маршрутизатор, отправляет топологию в Topolograph, а затем
отправляет каждое изменение как событие.

## 1. Добавление watcher-а

На странице **Мониторинг** нужно нажать **+ Добавить watcher**, выбрать **OSPF
Watcher** или **IS-IS Watcher**, затем **BGP-LS**. Затем ввести адрес маршрутизатора,
номера AS маршрутизатора и watcher-а, router-id watcher-а и запустить на хосте
команду, которую покажет страница. См.
[установку watcher-а](../monitoring/index.md#deployment-sizes).

По умолчанию watcher подключается к TCP 179 маршрутизатора. В режиме **Passive
mode** (раздел **Дополнительно**) маршрутизатор подключается к TCP 179 хоста
watcher-а: этот порт нужно разрешить только с адреса маршрутизатора; на хосте
может быть один пассивный watcher.

## 2. Настройка BGP-LS на маршрутизаторе

На маршрутизаторе включается address family BGP link-state в сторону хоста
watcher-а, и в неё экспортируется база IGP. Страница **+ Добавить watcher**
показывает пример (Cisco IOS-XR для OSPF, Juniper Junos для IS-IS). На IOS-XR:

```text
router ospf 1
 distribute link-state
!
router bgp <router-as>
 address-family link-state link-state
 !
 neighbor <watcher-host-ip>
  remote-as <watcher-as>
  ! for eBGP: ebgp-multihop 255
  address-family link-state link-state
```

## 3. Проверка сессии BGP-LS { #3-verify-the-bgp-ls-session }

Watcher выводит строку

```text
BGP-LS session with <router> established
```

Топология передаётся после того, как собран экспорт маршрутизатора, а на странице
**Мониторинг** watcher становится **подключён**. Если строки нет, на
маршрутизаторе проверяется, что сосед поднят в address family link-state и что
TCP 179 открыт.

## Traffic Engineering через BGP-LS

BGP-LS передаёт TE-атрибуты линков: административную группу/цвет, максимальную и
резервируемую пропускную способность, незарезервированную полосу пропускания и
TE-метрику по умолчанию
([RFC 9552, раздел 5.3.2](https://datatracker.ietf.org/doc/html/rfc9552#section-5.3.2)).
См. [Traffic Engineering](../analysis/traffic-engineering.md).

## BGP-LS против GRE

| | GRE | BGP-LS |
| --- | --- | --- |
| Требуется туннель | ✅ GRE | ❌ |
| Соседство IGP | ✅ | ❌ |
| Функция маршрутизатора | GRE + OSPF/IS-IS | экспорт BGP-LS |
| Что видит watcher | область или уровень своего соседства | то, что экспортирует маршрутизатор |

[:octicons-arrow-right-24: Сравнение с GRE](gre.md)

Для Topolograph 2.x (watcher 3.x) порядок действий описан в README
[OSPF Watcher](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md) или
[IS-IS Watcher](https://github.com/Vadims06/isiswatcher/blob/v3/README.md).

---

**Далее:** что Watcher делает с полученным потоком →
[OSPF Watcher](../monitoring/ospf-watcher.md) ·
[IS-IS Watcher](../monitoring/isis-watcher.md)
