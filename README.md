# grassCutter — тележка на 2× BLDC (передние) + Raspberry Pi

Управление двумя контроллерами **JRAHK Double Row 18 Tubes** (колёса **FL / FR**) с **Raspberry Pi Model B Rev 2**.

- Скорость: аналог **0–5 В** через **MCP4728** (I2C), каналы A/B
- Реверс: сухой контакт через **PC817** ×2
- Кинематика: **skid-steer / tank** (лево / право)
- E-STOP: контактор на BAT+

## Документация

| Файл | Содержание |
|---|---|
| [docs/harness.md](docs/harness.md) | Распиновка throttle/reverse, чеклист сверки |
| [docs/control_board.md](docs/control_board.md) | Схема платы, BOM, GPIO |
| [docs/power.md](docs/power.md) | Батарея, контактор, buck 5 В |
| [docs/JRAHK_Full_Catalog -1.pdf](docs/JRAHK_Full_Catalog%20-1.pdf) | Каталог контроллеров |

## Быстрый старт (на Pi)

```bash
sudo apt update
sudo apt install -y python3-pip python3-venv i2c-tools
# включить I2C: sudo raspi-config → Interface → I2C
git clone <repo> && cd grassCutter
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp config/config.example.yaml config/config.yaml
# отредактировать калибровку throttle и пины при необходимости
i2cdetect -y 1
python -m grasscutter.cli status
python -m grasscutter.cli arm
python -m grasscutter.cli drive --v 0.1 --w 0
python -m grasscutter.cli stop
python -m grasscutter.cli disarm
```

Без железа (мок):

```bash
GRASSCUTTER_MOCK=1 python -m grasscutter.cli drive --v 0.2 --w 0.1
```

## Карта GPIO (по умолчанию)

| Сигнал | BCM | Контакт на разъёме Pi |
|---|---|---|
| 3.3 V (TXS VCCA) | — | **1** |
| SDA | **GPIO2** | **3** |
| SCL | **GPIO3** | **5** |
| GND | — | **6** |
| DIR FL / FR | 17 / 27 | см. header |
| ESTOP enable | 24 | см. header |
| Status LED | 25 | см. header |

## Безопасность

Колёса в воздухе на первом прогоне. Не реверсить под тягой. Контактор по умолчанию выключен.
