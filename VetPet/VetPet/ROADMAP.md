# PawVital — Roadmap to Production & App Store Review

---

## 🔴 TIER 1 — Блокеры ревью (без этого Apple отклонит)

### 1.1 Privacy & Legal
- [x] **Дисклеймер "Not medical advice"** — экран при первом запуске + footer в настройках. Apple особенно строг к health-приложениям  
- [x] **App Tracking Transparency** — даже если не трекаем, указать в Info.plist что не используем  
- [x] **NSPhotoLibraryUsageDescription** — если добавим фото к эпизодам (пока не используем, но plist нужен чистый)  

### 1.2 Minimum Viable Functionality (Apple требует "достаточную полезность")
- [x] **Undo/отмена удаления** — при удалении эпизода и питомца показывать Undo-toast с возможностью отката (сейчас удаление мгновенное и необратимое)  
- [x] **Confirmation dialogs** — подтверждение перед удалением питомца в CompanionForgeSheet (сейчас только в Sanctum purge)  
- [x] **Пустые placeholder-экраны** для всех waypoint destinations (сейчас `Text("Trend Detail")` — Apple отклонит как stub)  

### 1.3 Crash Prevention
- [x] **Guard от пустого массива companions** при быстром переключении табов  
- [x] **Thread-safe GroveStorage** — обернуть read/write в serial queue (сейчас возможны race conditions при одновременной записи)  
- [x] **Обработка corrupt JSON** — если файл повреждён, не крашить, а сбросить к дефолту с уведомлением  
- [x] **Boundary checks** — scaleValue индексы (array out of bounds при levelHints[val-1] если val == 0)  

---

## 🟠 TIER 2 — UX-критичные (без этого приложение ощущается сырым)

### 2.1 Навигация и Flow
- [ ] **TrendDetailView** — полноценный экран графика по оси (7/14/30/all дней), выбор периода, среднее, мин/макс  
- [ ] **EpisodeDetailView** — просмотр и редактирование существующего эпизода (сейчас только создание)  
- [ ] **CompanionDetailView** — профиль питомца со всей историей, графиками, статистикой  
- [ ] **DayDetailView** — полная карточка дня: шкалы + все эпизоды + заметка  
- [ ] **Swipe-to-delete** на эпизодах и логах (стандартный iOS-паттерн, Apple ожидает)  
- [ ] **Pull-to-refresh** на Pulse и Chronicle  

### 2.2 Keyboard & Input
- [ ] **Toolbar "Done" над клавиатурой** для всех TextField (особенно decimalPad у weight — нет return key)  
- [ ] **Dismiss keyboard** при скролле или тапе вне поля  
- [ ] **Input validation** — вес не отрицательный, имя не пустое пробелы, дата эпизода не в будущем  

### 2.3 Haptic Feedback
- [ ] **UIImpactFeedbackGenerator** при:
  - тапе по шкале (light)  
  - сохранении эпизода (medium)  
  - получении бейджа (heavy + notification success)  
  - удалении (notification warning)  

### 2.4 Animations & Polish
- [ ] **Skeleton loading** при первом запуске табов (вместо мгновенного появления)  
- [ ] **Scale tap fill animation** — заливка "наливается" от 1 к выбранному, не просто переключается  
- [ ] **Badge unlock animation** — confetti/particles при получении нового бейджа (сейчас просто overlay)  
- [ ] **Streak fire animation** — пламя анимируется при входе (Lottie или нативный)  
- [ ] **Smooth calendar scroll** — при смене дня плавный переход содержимого  

### 2.5 Data Integrity
- [ ] **Migration system** — версионирование JSON-схемы. Если обновим модели, старые данные не должны теряться  
- [ ] **Backup/Restore** — экспорт всех данных в файл + импорт (через Files.app)  
- [ ] **iCloud Documents sync** (опционально) — хранить JSON в iCloud Drive для бэкапа между устройствами  

---

## 🟡 TIER 3 — Feature Complete (делает приложение конкурентоспособным)

### 3.1 Vet Report (PDF Export) — ключевая selling-point фича
- [ ] **ReportBuilderView** — выбор питомца + период + секции для включения  
- [ ] **PDF генерация** — нативный UIGraphicsPDFRenderer:
  - Header: имя питомца, период, дата генерации  
  - Шкалы: графики трендов за период  
  - События: таблица эпизодов с severity/notes  
  - Insights: наблюдения за период  
  - Footer: дисклеймер "observational data, not diagnosis"  
- [ ] **Share Sheet** для PDF (AirDrop, Mail, Files, мессенджеры)  
- [ ] **Сохранение истории отчётов** — список предыдущих PDF  

### 3.2 Мультипитомцы — полноценная поддержка
- [ ] **Глобальный переключатель "All Pets"** — агрегированный вид данных  
- [ ] **Цветовые маркеры питомцев** — каждый со своим акцентным цветом на графиках  
- [ ] **Reorder companions** — drag-and-drop порядок в списке  
- [ ] **Pet photo** — выбор из галереи + кроп + локальное хранение (альтернатива emoji-аватару)  

### 3.3 Insights Engine — расширение
- [ ] **Корреляции** — "Зуд чаще отмечается в дни с низким аппетитом" (локальный анализ)  
- [ ] **Триггеры из заметок** — если в dayNote написано "сменили корм", привязать к изменению шкал  
- [ ] **Недельная сводка** — push-уведомление "Ваша неделя: аппетит стабилен, 2 эпизода кашля"  
- [ ] **Паттерн дня недели** — "Активность обычно ниже по понедельникам"  

### 3.4 Gamification — расширение
- [ ] **Animated level-up screen** — полноэкранная анимация при смене уровня  
- [ ] **Weekly challenges** — "Залогируй все 7 дней" / "Добавь заметку к 3 эпизодам"  
- [ ] **Achievement history** — когда какой бейдж получен (с датой)  
- [ ] **Progress milestones** — 50/100/500 XP красивые отметки  

### 3.5 Charts & Visualization
- [ ] **Swift Charts** (iOS 16+) для трендов вместо кастомного Path — лучшее качество и accessibility  
- [ ] **Donut chart** — распределение эпизодов по типам  
- [ ] **Heatmap calendar** — год в виде тепловой карты активности (как GitHub contributions)  
- [ ] **Comparison mode** — сравнение двух периодов или двух питомцев  

---

## 🟢 TIER 4 — Polish & Delight (выделяет среди конкурентов)

### 4.1 Accessibility (Apple может проверить)
- [ ] **Dynamic Type** — весь текст масштабируется с системным размером  
- [ ] **accessibilityHint** для сложных элементов ("Double tap to set appetite to 3")  
- [ ] **Reduce Motion** — проверить `UIAccessibility.isReduceMotionEnabled`, упростить анимации  
- [ ] **High Contrast** — проверить читаемость золото-на-тёмном при увеличенном контрасте  

### 4.2 Notifications (опционально, но мощно для retention)
- [ ] **Daily reminder** — настраиваемое время "Пора отметить самочувствие 🐾"  
- [ ] **Streak at risk** — "Вы не логировали сегодня, стрик в опасности 🔥"  
- [ ] **Weekly digest** — "Сводка за неделю готова"  
- [ ] **Permission request** — мягкий, после первого логирования (не на онбординге)  


### 4.5 Onboarding & Engagement
- [ ] **Coach marks** — всплывающие подсказки при первом посещении каждой фичи  
- [ ] **Tooltip system** — "Did you know?" при третьем открытии   
- [ ] **What's New screen** — при обновлении приложения  

### 4.6 Data & Export
- [ ] **CSV export** — все логи и эпизоды в CSV для анализа в Excel  
- [ ] **Spotlight indexing** — поиск питомцев и эпизодов через системный поиск  
- [ ] **Shortcuts / Siri** — "Залогируй аппетит Макса на 4"  

