# CV Studio | Pulsuz CV Qurucusu | Бесплатный Конструктор Резюме

**Azərbaycan dilində**

**CV Studio** – brauzerinizdə işləyən, tam interaktiv, çoxdilli CV (rezume) qurucusu.  
Heç bir qeydiyyat tələb etmir, məlumatlarınız yalnız sizin kompüterinizdə saxlanılır.

### Xüsusiyyətlər
- **Çoxdilli interfeys**: Azərbaycan, İngilis, Rus dillərində tam tərcümə olunmuş menyu, bölmə başlıqları, bildirişlər.
- **Canlı redaktə**: İstənilən mətnin üzərinə klikləyərək birbaşa CV üzərində düzəliş edin.
- **Sağ klik menyusu**: Seçilmiş mətn üçün **Qalın**, *İtalik*, <u>Alt xətt</u>, mətn rəngi (20+ rəng), formatı təmizləmə, ölçü dəyişmə, dublikat, element silmə.
- **12+ unikal rəng mövzusu**: İşıqlı, Qaranlıq və Mono qrupları altında xüsusi fon, mətn, vurğu rəngləri.
- **Fərdi bölmələr**: Təcrübə, Təhsil, Bacarıqlar, Dillər (səviyyə seçimi ilə) və istədiyiniz qədər xüsusi bölmə əlavə edin.
- **Profil şəkli**: PNG/JPG yükləyə, göstərə/gizlədə bilərsiniz. Şəkil ixrac olunan PDF-də də dairəvi olaraq görünür.
- **Sürüşdürüb yerləşdirmə (Drag & Drop)**: Bölmələri dartaraq sıralamasını dəyişdirin.
- **JSON idxal/ixrac**: Hazır JSON məlumatını bir kliklə CV-yə çevirin, və ya öz CV-nizi JSON olaraq yükləyin.
- **İxrac**: Yüksək keyfiyyətli **PDF** və **JPG** formatlarında ixrac. İxrac zamanı "Əlavə et" düymələri gizlədilir.
- **Geri/Qabağa (Undo/Redo)**: Tarixçə 20 addıma qədər, klaviatura qısayolları (Ctrl+Z / Ctrl+Shift+Z).
- **Avtomatik yaddaş**: Bütün dəyişikliklər `localStorage`-da saxlanılır, səhifəni yeniləsəniz belə itmir.
- **3D Tilt effekti**: Masaüstü cihazlarda CV kağızı siçan hərəkətinə uyğun əyilir.
- **Responsive dizayn**: Mobil planşet və telefonlarda rahat istifadə.

### Fayl strukturu
Bütün layihə **tək bir `index.html` faylından** ibarətdir. Heç bir asılılıq, `node_modules` və ya quraşdırma tələb etmir.

### İstifadə olunan texnologiyalar
- HTML5, CSS3 (Bootstrap 5.3)
- JavaScript (Vanilla JS, heç bir framework yoxdur)
- [Font Awesome 6.5](https://fontawesome.com) – ikonlar
- [Google Fonts](https://fonts.google.com) – mətn şriftləri
- [html2canvas](https://html2canvas.hertzen.com) – PDF/JPG yaratmaq üçün
- [jsPDF](https://github.com/parallax/jsPDF) – PDF faylı qurmaq

### Necə işə salmaq
CV Studio brauzerdə lokal server olmadan **açılmır**, çünki bəzi funksiyalar (xüsusilə şəkil ixracı) `file://` protokolunda işləmir.

1. Reponu klonlayın və ya `index.html` faylını yükləyin.
2. **Lokal server** başladın:
   - **VS Code** istifadəçiləri: *Live Server* genişləndiricisini quraşdırın və `Go Live` düyməsinə basın.
   - **Terminal**: Layihə qovluğunda `python -m http.server` yazın və brauzerinizdə `http://localhost:8000` ünvanını açın.
3. Brauzerdə CV-nizi düzəldin, ixrac edin!

### İstifadə qaydası
- **Redaktə**: İstənilən mətnin üzərinə iki dəfə klikləyin.
- **Formatlama**: Mətni seçin və sağ klikləyin.
- **Bölmə əlavə etmək**: Sol paneldəki `+` düymələrindən istifadə edin.
- **İxrac etmək**: `PDF ixrac` və ya `JPG ixrac` düyməsini basın.

### Müəllif
İlahə İsmayılova – [LinkedIn](https://www.linkedin.com/in/ilaha-ismayilova/)

---

**English**

**CV Studio** is a fully interactive, multilingual CV builder that runs directly in your browser.  
No registration required, your data stays on your machine.

### Features
- **Multilingual Interface**: Fully translated into Azerbaijani, English, Russian (menus, section titles, notifications).
- **Inline editing**: Click any text on the CV to edit it directly.
- **Right‑click context menu**: **Bold**, *Italic*, <u>Underline</u>, text color (20+ colors), clear formatting, size adjustment, duplicate, delete element.
- **12+ unique color themes**: Grouped as Light, Dark, Mono with custom backgrounds, text and accent colors.
- **Custom sections**: Add Experience, Education, Skills, Languages (with level picker) and any number of custom sections.
- **Profile photo**: Upload PNG/JPG, show/hide it. The photo is exported correctly in the PDF as a circle.
- **Drag & drop**: Rearrange sections by dragging.
- **JSON import/export**: Apply a ready JSON with one click, or download your CV as JSON.
- **Export**: High‑quality **PDF** and **JPG** export. “Add” buttons are hidden during export.
- **Undo/Redo**: History up to 20 steps, keyboard shortcuts (Ctrl+Z / Ctrl+Shift+Z).
- **Auto‑save**: All changes are stored in `localStorage`, survive page reloads.
- **3D Tilt effect**: On desktop, the CV paper tilts with mouse movement.
- **Responsive design**: Works on tablets and phones.

### File structure
The entire project is a **single `index.html` file**. No dependencies, no `node_modules`, no install required.

### Technologies used
- HTML5, CSS3 (Bootstrap 5.3)
- JavaScript (Vanilla JS, no framework)
- [Font Awesome 6.5](https://fontawesome.com) – icons
- [Google Fonts](https://fonts.google.com) – typography
- [html2canvas](https://html2canvas.hertzen.com) – PDF/JPG rendering
- [jsPDF](https://github.com/parallax/jsPDF) – PDF generation

### Getting started
CV Studio **cannot be opened directly from `file://`** because some features (e.g. image export) require a local server.

1. Clone the repo or download the `index.html` file.
2. Start a **local server**:
   - **VS Code users**: Install the *Live Server* extension and click `Go Live`.
   - **Terminal**: In the project folder, run `python -m http.server` and open `http://localhost:8000` in your browser.
3. Build your CV and export it!

### Usage
- **Edit**: Double‑click any text.
- **Format**: Select text and right‑click.
- **Add sections**: Use the `+` buttons on the left panel.
- **Export**: Click `PDF ixrac` or `JPG ixrac`.

### Author
Ilaha Ismayilova – [LinkedIn](https://www.linkedin.com/in/ilaha-ismayilova/)

---

**Русский**

**CV Studio** – это полностью интерактивный, многоязычный конструктор резюме, работающий прямо в браузере.  
Регистрация не требуется, ваши данные остаются на вашем компьютере.

### Возможности
- **Многоязычный интерфейс**: Полный перевод на азербайджанский, английский, русский (меню, заголовки, уведомления).
- **Редактирование на месте**: Кликните по любому тексту на резюме, чтобы изменить его.
- **Контекстное меню по правой кнопке**: **Жирный**, *Курсив*, <u>Подчёркнутый</u>, цвет текста (20+ цветов), очистка форматирования, размер шрифта, дублирование, удаление элемента.
- **12+ уникальных цветовых тем**: Сгруппированы как Светлые, Тёмные, Моно с настраиваемыми фонами, цветом текста и акцентов.
- **Пользовательские разделы**: Опыт работы, Образование, Навыки, Языки (с выбором уровня) и любое количество дополнительных разделов.
- **Фото профиля**: Загрузка PNG/JPG, возможность скрыть/показать. Фото корректно экспортируется в PDF в виде круга.
- **Перетаскивание (Drag & Drop)**: Меняйте порядок разделов мышью.
- **Импорт/экспорт JSON**: Вставьте готовый JSON и получите резюме, или скачайте своё резюме в формате JSON.
- **Экспорт**: Высококачественный экспорт в **PDF** и **JPG**. Кнопки «Добавить» скрываются при экспорте.
- **Отмена/Повтор (Ctrl+Z / Ctrl+Shift+Z)**: История до 20 шагов.
- **Автосохранение**: Все изменения сохраняются в `localStorage` и не теряются при перезагрузке страницы.
- **3D‑эффект наклона**: На десктопе лист резюме поворачивается за мышью.
- **Адаптивный дизайн**: Корректно отображается на планшетах и телефонах.

### Структура проекта
Весь проект – это **один файл `index.html`**. Никаких зависимостей, `node_modules`, установки не требуется.

### Используемые технологии
- HTML5, CSS3 (Bootstrap 5.3)
- JavaScript (Vanilla JS, без фреймворков)
- [Font Awesome 6.5](https://fontawesome.com) – иконки
- [Google Fonts](https://fonts.google.com) – шрифты
- [html2canvas](https://html2canvas.hertzen.com) – создание изображений для PDF/JPG
- [jsPDF](https://github.com/parallax/jsPDF) – генерация PDF

### Как запустить
CV Studio **нельзя открывать напрямую через `file://`**, так как некоторые функции (например, экспорт фото) требуют локального сервера.

1. Клонируйте репозиторий или скачайте файл `index.html`.
2. Запустите **локальный сервер**:
   - **Пользователи VS Code**: Установите расширение *Live Server* и нажмите `Go Live`.
   - **Терминал**: В папке проекта выполните `python -m http.server` и откройте в браузере `http://localhost:8000`.
3. Редактируйте резюме и экспортируйте его!

### Использование
- **Редактирование**: Дважды кликните по тексту.
- **Форматирование**: Выделите текст и нажмите правую кнопку мыши.
- **Добавление разделов**: Используйте кнопки `+` на левой панели.
- **Экспорт**: Нажмите `PDF` или `JPG`.

###  Автор
Илаха Исмаилова – [LinkedIn](https://www.linkedin.com/in/ilaha-ismayilova/)
