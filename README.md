# 🎤 Приложение для транскрибации речи в реальном времени

Веб-приложение на Python + Flask для преобразования речи в текст в реальном времени с использованием Google Speech Recognition API.

##  Описание

Приложение позволяет:
- Записывать речь через микрофон в браузере
- Автоматически транскрибировать речь в текст
- Отображать результат на странице по мере записи
- Накапливать текст от нескольких записей

## 🛠 Технологии

- **Backend:** Python 3.8+, Flask
- **Speech Recognition:** Google Speech Recognition API (бесплатно)
- **Frontend:** HTML, CSS, JavaScript (Web Audio API)

##  Установка

### Предварительные требования

- Python 3.8 или выше
- pip (менеджер пакетов Python)
- Микрофон
- Современный браузер (Chrome, Firefox, Edge)

### Шаг 1: Клонирование репозитория

```bash
git clone <your-repository-url>
cd <repository-name>
```

### Шаг 2: Создание виртуального окружения (рекомендуется)

#### Windows:
```bash
python -m venv venv
venv\Scripts\activate
```

#### macOS/Linux:
```bash
python3 -m venv venv
source venv/bin/activate
```

### Шаг 3: Установка зависимостей

```bash
pip install -r requirements.txt
```

**Важно для Windows:** Если возникают проблемы с установкой PyAudio, установите его отдельно:
```bash
pip install pipwin
pipwin install pyaudio
```

**Для macOS:**
```bash
brew install portaudio
pip install pyaudio
```

**Для Linux (Ubuntu/Debian):**
```bash
sudo apt-get install python3-pyaudio portaudio19-dev
pip install pyaudio
```

### Шаг 4: Создание структуры папок

```bash
mkdir templates
```

Убедитесь, что файл `index.html` находится в папке `templates/`.

##  Запуск приложения

### Запуск сервера

```bash
python app.py
```

Вы должны увидеть сообщение:
```
 * Running on http://0.0.0.0:5000
```

### Открытие приложения

Откройте браузер и перейдите по адресу:
```
http://localhost:5000
```

##  Использование

1. **Откройте приложение** в браузере
2. **Нажмите "Начать запись"** - браузер запросит разрешение на доступ к микрофону
3. **Разрешите доступ** к микрофону
4. **Говорите** в микрофон
5. **Нажмите "Остановить запись"** когда закончите
6. **Дождитесь обработки** - текст появится в поле ниже
7. Можно продолжить записывать новые фрагменты - они будут добавляться к существующему тексту

## 📁 Структура проекта

```
project/
│
├── app.py                 # Flask сервер
├── requirements.txt       # Зависимости Python
├── README.md             # Документация
│
└── templates/
    └── index.html        # Веб-интерфейс
```

##  Конфигурация

### Изменение языка распознавания

В файле `app.py` найдите строку:
```python
text = recognizer.recognize_google(audio_data, language='ru-RU')
```

Измените `'ru-RU'` на нужный язык:
- `'en-US'` - английский
- `'de-DE'` - немецкий
- `'fr-FR'` - французский
- и т.д.

### Изменение порта

В файле `app.py` измените:
```python
app.run(debug=True, host='0.0.0.0', port=5000)
```

## Решение проблем

### Ошибка доступа к микрофону
- Убедитесь, что браузер имеет разрешение на использование микрофона
- Для Chrome/Edge требуется HTTPS или localhost

### Ошибка установки PyAudio
- Windows: используйте `pipwin install pyaudio`
- macOS: установите portaudio через Homebrew
- Linux: установите `python3-pyaudio` через apt

### Ошибка "Не удалось распознать речь"
- Говорите четче и громче
- Проверьте уровень громкости микрофона
- Убедитесь в наличии интернет-соединения (Google API требует интернет)

### Ошибка подключения к Google API
- Проверьте интернет-соединение
- Попробуйте позже (возможны ограничения API)

## Развертывание в интернете

Для развертывания приложения на сервере:

### На Heroku:
1. Создайте `Procfile`:
```
web: python app.py
```
2. Добавьте в `requirements.txt` gunicorn
3. Измените последнюю строку `app.py` на:
```python
app.run(host='0.0.0.0', port=int(os.environ.get('PORT', 5000)))
```

### На PythonAnywhere / Render / Railway:
Следуйте документации платформы для развертывания Flask-приложений.

##  Лицензия

Этот проект создан для тестового задания.


##  Полезные ссылки

- [Flask Documentation](https://flask.palletsprojects.com/)
- [SpeechRecognition Library](https://pypi.org/project/SpeechRecognition/)
- [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)

---

##  Поддержка

При возникновении вопросов или проблем, пожалуйста, создайте Issue в репозитории.