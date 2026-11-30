# Анализ и настройка Rapid Spanning Tree Protocol (RSTP / 802.1w) в Cisco IOS

Лабораторная работа по анализу и настройке протокола **RSTP (Rapid PVST+)** в сети из четырёх коммутаторов (`SW1`–`SW4`) и двух концентраторов (`Hub0`, `Hub1`): определение корневого коммутатора (**Root Bridge**), разбор причины появления `Backup`-порта на корневом коммутаторе, расчёт ролей всех интерфейсов вручную с последующей проверкой через CLI и явная настройка типов линков (`point-to-point` и `shared`).

## Топология и задание

![Топология сети и задание](images/топология%20и%20задание.png)


* **Среда:** Cisco Packet Tracer
* **Протокол:** `RSTP` (`Rapid PVST+`, `VLAN0001`)

**Задачи:**
1. Определить, какой коммутатор является **Root Bridge**. Через CLI проверить роль и состояние каждого его интерфейса, выявить отклонение от стандартного поведения корневого коммутатора и объяснить его причину.
2. Без использования CLI определить роли и состояния всех остальных портов коммутаторов, затем подтвердить расчёт через CLI.
3. Вручную настроить подходящий тип линка RSTP (`point-to-point` / `shared`) на каждом интерфейсе и обосновать выбор типа линка для порта `SW1 F0/24`.

---

## 1. Определение Root Bridge и анализ `Backup`-порта на `SW1`

### Выбор корневого коммутатора

У всех коммутаторов задан одинаковый приоритет по умолчанию (`32768 + 1 = 32769` для `VLAN 1`), поэтому **Root Bridge** выбирается по наименьшему MAC-адресу:

| Коммутатор | Priority (VLAN 1) | MAC-адрес | Роль в RSTP | Стоимость пути до Root | Root Port |
| :--- | :---: | :--- | :--- | :---: | :--- |
| **`SW1`** | `32769` | **`0005.5E4E.714B`** | **Root Bridge** | `0` | — |
| `SW3` | `32769` | `000C.8519.6EBA` | Non-Root | `19` | `Fa0/2` |
| `SW2` | `32769` | `00D0.5882.4834` | Non-Root | `19` | `Fa0/1` |
| `SW4` | `32769` | `00E0.A381.AD46` | Non-Root | `38` | `Fa0/1` |

### Проверка интерфейсов `SW1` через CLI

![Проверка show spanning-tree на SW1](images/проверка%20ролей%20портов%20на%20sw1.png)

### Почему на Root Bridge оказался заблокированный `Backup`-порт

В стандартной топологии все активные порты **Root Bridge** имеют роль `Designated` (`FWD`). Однако на `SW1` интерфейс `Fa0/3` получил роль **`Backup`** и состояние **`BLK` (Discarding)**.

**Причина:**
1. Интерфейсы `Fa0/2` и `Fa0/3` коммутатора `SW1` подключены к одному концентратору (`Hub1`), который работает в полудуплексном режиме и объединяет их в **единый домен коллизий** (один разделяемый сегмент).
2. В одном сегменте может быть только один `Designated`-порт. Через `Hub1` порт `Fa0/3` получает собственные BPDU, отправленные портом `Fa0/2` того же `SW1`.
3. Так как стоимость до корня (`0`) и Bridge ID отправителя совпадают, выбор происходит по **наименьшему Port ID** (`Prio.Nbr`): у `Fa0/2` он равен `128.2`, у `Fa0/3` — `128.3`.
4. В результате `Fa0/2` остаётся `Designated (FWD)`, а `Fa0/3` переводится в **`Backup (BLK)`** как резервный порт того же коммутатора в уже обслуживаемый сегмент.

---

## 2. Определение ролей остальных портов и проверка через CLI

### Предварительный расчёт на топологии

Обозначения: `R` — Root (`FWD`), `D` — Designated (`FWD`), `A` — Alternate (`BLK`), `B` — Backup (`BLK`).

![Распределение ролей портов на топологии](images/распределение%20ролей%20на%20коммутаторах.png)

**Разбор спорных сегментов:**
* **Сегмент `SW2 Gi0/1 ↔ SW3 Gi0/1`:** оба коммутатора имеют одинаковую стоимость до корня (`Cost = 19`). Сравниваются их Bridge ID: у `SW3` (`000C.8519.6EBA`) MAC меньше, чем у `SW2` (`00D0.5882.4834`), поэтому `SW3 Gi0/1` становится `Designated (FWD)`, а `SW2 Gi0/1` — `Alternate (BLK)`.
* **Выбор Root Port на `SW4`:** стоимость пути до `SW1` через `SW3` (`19 + 19 = 38`) равна стоимости через `SW2` (`19 + 19 = 38`). По наименьшему Bridge ID соседа побеждает `SW3`, поэтому `SW4 Fa0/1` становится `Root (FWD)`, а `SW4 Fa0/2` — `Alternate (BLK)`.

### Сводная таблица интерфейсов

| Коммутатор | Интерфейс | Куда подключён | Role | State | Cost | Prio.Nbr | Type |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `SW1` | `Fa0/1` | `SW2 Fa0/1` | `Desg` | `FWD` | `19` | `128.1` | `P2p` |
| `SW1` | `Fa0/2` | `Hub1` | `Desg` | `FWD` | `19` | `128.2` | `Shr` |
| `SW1` | `Fa0/3` | `Hub1` | **`Back`** | **`BLK`** | `19` | `128.3` | `Shr` |
| `SW1` | `Fa0/24` | `Hub0` (`PC1`, `PC2`) | `Desg` | `FWD` | `19` | `128.24` | `Shr` |
| `SW2` | `Fa0/1` | `SW1 Fa0/1` | `Root` | `FWD` | `19` | `128.1` | `P2p` |
| `SW2` | `Fa0/2` | `SW4 Fa0/2` | `Desg` | `FWD` | `19` | `128.2` | `P2p` |
| `SW2` | `Gi0/1` | `SW3 Gi0/1` | **`Altn`** | **`BLK`** | `4` | `128.25` | `P2p` |
| `SW2` | `Fa0/23`, `Fa0/24` | `PC4`, `PC5` | `Desg` | `FWD` | `19` | `128.23` / `128.24` | `P2p` |
| `SW3` | `Fa0/2` | `Hub1` | `Root` | `FWD` | `19` | `128.2` | `Shr` |
| `SW3` | `Gi0/1` | `SW2 Gi0/1` | `Desg` | `FWD` | `4` | `128.25` | `P2p` |
| `SW3` | `Fa0/1` | `SW4 Fa0/1` | `Desg` | `FWD` | `19` | `128.1` | `P2p` |
| `SW3` | `Fa0/24` | `PC3` | `Desg` | `FWD` | `19` | `128.24` | `P2p` |
| `SW4` | `Fa0/1` | `SW3 Fa0/1` | `Root` | `FWD` | `19` | `128.1` | `P2p` |
| `SW4` | `Fa0/2` | `SW2 Fa0/2` | **`Altn`** | **`BLK`** | `19` | `128.2` | `P2p` |
| `SW4` | `Fa0/24` | `PC6` | `Desg` | `FWD` | `19` | `128.24` | `P2p` |

### Подтверждение через CLI (`show spanning-tree`)

![Проверка show spanning-tree на SW2](images/проверка%20ролей%20портов%20на%20sw2.png)
![Проверка show spanning-tree на SW3](images/проверка%20ролей%20портов%20sw3.png)
![Проверка show spanning-tree на SW4](images/проверка%20ролей%20портов%20на%20sw4.png)

---

## 3. Настройка типов линков RSTP и выбор типа для `SW1 F0/24`

### Почему для `SW1 F0/24` выбран тип `shared`

Интерфейс `SW1 Fa0/24` подключён к концентратору **`Hub0`**, который работает в **полудуплексном режиме** и объединяет подключённые к нему устройства (`PC1`, `PC2`) в общий домен коллизий. В RSTP любой порт, подключённый к хабу (разделяемой среде), должен иметь тип **`shared`**, а не `point-to-point` или `edge` (PortFast), поскольку к концентратору потенциально может быть подключено несколько устройств, включая другой коммутатор.

### Конфигурация коммутаторов

**`SW1`:**

```cisco
SW1(config)# interface FastEthernet0/24
SW1(config-if)# spanning-tree link-type shared
SW1(config-if)# interface range FastEthernet0/2 - 3
SW1(config-if-range)# spanning-tree link-type shared
SW1(config-if-range)# interface FastEthernet0/1
SW1(config-if)# spanning-tree link-type point-to-point
```

![Настройка RSTP link-type на SW1](images/настройка%20линков%20на%20sw1.png)

**`SW2`:**

```cisco
SW2(config)# interface range FastEthernet0/1 - 2
SW2(config-if-range)# spanning-tree link-type point-to-point
SW2(config-if-range)# interface GigabitEthernet0/1
SW2(config-if)# spanning-tree link-type point-to-point
```

![Настройка RSTP link-type на SW2](images/настройка%20линков%20на%20sw2.png)

**`SW3`:**

```cisco
SW3(config)# interface range FastEthernet0/1 - 2, GigabitEthernet0/1
SW3(config-if-range)# spanning-tree link-type point-to-point
SW3(config-if-range)# interface FastEthernet0/2
SW3(config-if)# no spanning-tree link-type point-to-point
SW3(config-if)# spanning-tree link-type shared
```

![Настройка RSTP link-type на SW3](images/настройка%20линков%20на%20sw3.png)

**`SW4`:**

```cisco
SW4(config)# interface range FastEthernet0/1 - 2
SW4(config-if-range)# spanning-tree link-type point-to-point
```

![Настройка RSTP link-type на SW4](images/настройка%20линков%20на%20sw4.png)