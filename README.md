# Привет, я [aaateh](https://github.com/aaateh) 👋

## 🔥 Кастомные виджеты Pock для Touch Bar

Custom widgets for [Pock](https://pock.app) — the Touch Bar manager for MacBook Pro. Все написаны на Swift, собираются без Xcode, лицензия MIT.

---

### 1. 🔔 Уведомления OpenChamber
![Уведомления OpenChamber](assets/pock-openchamber.png)
Мигающий «?» (вопрос) / «!» (подтверждение) + кубик-кнопка; «✓N» — компактный двухэтажный счётчик завершившихся сессий (зелёная галочка сверху, цифра снизу). Клик по галочке — сброс, по остальному — открыть приложение.
→ [Репозиторий](https://github.com/aaateh/pock-openchamber-widget) · [Скачать .pock](https://github.com/aaateh/pock-openchamber-widget/releases/tag/v1.1.0)

---

### 2. 📊 ПРОЦ / ОПЕР
![CPU / RAM](assets/pock-stats.png)
Нагрузка процессора и памяти в двух строках. По умолчанию — маленькие иконки и проценты: тап переключает иконки/слова, долгое нажатие открывает «Мониторинг системы». Значения кешируются — не пропадают при пробуждении. Обновление раз в 15 секунд. Подписи строк (для текстового режима) настраиваются файлом stats-labels.txt рядом с виджетом (по умолчанию CPU / RAM, можно «ПРОЦ» / «ОПЕР»).
→ [Репозиторий](https://github.com/aaateh/pock-stats-widget) · [Скачать .pock](https://github.com/aaateh/pock-stats-widget/releases/tag/v1.2.0)

---

### 3. 🔋 Батарейка + дата
![Батарейка + дата](assets/pock-batterydate.png)
Сверху — уровень заряда (заливка + процент), снизу — дата. Выравнивание по центру.
→ [Репозиторий](https://github.com/aaateh/pock-batterydate-widget) · [Скачать .pock](https://github.com/aaateh/pock-batterydate-widget/releases/tag/v1.0.0)

---

### 4. 🚀 Dock Enhanced
![Dock Enhanced](assets/pock-dock-enhanced.png)
Улучшенный Dock-виджет: скрывайте приложения по списку (по умолчанию Chrome), бейджи непрочитанных как в Dock, меню долгого нажатия (Quit / Force Quit / Show all windows).
→ [Репозиторий](https://github.com/aaateh/pock-dock-widget-enhanced)

---

### 5. 📋 Буфер обмена
![Буфер обмена](assets/pock-clipboard.png)
Текст из буфера — 1–3 строки с авто-подгоном (длинные ссылки и куски без пробелов переносятся по символам) — и миниатюра картинки. Клик по виджету — вставка (⌘V), 🔒 — приватное содержимое. Фиксированная ширина не сдвигает соседей.
→ [Репозиторий](https://github.com/aaateh/pock-clipboard-widget) · [Скачать .pock](https://github.com/aaateh/pock-clipboard-widget/releases/tag/v1.0.1)
---

### 6. 🧘 Практики
![Практики](assets/pock-practice.png)
Одна картинка из 11 («восемь благих символов», алый шар, дерево, флажки): смена каждые 10 минут по кругу — слот считается по часам, перезапуск Pock ничего не сбивает. Клик — следующая картинка. Во сне панель молчит.
→ [Репозиторий](https://github.com/aaateh/pock-practice-widget) · [Скачать .pock](https://github.com/aaateh/pock-practice-widget/releases/tag/v1.0.0)

---

### Установка
1. Скачай `.pock` из Releases виджета.
2. Двойной клик по файлу — виджет появится в Pock.
3. Включи его в **Настройки Pock → Виджеты**.

Требования: MacBook Pro с Touch Bar, [Pock](https://pock.app) 0.9+. Для Dock Enhanced также нужно разрешение «Универсальный доступ» для Pock (ради бейджей).

Лицензия: MIT.
