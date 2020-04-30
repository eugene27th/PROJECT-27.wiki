# RUS (original)
## Параметры.
### Предустановка карты: `v.1.3.0`
* В предустановке указываются юниты, техника и объекты.
* **Файл -** `core\settings.sqf`. **Переменная -** `_map_preset` (STRING).
* В значении переменной указывается название предустановки:
  * **"european_aggressor" - европейские карты.**
    * rosche;
    * chernarus;
    * livonia;
    * и так далее.
  * **"middle_east" - средне-восточные карты.**
    * takistan;
    * fallujah;
    * lithium;
  * и так далее.
### Конфигурация спавна юнитов. `v.1.3.0.1`
* Подробнее в файле конфигурации - `core\unit_spawn_system\configuration.sqf`.
### Чёрный список арсенала. `v.1.3.0.1`
* **Файл -** `core\settings.sqf`. **Переменная -** `arsenal_black_list` (ARRAY)
* В массиве указываются классы вещей, которых не будет в арсенале у всех игроков.
### HQ UID. `v.1.3.0.1`
* **Файл -** `core\settings.sqf`. **Переменная -** `hqUID` (ARRAY)
* В массиве указываются UID игроков, которым будут доступны ключевые опции миссии вне зависимости от роли.

# ENG (machine translate)
## Parameters.
### Map preset: `v.1.3.0`
* In the preset, units, equipment and objects are indicated.
* **File -** `core\settings.sqf`. **Variable -** `_map_preset`. (STRING)
* The value of the variable indicates the name of the preset:
  * **"european_aggressor" - european maps.**
    * rosche;
    * chernarus;
    * livonia;
    * etc.
  * **"middle_east" - middle-east maps.**
    * takistan;
    * fallujah;
    * lithium;
  * etc.
### Unit spawn configuration. `v.1.3.0.1`
  * More details in the configuration file - `core\unit_spawn_system\configuration.sqf`.
### Arsenal black list. `v.1.3.0.1`
* **File -** `core\settings.sqf`. **Variable -** `arsenal_black_list` (ARRAY)
* The array indicates the classes of things that all players will not have in the arsenal.
### HQ UID. `v.1.3.0.1`
* **File -** `core\settings.sqf`. **Variable -** `hqUID` (ARRAY)
* The array contains the UIDs of players who will be able to access the key mission options, regardless of role.
