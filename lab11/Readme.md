# Настройка PVST+: балансировка Root Bridge, Cost, Port Priority, PortFast и BPDU Guard

Лабораторная работа по анализу и тонкой настройке протокола **PVST+ (Per-VLAN Spanning Tree+)** в сети из четырёх коммутаторов (`SW1`–`SW4`) с двумя VLAN (`VLAN 1` и `VLAN 2`): исследование исходной топологии STP, балансировка нагрузки путём назначения **Primary / Secondary Root Bridge** для разных VLAN, проверка влияния `cost` и `port-priority` на выбор Root Port и защита портов доступа с помощью **PortFast** и **BPDU Guard**.

## Топология и задание

![Топология сети и задание](images/топология%20и%20задание.png)

* **Среда:** Cisco Packet Tracer
* **Протокол:** `PVST+` (`ieee`, `VLAN0001` и `VLAN0002`)

**Задачи:**
1. Проверить текущую топологию STP через CLI: определить Root Bridge, роли и состояния всех портов.
2. Назначить `SW1` как `Primary Root` для `VLAN 1` и `Secondary Root` для `VLAN 2`, а `SW2` — как `Primary Root` для `VLAN 2` и `Secondary Root` для `VLAN 1`. Проверить новое распределение ролей портов.
3. Увеличить стоимость `VLAN 1` на интерфейсе `SW4 F0/2` до `100` и определить, сменит ли `SW4` корневой порт (и почему).
4. Увеличить приоритет порта `VLAN 1` на `SW1 F0/1` до `240` и определить, сменит ли `SW3` корневой порт (и почему).
5. Настроить `PortFast` и `BPDU Guard` на интерфейсах `F0/3` коммутаторов `SW3` и `SW4`.

---

## 1. Исходное состояние STP (`VLAN 1` и `VLAN 2`)

При приоритетах по умолчанию (`32768 + VLAN ID`) корневым коммутатором (**Root Bridge**) для обоих VLAN стал **`SW2`** за счёт наименьшего MAC-адреса (`0001.4301.4B81`). На сегментах между non-root коммутаторами (при равной стоимости до корня `Cost = 19`) `Designated`-порты выбраны по наименьшему MAC-адресу: `SW3` (`0040.0B50.AA56`) победил `SW1` (`0060.2F90.D14A`), а `SW1` победил `SW4` (`0090.0C03.2D70`).

![Исходное распределение ролей на интерфейсах коммутаторов](images/распределение%20ролей%20на%20интерфейсах%20коммутаторов.png)

| Коммутатор | MAC-адрес | Роль (VLAN 1 и 2) | `Fa0/1` | `Fa0/2` | `Fa0/3` |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **`SW2`** | `0001.4301.4B81` | **Root Bridge** | `Desg FWD` | `Desg FWD` | `Desg FWD` |
| `SW3` | `0040.0B50.AA56` | Non-Root | `Desg FWD` | `Root FWD` | `Desg FWD` (`VLAN 1`) |
| `SW1` | `0060.2F90.D14A` | Non-Root | `Altn BLK` | `Desg FWD` | `Root FWD` |
| `SW4` | `0090.0C03.2D70` | Non-Root | `Root FWD` | `Altn BLK` | `Desg FWD` (`VLAN 2`) |

![Исходное состояние STP на SW1](images/проверка%20stp%20на%20sw1.png)
![Исходное состояние STP на SW2](images/проверка%20stp%20на%20sw2.png)
![Исходное состояние STP на SW3](images/проверка%20stp%20на%20sw3.png)
![Исходное состояние STP на SW4](images/проверка%20stp%20на%20sw4.png)

---

## 2. Балансировка PVST+ (Primary и Secondary Root Bridge)

Для распределения трафика разных VLAN по разным каналам и резервирования корневого моста выполнены настройки на `SW1` и `SW2`:

### Конфигурация `SW1`

```cisco
SW1(config)# spanning-tree vlan 1 root primary
SW1(config)# spanning-tree vlan 2 root secondary
```

![Настройка Root Bridge для разных VLAN на SW1](images/настройка%20root%20bridge%20для%20разных%20vlan%20sw1.png)

### Конфигурация `SW2`

```cisco
SW2(config)# spanning-tree vlan 1 root secondary
SW2(config)# spanning-tree vlan 2 root primary
```

![Настройка Root Bridge для разных VLAN на SW2](images/настройка%20root%20bridge%20для%20разных%20vlan%20sw2.png)

### Новое распределение ролей портов

* **`VLAN 1` (`Root` — `SW1`, `Priority 24577`; `Secondary` — `SW2`, `Priority 28673`):**
  * `SW1`: `Fa0/1`, `Fa0/2`, `Fa0/3` — `Desg FWD`
  * `SW2`: `Fa0/3` — `Root FWD`, `Fa0/1` и `Fa0/2` — `Desg FWD` (приоритет `28673` ниже, чем `32769` у `SW3` и `SW4`)
  * `SW3`: `Fa0/1` — `Root FWD` (`Cost 19` напрямую к `SW1`), `Fa0/2` — `Altn BLK`, `Fa0/3` — `Desg FWD`
  * `SW4`: `Fa0/2` — `Root FWD` (`Cost 19` напрямую к `SW1`), `Fa0/1` — `Altn BLK`
* **`VLAN 2` (`Root` — `SW2`, `Priority 24578`; `Secondary` — `SW1`, `Priority 28674`):**
  * `SW2`: `Fa0/1`, `Fa0/2`, `Fa0/3` — `Desg FWD`
  * `SW1`: `Fa0/3` — `Root FWD`, `Fa0/1` и `Fa0/2` — `Desg FWD` (приоритет `28674` ниже, чем `32770` у `SW3` и `SW4`)
  * `SW3`: `Fa0/2` — `Root FWD`, `Fa0/1` — `Altn BLK`
  * `SW4`: `Fa0/1` — `Root FWD`, `Fa0/2` — `Altn BLK`, `Fa0/3` — `Desg FWD`

---

## 3. Увеличение стоимости `VLAN 1` на `SW4 F0/2` до `100`

```cisco
SW4(config)# interface FastEthernet0/2
SW4(config-if)# spanning-tree cost 100
! (Для ограничения строго одним VLAN: spanning-tree vlan 1 cost 100)
```

**Выбирает ли `SW4` другой Root Port? — Да.**
* До изменения в `VLAN 1` корневым портом `SW4` был `Fa0/2` (`Root FWD`, `Cost = 19` напрямую до `SW1`), а `Fa0/1` (`Cost = 38` через `SW2`) находился в `Altn BLK`.
* После увеличения стоимости `Fa0/2` до `100` маршрут через `SW2` (`Cost = 38`) стал дешевле прямого (`38 < 100`). В выводе `do show spanning-tree vlan 1` видно, как `SW4` переключил `Root Port` на `Fa0/1` (`Root LRN` → `FWD`, `Root ID Cost 38`), а `Fa0/2` перешёл в `Altn BLK`.

![Изменение cost на SW4 Fa0/2 и смена Root Port](images/изменение%20коста%20f02%20на%20sw4.png)

---

## 4. Увеличение приоритета порта `VLAN 1` на `SW1 F0/1` до `240`

```cisco
SW1(config)# interface FastEthernet0/1
SW1(config-if)# spanning-tree vlan 1 port-priority 240
```

**Выбирает ли `SW3` другой Root Port? — Нет.**
* На `SW1` значение `Prio.Nbr` для `Fa0/1` в `VLAN 1` изменилось со стандартного `128.1` на `240.1`, при этом порт остался `Designated`.
* На `SW3` стоимость пути до корневого коммутатора `SW1` через `Fa0/1` равна `19`, а через `SW2` (`Fa0/2`) — `38` (`19 + 19`). Поскольку при выборе `Root Port` сначала сравнивается **Root Path Cost**, а до сравнения **Port ID** (`Port Priority`) дело доходит только при равенстве стоимостей и Bridge ID соседа, `SW3` сохраняет `Fa0/1` в роли `Root Port`.

![Изменение port-priority на SW1 Fa0/1](images/изменение%20port-priority%20f01%20на%20sw1.png)

---

## 5. Настройка PortFast и BPDU Guard на `SW3` и `SW4`

На портах доступа `FastEthernet0/3` (подключения к `PC1` и `PC2`) включены **PortFast** (мгновенный переход в `Forwarding` без ожидания таймеров `Listening`/`Learning`) и **BPDU Guard** (автоматический перевод порта в `err-disabled` при получении BPDU):

```cisco
! На SW3 и SW4
Switch(config)# interface FastEthernet0/3
Switch(config-if)# spanning-tree portfast
Switch(config-if)# spanning-tree bpduguard enable
```

![Настройка PortFast и BPDU Guard на SW3](images/настройка%20portfast%20и%20bpdu%20guard%20на%20sw3.png)
![Настройка PortFast и BPDU Guard на SW4](images/настройка%20portfast%20и%20bpdu%20guard%20на%20sw4.png)