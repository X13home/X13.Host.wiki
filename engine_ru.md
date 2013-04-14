X13Engine.exe  - это написаное на C# .NET 4.0  приложение

`X13Engine.exe /i` - установить программу как сервис

`X13Engine.exe /u` - удалить сервис

`X13Engine.exe /c` - запустить программу как консольное приложение

### Репозиторий
Репозиторий является базовым сервисом X13.Home. В нём хранятся состояния всех элементов системы включая Лограмм и периферии. При изменении состояния элемента, его новое значение рассылается всем подписавшимся.

### MQTT Broker
**MQTT Supported features:**
* QoS 0,1
* Keep alive pings
* Publishing retained messages
* Publishing empty messages
* Subscribing to a topic inclusive wildchars
* Clean / unclean sessions
* Last Will

**Unsupported Features:**
* QoS 2

[Разграничение прав](security.dat_ru)

### MQTTS Broker
**Supported features:**
* QoS 0,1
* Keep alive pings
* Publishing retained messages
* Publishing empty messages
* Subscribing to a named topic
* Displaying topic name with each recieved message (aka verbose mode)
* Clean / unclean sessions
* Manual and automatic client ID generation
* Automatic gateway discovery
* Pre-defined topic IDs and short topic names

**Unsupported Features:**
* QoS -1, 2

### PLC
В репозитарии могут хранится вычисляемые функции, они содержат входы, выходы и необходимые параметры.

![plc_example](https://raw.github.com/X13home/x13home.github.com/master/ImgSrc/PLC_func.png)

При изменении входных значений или параметров рассчитываются выходные значения.

![Counter](http://s08.flagcounter.com/mini/Uatv/bg_FFFFFF/txt_000000/border_676D8F/flags_0)