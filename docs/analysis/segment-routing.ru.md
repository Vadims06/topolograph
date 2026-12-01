# Segment Routing (SR)

Topolograph читает IS-IS Segment Routing из загруженной LSDB: **SRv6**
(RFC 9352) и **SR-MPLS** (RFC 8667). Он показывает, какие SID объявляет каждый
маршрутизатор и каждый линк, и строит список SID SRv6 для пути. Требуется
Topolograph 3.0.23 или новее.

!!! tip "Попробуйте на демо"
    Демо, которое открывается при первом визите, включает граф IS-IS с SRv6:
    локаторы, SID End.X и сервисные SID End.DT4/DT6/DT46.

## Что разбирает Topolograph { #what-topolograph-reads }

| Элемент | Относится к | Имя в API | Определено в |
| --- | --- | --- | --- |
| Возможности SR: SRGB, SRLB, алгоритмы, Node MSD | узел, по уровням | `router_capabilities` | RFC 8667 §3, RFC 8491 |
| Возможности SRv6 (флаг O) | узел, по уровням | `router_capabilities` | RFC 9352 §2 |
| Локатор SRv6 с его SID End (End, End.DT4, End.DT6, End.DT46) | узел, по уровням и топологиям | `srv6_locators` | RFC 9352 §7, RFC 8986 |
| SID SRv6 End.X и LAN End.X | линк, по уровням | `srv6_end_x` | RFC 9352 §8 |
| Adj-SID и LAN Adj-SID | линк, по уровням | `adj_sids` | RFC 8667 §2.2 |
| Prefix-SID | сеть | `prefix_sids` | RFC 8667 §2.1 |

Каждый SID несёт топологию, в которой он был объявлен (`mt_id`, RFC 5120).

## По производителям { #sr-by-vendor }

Достаточно обычной команды IS-IS каждого производителя, см.
[Поддерживаемые производители](../reference/supported-vendors.md#is-is).

| Производитель | SRv6 | SR-MPLS |
| --- | --- | --- |
| Cisco IOS XR | Локаторы (SID End не выводятся) | |
| Nokia SR OS | | SRGB, алгоритмы, Node MSD, Prefix-SID, Adj-SID, LAN Adj-SID |
| FRRouting | Возможности, локаторы, SID End, End.X, LAN End.X | SRGB, SRLB, алгоритмы, Node MSD, Prefix-SID, Adj-SID, LAN Adj-SID |
| Huawei | Возможности, локаторы, SID End, End.X | Adj-SID |
| ZTE | Возможности, локаторы, SID End, End.X | |

Пустая ячейка означает, что парсер пока не читает это из данного вывода.
Поделитесь примером LSDB, чтобы добавить поддержку.

## В графе

- **Карточка маршрутизатора**: строки **SRv6** и **Locators** перечисляют
  локаторы и SID End; сервисные SID сгруппированы по поведению (End.DT4,
  End.DT6, End.DT46).
- **Карточка линка**: строка **End.X**.
- **Таблицы**: столбец **Locator** таблицы маршрутизаторов и столбец
  **End.X SID** таблицы линков.
- **Поиск** по **SID** находит маршрутизатор, чей локатор содержит этот SID, и
  линк, для которого он является End.X.
- **Слой MT** показывает топологии каждого линка. Линк, который есть только в
  топологии IPv6, исключается из путей стандартной топологии.

Значения SR-MPLS (SRGB, Prefix-SID, Adj-SID) доступны в API.

## Список SID SRv6 для пути { #srv6-sid-list }

Если граф содержит SRv6, каждый кратчайший путь получает **Список SID SRv6** в
двух видах:

- **Минимальный**: SID узлов там, где кратчайший путь IGP совпадает с путём,
  и SID End.X там, где он бы от него отклонился.
- **Строгий**: SID End.X каждого хопа, затем SID узла назначения.

Списки строятся в самой низкой топологии, в которой у каждого маршрутизатора
пути есть локатор. Список пуст (`null`), если нужный SID не объявлен; строгий
список также пуст, если у хопа несколько равноценных параллельных линков.

Публичный API возвращает их как `sid_lists`, по одной записи на путь. Каждый
SID также несёт своё поведение и маршрутизаторы, которым он принадлежит; ниже
они опущены:

```bash
curl -H "Authorization: Bearer $TOKEN" \
  https://topolograph.com/api/graph/<graph_time>/path/router1/router6
```

```json
{
  "spt_path_nodes_name_as_ll_in_ll": [["router1", "router3", "router6"]],
  "cost": 20,
  "sid_lists": [{
    "mt_id": 2,
    "minimal": [{"sid": "fc00:0:6::"}],
    "strict": [
      {"sid": "fc00:0:1:1::"},
      {"sid": "fc00:0:3:4::"},
      {"sid": "fc00:0:6::"}
    ]
  }]
}
```

С помощью [Python SDK](../automation/python-sdk.md) (0.6.0 или новее):

```python
path = graph.paths.shortest("router1", "router6")
for sid_list in path.sid_lists or []:
    print([sid["sid"] for sid in sid_list["minimal"] or []])
```
