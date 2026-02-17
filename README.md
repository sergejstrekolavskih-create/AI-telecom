# Telecom Digitizer

Преобразование эскиза линии связи (чертёж от руки) в схему с иконками. Модель YOLO распознаёт объекты на изображении, приложение рисует схему с иконками из папки `Icons`.

## Запуск на Hugging Face Spaces

1. Создайте новый Space, выберите **Gradio** SDK.
2. Загрузите в репозиторий:
   - `app.py` — основной код
   - `requirements.txt` — зависимости
   - `best.pt` — веса модели YOLO
   - **Иконки** — либо папка `Icons/` или `icons/`, либо отдельные файлы в корне репозитория (см. ниже).
3. В настройках Space укажите **App file**: `app.py`.
4. После сборки Space откройте интерфейс и загрузите чертёж — получите схему с иконками.

**Иконки** подхватываются в таком порядке:
- из папки `Icons/`, если есть;
- иначе из папки `icons/`;
- иначе из **корня репозитория** (отдельные файлы).

Имена файлов должны совпадать с классами модели (без расширения):  
`ats_station.png`, `concrete_stub.png`, `subscriber_house.png`.  
Для столба — файл `pole-removebg.png` (в коде он маппится в класс `pole`).

Пример структуры (иконки в корне, как на Hugging Face):

```
├── app.py
├── requirements.txt
├── best.pt
├── ats_station.png
├── concrete_stub.png
├── pole-removebg.png
├── subscriber_house.png
└── (остальные иконки по желанию)
```

Либо с папкой:

```
├── app.py
├── requirements.txt
├── best.pt
└── Icons/   (или icons/)
    ├── ats_station.png
    ├── concrete_stub.png
    ├── pole-removebg.png
    ├── subscriber_house.png
    └── ...
```

## Локальный запуск

```bash
pip install -r requirements.txt
python app.py
```

Откройте в браузере адрес, который выведет Gradio (обычно http://127.0.0.1:7860).
