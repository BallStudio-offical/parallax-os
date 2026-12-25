# PARALLAX OS

**PARALLAX OS** — экспериментальный Debian-based Live Linux с интерфейсом XFCE в киберпанк-стиле.

## Что входит
- Debian 13 (Trixie), архитектура x86_64 (amd64)
- XFCE и LightDM
- Firefox ESR, Thunar и XFCE Terminal
- NetworkManager
- Тема Parallax-Cyber и фирменные обои
- Live-загрузка с ISO-образа

## Получение ISO
1. Откройте вкладку **Actions** этого репозитория.
2. Выберите workflow **Build PARALLAX OS ISO**.
3. Нажмите **Run workflow** и дождитесь завершения.
4. Откройте завершённый запуск и скачайте artifact **parallax-os-iso**.
5. Распакуйте ZIP-архив — внутри будет ISO для VirtualBox.

## Запуск в VirtualBox
Создайте виртуальную машину типа Linux / Debian (64-bit), выделите ей не менее 2 ГБ RAM и подключите ISO как оптический диск.

## Сборка
ISO собирается в GitHub Actions на облачном runner; локальная сборка не требуется.

Проект находится в разработке. Успешная сборка ISO будет подтверждена завершённым запуском GitHub Actions.
