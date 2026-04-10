# Полное руководство по Azerothcore Repack

## Содержание
1. [Установка сервера](#1-установка-сервера)
2. [Создание аккаунта](#2-создание-аккаунта)
3. [Настройка клиента](#3-настройка-клиента)
4. [Запуск и остановка сервера](#4-запуск-и-остановка-сервера)
5. [Включение Ollama Chat](#5-включение-ollama-chat)

---

## 1. Установка сервера

### Шаг 1.1: Скачивание

1. Скачайте уже собранный azeroth core сервер [google disk](https://drive.google.com/file/d/1dkDtO7ua09bwEfydqovRNSmXx0HhXjys/view?usp=drive_link)
2. Data папку с картами для сервера [google disk](https://drive.google.com/file/d/1VrWyo56obNyH2jSK7QyVxPhb1rHdbEvb/view?usp=drive_link) или [гит репозиторий](https://github.com/wowgaming/client-data/releases)

 ![Папка data](images/wow-data.png)

3. Скачайте клиент WoW 3.3.5a [torrent](https://drive.google.com/file/d/1ZK2jam8pC1h7vW4OFKvSs2IkWTqqBBX5/view?usp=drive_link) или [google disk](https://drive.google.com/drive/folders/1cCu5AUSqKOMORfYS1vG1pLIFczjfbhkp?usp=drive_link)

 ![Папка data](images/wow-client.png)

### Шаг 1.2: Распаковка

1. Распакуйте репак в любую папку (например: `E:\Azerothcore`)
2. Внутри папки репака создайте папку `data`

 ![Папка data](images/wow-acore-repack.png)

### Шаг 1.3: Установка файлов данных

1. Распакуйте содержимое архива с файлами данных в папку `data`
2. У вас должно получиться: `ваша_папка\data\` с файлами `M2`, `dbc`, `maps` и т.д.
3. Размер папки `data` должен быть примерно 3 ГБ

 ![Папка data](images/wow-acore-data-folder.png)

---

## 2. Создание аккаунта

### Шаг 2.1: Запуск сервера

1. Запустите файл `Start Server.bat`

 ![Папка data](images/star-server.png)

2. Дождитесь завершения загрузки worldserver (услышите звуковой сигнал)

 ![Папка data](images/start-server-1.png)
 ![Папка data](images/start-server-terminals.png)

### Шаг 2.2: Создание аккаунта

В окне worldserver введите:

```
account create Имя Пароль
```

**Пример:**
```
account create Test test123
```
 ![Папка data](images/account-create.png)

Это создаст аккаунт `Test` с паролем `test123`

### Шаг 2.3: Назначение прав GM

```
account set gmlevel Имя 3 1
```

**Пример:**
```
account set gmlevel Test 3 1
```

Уровень `3` = администратор (полные права GM)

 ![Папка data](images/account-create.png)

---

## 3. Настройка клиента

### Шаг 3.1: Редактирование realmlist

1. Откройте папку с вашим клиентом WoW
2. Найдите файл `realmlist.wtf`
3. Откройте его блокнотом (Notepad++)
4. Удалите всё содержимое и вставьте:

```
set realmlist 127.0.0.1
```

 ![Папка data](images/realmlist-location.png)

5. Сохраните файл

### Шаг 3.2: Запуск игры

1. Запустите WoW
2. Войдите под созданным аккаунтом
3. Готово!

 ![Папка data](images/wow-client-login.png)

---

## 4. Запуск и остановка сервера

### Запуск сервера

1. Запустите `Start Server.bat`
2. Дождитесь завершения загрузки worldserver
3. Минимальное время загрузки: ~2-5 минут

### Корректная остановка сервера

**ВСЕГДА останавливайте сервер правильно, иначе база данных повредится!**

1. В окне **worldserver.exe**: нажмите `Ctrl+C` один раз, подождите
2. В окне **authserver.exe**: нажмите `Ctrl+C` один раз, подождите
3. В окне **MySQL**: нажмите `Ctrl+C` два раза, подождите

---

## 5. Включение Ollama Chat

> **Что это?** Ollama Chat позволяет ботам отвечать на ваши сообщения с помощью ИИ (нейросеть). Боты будут говорить как настоящие игроки!

### Шаг 5.1: Установка Ollama

1. Перейдите на https://ollama.com
2. Скачайте и установите Ollama для Windows

### Шаг 5.2: Скачивание модели ИИ

Откройте **новый** терминал (CMD или PowerShell) и выполните:

```
ollama pull llama3.2:1b
```

- Это займет несколько минут (скачивается ~1.3 ГБ)
- Нужно сделать только один раз
- `llama3.2:1b` - самая легкая и быстрая модель
- Если у вас мощный ПК, можно попробовать: `ollama pull mistral:7b` или `ollama pull llama3.2:3b`

### Шаг 5.3: Включение модуля

Откройте файл (репак сервера):
```
configs/modules/mod_ollama_chat.conf
```

Найдите строку:
```
OllamaChat.Enable = 0
```

Измените на:
```
OllamaChat.Enable = 1
```

 ![Папка data](images/ollama-mod.png)
 ![Папка data](images/ollama-mod-text.png)

### Шаг 5.4: Отключение обычного чата ботов (рекомендуется)

Откройте файл (репак сервера):
```
configs/modules/playerbots.conf
```

Найдите и измените:
```
AiPlayerbot.RandomBotTalk = 0          # было 1
AiPlayerbot.RandomBotSuggestDungeons = 0 # было 1
AiPlayerbot.EnableBroadcasts = 0        # было 1
```

Это уберет стандартные фразы ботов, чтобы работал только ИИ-чат.

### Шаг 5.5: Запуск

#### Вариант А: Ollama еще не запущен

1. Откройте терминал и выполните:
   ```
   ollama serve
   ```
2. Оставьте это окно открытым
3. Запустите `Start Server.bat`

#### Вариант Б: Ollama уже работает

Проверьте, запущен ли Ollama:
```
tasklist | findstr ollama
```

Если видите `ollama.exe` в списке - Ollama уже работает, просто запустите сервер.

### Шаг 5.6: Проверка работы

1. Войдите в игру
 ![Папка data](images/wow-client-login.png)
 ![Папка data](images/wow-client-click-create.png)
 ![Папка data](images/wow-client-class.png)
 ![Папка data](images/wow-client-appearance.png)
 ![Папка data](images/wow-client-character.png)

2. Пригласите бота в группу:
 ![Папка data](images/wow-client-o.png)
 ![Папка data](images/wow-client-group.png)
   

3. Напишите боту в чат (whisper):

 ![Папка data](images/whisper_npc.png)
   ```
   "Привет, как дела?"
   ```

4. Бот "подумает" (100-500 мс) и ответит!

 ![Папка data](images/whisper_npc_text.png)
 
---

## Команды для управления Ollama (в консоли сервера или с GM правами)

| Команда | Описание |
|---------|----------|
| `.ollama reload` | Перезагрузить настройки модуля |
| `.ollama personality list` | Список доступных личностей ботов |
| `.ollama sentiment view` | Посмотреть отношения ботов с игроками |

---

## Решение проблем

### Боты не отвечают?

1. Проверьте, запущен ли Ollama:
   ```
   curl http://localhost:11434/api/tags
   ```
   Должен вернуться JSON со списком моделей.

2. Проверьте, что `OllamaChat.Enable = 1` в конфиге.

3. Перезагрузите модуль в консоли:
   ```
   ollama reload
   ```

### Сервер лагает от Ollama?

Откройте `configs/modules/mod_ollama_chat.conf` и измените:

```
OllamaChat.MaxBotsToPick = 1           # было 2 (меньше ботов отвечают)
OllamaChat.NumPredict = 40             # было 100 (короче ответы)
OllamaChat.PlayerReplyChance = 50      # было 90 (боты реже отвечают)
```

### Ошибка "port already in use"

Ollama уже запущен в фоне. Просто запустите сервер.

---

## Быстрая шпаргалка

```
1. Распаковать репак
2. Создать папку data, закинуть файлы данных
3. Распаковать обновление
4. account create Nickname password
5. account set gmlevel Nickname 3 1
6. Изменить realmlist.wtf на "set realmlist 127.0.0.1"
7. Запустить WoW

--- Ollama ---
8. Установить Ollama с ollama.com
9. ollama pull llama3.2:1b
10. mod_ollama_chat.conf: OllamaChat.Enable = 1
11. playerbots.conf: RandomBotTalk = 0
12. ollama serve (в отдельном окне)
13. Запустить сервер
14. пригласить бота и написать ему!
```

---

## Конфиги модулей

Основные файлы конфигурации находятся в папке `configs/modules/`:

| Файл | Описание |
|------|----------|
| `playerbots.conf` | Настройки ботов |
| `mod_ollama_chat.conf` | Настройки Ollama |
| `individualProgression.conf` | Индивидуальный прогресс |
| `AutoBalance.conf` | Автобаланс сложности |
| `AHBot.conf` | Настройки аукциона |

---

*Гайд составлен для Azerothcore WoTLK Repack (Playerbots + Individual Progression)*
