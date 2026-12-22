# Project Stella Montis

[English version](README.md)

Project Stella Montis (PSM) меняет гамму монитора, пока Arc Raiders на переднем плане. Тёмные участки остаются читаемыми. Светлые не остаются выжженными. Регулировка автоматическая: гамму не нужно выставлять руками в панели NVIDIA или где-либо ещё.

Меню и инвентарь определяются по картинке; гамма там не меняется. Программа читает изображение рабочего стола и пишет гамма-рампу монитора. Память игры не читается, ничего не внедряется, ввод не посылается.

Работает в режиме без рамки или в окне; эксклюзивный полный экран прячет и оверлей, и рампу. Язык интерфейса совпадает с языком Windows: русский, если Windows на русском, иначе английский. Один запуск от администратора снимает потолок Windows на гамма-рампы (`GdiIcmGammaRange`); без него потолок около 1.4–1.5.

## Настройки

Пишутся в `PSM.ini` при каждом изменении. Рядом с `psm.py` при запуске из исходников; в `%LOCALAPPDATA%\Project Stella Montis` у установленной сборки.

| Вкладка | Элемент | Смысл |
|---------|---------|-------|
| Гамма | Гамма макс. / мин. | Потолок на тёмных сценах, пол на ярких |
| Гамма | Порог срабатывания | Наименьшее смещение цели, после которого гамма едет |
| Гамма | Режим | Авто или фиксированная ручная гамма |
| Круг | Диаметр | Круг замера, % высоты окна игры |
| Круг | Показать область на экране | Зелёный оверлей круга и колец кривой |
| Круг | Кривая влияния | Сколько весит центр относительно края |
| Опрос | Частота опроса яркости | Как часто снимается круг |
| Опрос | Частота опроса статуса игры | Как часто проверяется кнопка ESC |
| Опрос | Мощности вычисления | Шейдер на видеокарте или numpy на процессоре |

## Структура проекта

| Путь | Роль |
|------|------|
| `psm.py` | Вход |
| `src/core/` | Пути, настройки, строки интерфейса |
| `src/kernel/` | Граница с Windows: окно, рампы гаммы, захват DXGI |
| `src/modules/` | Детектор меню, кривая влияния |
| `src/daemon/` | Фоновый цикл |
| `src/ui/` | Окно |
| `assets/` | Шаблон контура ESC, значок окна |

Как устроен цикл: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Сборка

Windows, Python 3.10. Зависимости для запуска — `requirements.txt`. Nuitka нужен компилятор C; если его нет, Nuitka может скачать MinGW.

```powershell
pip install -r requirements.txt nuitka
$env:PYTHONPATH = "src"
python -m nuitka --standalone --windows-console-mode=disable `
  --windows-icon-from-ico=assets/icon.ico --enable-plugin=tk-inter `
  --include-package=dxcam --include-package=comtypes `
  --include-package-data=dxcam --include-data-dir=assets=assets `
  --output-dir=build --output-filename="Project Stella Montis.exe" `
  --company-name=Factiosi --product-name="Project Stella Montis" `
  --file-version=1.0.1.0 --product-version=1.0.1.0 `
  --file-description="Project Stella Montis" psm.py
```

`PYTHONPATH` должен включать `src`, иначе Nuitka не видит пакеты. `--file-version` и `--product-version` — номер из `pyproject.toml` и четвёртый компонент `.0`. Файл — `build/psm.dist/Project Stella Montis.exe`. `PSM.ini` и `psm_baseline.dat` в эту папку не входят: программа пишет их рядом с собой при запуске.

Установщик — Inno Setup 6: компилировать `installer/setup.iss`, когда папка выше уже есть. Файл установки — `installer/output/Project Stella Montis 1.0.1.exe`. Скрипт не кладёт в пакет `PSM.ini` и сохранённую рампу.
