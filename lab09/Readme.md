# Настройка 802.1Q Trunk и Router-on-a-Stick (ROAS) в Cisco IOS

Лабораторная работа по объединению сегментов VLAN между двумя коммутаторами (`SW1` и `SW2`) через транковый канал 802.1Q с фильтрацией разрешённых VLAN и организации межвлановой маршрутизации по схеме **Router-on-a-Stick (ROAS)** через сабинтерфейсы маршрутизатора `R1`.

## Топология и задание

![Топология сети и задание](images/топология.png)

* **Среда:** Cisco Packet Tracer
* **Сети:**
  * `VLAN 10` — `10.0.0.0/26` (шлюз `10.0.0.62`)
  * `VLAN 20` — `10.0.0.64/26` (шлюз `10.0.0.126`)
  * `VLAN 30` — `10.0.0.128/26` (шлюз `10.0.0.190`)

**Задачи:**
1. Настроить порты коммутаторов, подключённые к ПК, в режим `access` в соответствующих VLAN.
2. Настроить линк `SW1 G0/1 ↔ SW2 G0/1` как 802.1Q-транк, разрешив только необходимые VLAN (`10,30`), настроить `native VLAN` и убедиться, что нужные VLAN созданы на обоих коммутаторах.
3. Настроить соединение `SW2 G0/2 ↔ R1 G0/0` по схеме **Router-on-a-Stick**, назначив сабинтерфейсам `R1` последние доступные IP-адреса каждой подсети.
4. Проверить полную связность между всеми ПК с помощью `ping`.

## Таблица адресации

| Устройство | Интерфейс / Порт | VLAN | IPv4-адрес | Маска подсети | Шлюз по умолчанию |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `R1` | `GigabitEthernet0/0.1` | `10` | `10.0.0.62` | `255.255.255.192` | — |
| `R1` | `GigabitEthernet0/0.2` | `20` | `10.0.0.126` | `255.255.255.192` | — |
| `R1` | `GigabitEthernet0/0.3` | `30` | `10.0.0.190` | `255.255.255.192` | — |
| `PC1` | `SW1 Fa0/1` | `10` | `10.0.0.1` | `255.255.255.192` | `10.0.0.62` |
| `PC2` | `SW1 Fa0/2` | `10` | `10.0.0.2` | `255.255.255.192` | `10.0.0.62` |
| `PC7` | `SW2 Fa0/3` | `10` | `10.0.0.3` | `255.255.255.192` | `10.0.0.62` |
| `PC6` | `SW2 Fa0/2` | `10` | `10.0.0.4` | `255.255.255.192` | `10.0.0.62` |
| `PC5` | `SW2 Fa0/1` | `20` | `10.0.0.65` | `255.255.255.192` | `10.0.0.126` |
| `PC3` | `SW1 Fa0/3` | `30` | `10.0.0.129` | `255.255.255.192` | `10.0.0.190` |
| `PC4` | `SW1 Fa0/4` | `30` | `10.0.0.130` | `255.255.255.192` | `10.0.0.190` |

---

## 1. Настройка коммутатора `SW1`

Порты подключения конечных узлов распределены между `VLAN 10` (`Fa0/1–2`) и `VLAN 30` (`Fa0/3–4`), а аплинк `Gig0/1` в сторону `SW2` переведён в режим `trunk` с разрешением только `VLAN 10` и `VLAN 30`:

```cisco
SW1(config)# interface range FastEthernet0/1 - 2
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# interface range FastEthernet0/3 - 4
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 30
SW1(config-if-range)# interface GigabitEthernet0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,30
```

![Настройка access и trunk портов на SW1](images/настройка%20access%20и%20trunk%20портов%20на%20sw1.png)

---

## 2. Настройка коммутатора `SW2`

На `SW2` настроены `access`-порты для `VLAN 10` (`Fa0/2–3`) и `VLAN 20` (`Fa0/1`), транк `Gig0/1` к `SW1` (`allowed vlan 10,30`), создан транзитный `VLAN 30` и настроен транк на `Gig0/2` в сторону маршрутизатора `R1`:

```cisco
SW2(config)# interface range FastEthernet0/2 - 3
SW2(config-if-range)# switchport mode access
SW2(config-if-range)# switchport access vlan 10
SW2(config-if-range)# interface FastEthernet0/1
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 20
SW2(config-if)# exit

SW2(config)# vlan 30
SW2(config-vlan)# exit

SW2(config)# interface GigabitEthernet0/1
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk allowed vlan 10,30
SW2(config-if)# interface GigabitEthernet0/2
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk allowed vlan 10,20,30
```

![Настройка access и trunk портов на SW2](images/настройка%20access%20и%20trunk%20портов%20%20на%20sw2.png)

Проверка таблицы VLAN на `SW2` (`show vlan brief`) подтверждает наличие активного `VLAN 30` и перевод `Gig0/2` в транковый режим:

![Проверка show vlan brief и создание VLAN 30 на SW2](images/на%20sw2%20создан%20vlan%2030.png)

---

## 3. Настройка Router-on-a-Stick на маршрутизаторе `R1`

На физическом интерфейсе `GigabitEthernet0/0` созданы три 802.1Q-сабинтерфейса (`G0/0.1`, `G0/0.2`, `G0/0.3`), выступающие шлюзами по умолчанию для `VLAN 10`, `VLAN 20` и `VLAN 30`, после чего родительский интерфейс включён командой `no shutdown`:

```cisco
R1(config)# interface GigabitEthernet0/0.1
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 10.0.0.62 255.255.255.192
R1(config-subif)# interface GigabitEthernet0/0.2
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 10.0.0.126 255.255.255.192
R1(config-subif)# interface GigabitEthernet0/0.3
R1(config-subif)# encapsulation dot1Q 30
R1(config-subif)# ip address 10.0.0.190 255.255.255.192
R1(config-subif)# interface GigabitEthernet0/0
R1(config-if)# no shutdown
```

![Настройка сабинтерфейсов ROAS на R1](images/настройка%20roas%20на%20r1%20%281%29.png)

Проверка состояния интерфейсов (`show ip interface brief`):

```cisco
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES NVRAM  up                    up
GigabitEthernet0/0.1   10.0.0.62       YES manual up                    up
GigabitEthernet0/0.2   10.0.0.126      YES manual up                    up
GigabitEthernet0/0.3   10.0.0.190      YES manual up                    up
```

![Проверка состояния сабинтерфейсов на R1](images/настройка%20roas%20на%20r1%20%282%29.png)

---

## 4. Проверка связности (Inter-VLAN Ping)

Межсетевые проверки между узлами из разных VLAN на обоих коммутаторах подтверждают работу 802.1Q-транков и маршрутизацию через сабинтерфейсы `R1` (`TTL=127`; одиночный таймаут первого пакета при первичном обращении связан с ARP-разрешением):

* **`PC3` (`10.0.0.129`, `VLAN 30`, `SW1`) → `PC5` (`10.0.0.65`, `VLAN 20`, `SW2`):**

  ![Проверка ping PC3 — PC5](images/проверка%20работоспособности.png)

* **`PC6` (`10.0.0.4`, `VLAN 10`, `SW2`) → `PC3` (`10.0.0.129`, `VLAN 30`, `SW1`) — `0% loss`:**

  ![Проверка ping PC6 — PC3](images/проверка%20работоспособности%20%282%29.png)

* **`PC5` (`10.0.0.65`, `VLAN 20`, `SW2`) → `PC2` (`10.0.0.2`, `VLAN 10`, `SW1`):**

  ![Проверка ping PC5 — PC2](images/проверка%20работоспособности%20%283%29.png)