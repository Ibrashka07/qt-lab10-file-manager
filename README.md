# ЛР №10 · FileManagerDemo

Учебный пример методички: Qt Widgets, дерево QFileSystemModel + QTreeView, метаданные QFileInfo, просмотр текста, контекстное меню, QFileSystemWatcher, JSON / TXT / FMD. Разметка и сценарии из методички; переносы PDF исправлены, добавлены защиты от потери данных при ошибочном JSON и копировании на себя.

## Запуск
Открыть FileManagerDemo.pro в Qt Creator, выбрать Desktop Qt 6 и нажать «Запустить». В терминале можно сделать теневую сборку: qmake /путь/к/FileManagerDemo.pro, затем make; на Windows — сборщик комплекта Qt Creator.

## Данные
Используется QStandardPaths::AppDataLocation; фактический путь показан строкой [INIT]. Для обычной конфигурации это ~/Library/Application Support/University/FileManagerDemo на macOS, ~/.local/share/University/FileManagerDemo на Linux (либо XDG_DATA_HOME), %APPDATA%\University\FileManagerDemo на Windows. Автосохранение: project.json. Демонстрируйте файловые операции только в специально созданной тестовой папке.

Журнал: [INIT] каталог данных; [WATCH] наблюдение за каталогом; [PROJECT] восстановлен проект; [TEXT] экспорт выполнен; [BINARY] импорт выполнен; [COPY]/[RENAME]/[DELETE] файловые команды.
