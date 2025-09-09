Дом — MVP (локальный, без сервера)

1) Запуск
- Откройте файл login.html в браузере.
- Учётки: Никося/Никося123, Славик/Славик123, admin/admin123.

2) Логика недели
- Чекбокс — статус 'done', крестик — 'skipped'.
- День скрывается, когда в нём нет задач 'todo'.
- В воскресенье, если вся неделя заполнена (все задачи 'done' или 'skipped'), происходит сброс — все дни появляются снова.

3) Админ-конструктор
- Файл admin.html (вход под admin).
- Создание вкладок, блоков; публикация делает их видимыми на главной.
- Блоки: h2, p, checklist, accordion, hr.

4) Хранение
- localStorage: dom.currentUser, dom.tasks.*, dom.taskStates.*, dom.hiddenDays.*, dom.gifts.*, dom.cms.*

5) Дальше (Supabase)
- На следующем шаге заменим localStorage на Supabase (Auth + Postgres + RLS + Realtime) по ТЗ.
