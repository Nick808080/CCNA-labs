# Настройка EtherChannel (LACP, PAgP, L3 Static), маршрутизации и балансировки нагрузки в Cisco IOS

Лабораторная работа по агрегированию каналов (**EtherChannel**) на уровнях L2 и L3 в двухуровневой сети (`ASW1`, `ASW2`, `DSW1`, `DSW2`): настройка транковых EtherChannel по протоколам **LACP** и **PAgP**, организация статического **Layer 3 EtherChannel** между L3-коммутаторами распределения, настройка статической маршрутизации между пользовательской и серверной подсетями, а также изменение алгоритма балансировки нагрузки с `src-mac` на `src-dst-ip`.

## Топология и задание

![Топология сети и задание](images/топология%20и%20задание.png)


* **Среда:** Cisco Packet Tracer
* **Исходное состояние:** IP-адреса на конечных узлах и интерфейсах SVI предварительно настроены.

**Задачи:**
1. Настроить L2 EtherChannel (Trunk) между `ASW1` и `DSW1` по протоколу **LACP**.
2. Настроить L2 EtherChannel (Trunk) между `ASW2` и `DSW2` по протоколу **PAgP**.
3. Настроить L3 EtherChannel между `DSW1` и `DSW2` в статическом режиме (`mode on`).
4. Настроить маршрутизацию для обеспечения связности ПК (`172.16.1.0/24`) с сервером `SRV1` (`172.16.2.1`).
5. Определить метод балансировки нагрузки EtherChannel по умолчанию на каждом коммутаторе.
6. Перевести все коммутаторы на балансировку по IP-адресам источника и назначения (`src-dst-ip`).

## Таблица адресации и агрегированных каналов

| Устройство | Интерфейс | Назначение / Подсеть | IPv4-адрес | Маска подсети | Шлюз по умолчанию |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PC1` | `FastEthernet0` | Пользовательская сеть (`172.16.1.0/24`) | `172.16.1.1` | `255.255.255.0` | `172.16.1.254` |
| `PC2` | `FastEthernet0` | Пользовательская сеть (`172.16.1.0/24`) | `172.16.1.2` | `255.255.255.0` | `172.16.1.254` |
| `SRV1` | `FastEthernet0` | Серверная сеть (`172.16.2.0/24`) | `172.16.2.1` | `255.255.255.0` | `172.16.2.254` |
| `DSW1` | `Vlan1` (SVI) | Шлюз сети `172.16.1.0/24` | `172.16.1.254` | `255.255.255.0` | — |
| `DSW1` | `Port-channel3` | L3 EtherChannel (`Gig1/0/1–2`) | `10.0.0.1` | `255.255.255.252` | — |
| `DSW2` | `Vlan1` (SVI) | Шлюз сети `172.16.2.0/24` | `172.16.2.254` | `255.255.255.0` | — |
| `DSW2` | `Port-channel3` | L3 EtherChannel (`Gig1/0/1–2`) | `10.0.0.2` | `255.255.255.252` | — |

| Сегмент | Устройство 1 (порты / группа) | Устройство 2 (порты / группа) | Уровень | Протокол / режим | Статус |
| :--- | :--- | :--- | :---: | :--- | :---: |
| `ASW1 ↔ DSW1` | `Gig0/1–2` (`Po1`) | `Gig1/0/3–4` (`Po2`) | **L2 Trunk** | **LACP** (`active` ↔ `active`) | `SU` (`P`) |
| `ASW2 ↔ DSW2` | `Gig0/1–2` (`Po1`) | `Gig1/0/3–4` (`Po2`) | **L2 Trunk** | **PAgP** (`desirable` ↔ `desirable`) | `SU` (`P`) |
| `DSW1 ↔ DSW2` | `Gig1/0/1–2` (`Po3`) | `Gig1/0/1–2` (`Po3`) | **L3 Routed** | **Static** (`on` ↔ `on`) | `RU` (`P`) |

> Номера `channel-group` имеют **локальное значение** в пределах одного коммутатора, поэтому `Po1` на коммутаторах доступа корректно объединяется с `Po2` на коммутаторах распределения.

---

## 1. Настройка L2 EtherChannel (LACP): `ASW1 ↔ DSW1`

### Коммутатор `ASW1`

```cisco
ASW1(config)# interface range GigabitEthernet0/1 - 2
ASW1(config-if-range)# switchport mode trunk
ASW1(config-if-range)# channel-group 1 mode active
```

*(До настройки ответной стороны интерфейсы временно находятся в режиме `I — stand-alone`, а `Po1` — в `SD`.)*

![Настройка LACP EtherChannel на ASW1](images/настройка%20etherchannel%20на%20asw1.png)

### Коммутатор `DSW1`

```cisco
DSW1(config)# interface range GigabitEthernet1/0/3 - 4
DSW1(config-if-range)# switchport mode trunk
DSW1(config-if-range)# channel-group 2 mode active
```

После настройки `DSW1` логический канал `Po2` перешёл в статус **`SU`** (Layer 2, in use), а оба физических интерфейса получили флаг **`P`** (in port-channel):

![Настройка LACP EtherChannel на DSW1](images/настройка%20etherchannel%20на%20dsw1.png)

---

## 2. Настройка L2 EtherChannel (PAgP): `ASW2 ↔ DSW2`

### Коммутатор `ASW2`

```cisco
ASW2(config)# interface range GigabitEthernet0/1 - 2
ASW2(config-if-range)# switchport mode trunk
ASW2(config-if-range)# channel-group 1 mode desirable
```

![Настройка PAgP EtherChannel на ASW2](images/настройка%20etherchannel%20на%20asw2.png)

### Коммутатор `DSW2`

```cisco
DSW2(config)# interface range GigabitEthernet1/0/3 - 4
DSW2(config-if-range)# switchport mode trunk
DSW2(config-if-range)# channel-group 2 mode desirable
```

Проверка `show etherchannel summary` подтверждает сборку канала `Po2(SU)` по протоколу `PAgP` (`Gig1/0/3(P)`, `Gig1/0/4(P)`):

![Настройка PAgP EtherChannel на DSW2](images/настройка%20etherchannel%20на%20dsw2.png)

---

## 3. Настройка Layer 3 EtherChannel (Static): `DSW1 ↔ DSW2`

Физические порты `Gig1/0/1–2` на обоих L3-коммутаторах переведены в маршрутизируемый режим (`no switchport`) и объединены в статический EtherChannel (`mode on`):

```cisco
! Выполнено на DSW1 и DSW2
Switch(config)# interface range GigabitEthernet1/0/1 - 2
Switch(config-if-range)# no switchport
Switch(config-if-range)# channel-group 3 mode on
```

На обоих устройствах интерфейс `Port-channel3` получил статус **`RU`** (Layer 3, in use) с активными участниками `Gig1/0/1(P)` и `Gig1/0/2(P)`:

![Настройка L3 EtherChannel на DSW1](images/настройка%20l3%20линка%20на%20dsw1.png)
![Настройка L3 EtherChannel на DSW2](images/настройка%20l3%20линка%20на%20dsw2.png)

---

## 4. Настройка L3-адресации, статической маршрутизации и проверка связности

На `DSW1` и `DSW2` включена IP-маршрутизация (`ip routing`), назначены IP-адреса подсети `10.0.0.0/30` на `Port-channel3` и прописаны встречные статические маршруты между сетями `172.16.1.0/24` и `172.16.2.0/24`.

### Коммутатор `DSW1`

```cisco
DSW1(config)# ip routing
DSW1(config)# interface Port-channel3
DSW1(config-if)# ip address 10.0.0.1 255.255.255.252
DSW1(config-if)# exit
DSW1(config)# ip route 172.16.2.0 255.255.255.0 10.0.0.2
```

Таблица маршрутизации `DSW1` (`show ip route`):

![Проверка таблицы маршрутизации на DSW1](images/настройка%20маршрутизации%20на%20dsw1%20%282%29.png)

### Коммутатор `DSW2`

```cisco
DSW2(config)# ip routing
DSW2(config)# interface Vlan1
DSW2(config-if)# ip address 172.16.2.254 255.255.255.0
DSW2(config-if)# interface Port-channel3
DSW2(config-if)# ip address 10.0.0.2 255.255.255.252
DSW2(config-if)# exit
DSW2(config)# ip route 172.16.1.0 255.255.255.0 10.0.0.1
```

Таблица маршрутизации и состояние интерфейсов `DSW2` (`show ip route` и `show ip interface brief`):

![Настройка маршрутизации и проверка интерфейсов на DSW2](images/настройка%20маршрутизации%20на%20dsw2.png)

### Проверка доступности сервера `SRV1` (`PC2 → SRV1`)

Пинг с `PC2` (`172.16.1.2`) до `SRV1` (`172.16.2.1`) проходит со `0% loss` и `TTL=126`, что подтверждает прохождение трафика через ровно два маршрутизирующих узла (`DSW1` и `DSW2`) по каналу `Port-channel3`:

![Проверка доступности сервера SRV1 с PC2](images/проверка%20доступности%20сервера.png)

---

## 5. Проверка метода балансировки по умолчанию и переход на `src-dst-ip`

**Метод балансировки по умолчанию:** проверка `show etherchannel load-balance` показала, что на всех четырёх коммутаторах (`ASW1`, `ASW2`, `DSW1`, `DSW2`) по умолчанию используется метод **`src-mac`** (распределение потоков только по MAC-адресу отправителя).

Для более равномерного распределения трафика между физическими линками в каналах на всех коммутаторах глобально задан алгоритм **`src-dst-ip`** (`Source XOR Destination IP` для IPv4/IPv6 и `Source XOR Destination MAC` для Non-IP кадров):

```cisco
! Выполнено на ASW1, ASW2, DSW1, DSW2
Switch(config)# port-channel load-balance src-dst-ip
Switch# show etherchannel load-balance
```

![Настройка load-balance на ASW1](images/изменени%20load-balance%20asw1.png)
![Настройка load-balance на ASW2](images/Снимок%20экрана%202026-12-01%20211409.png)
![Настройка load-balance на DSW1](images/изменени%20load-balance%20dsw1.png)
![Настройка load-balance на DSW2](images/изменени%20load-balance%20dsw2.png)