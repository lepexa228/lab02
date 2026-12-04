# AppSec Lab02 — Linux Security

## Цель работы

Изучение основных команд Linux, файловых систем, механизмов управления пользователями и группами, разграничения доступа и специальных битов прав доступа.

## Содержание работы

- Исследование файловой системы ext4 в WSL2.
- Работа с утилитами find, locate и updatedb.
- Исправление ошибок программы Pygame.
- Управление пользователями и группами.
- Настройка прав доступа с помощью chmod и chgrp.
- Исследование POSIX ACL.
- Исследование SUID и sticky bit.
- Анализ процессов операционной системы.

## Структура репозитория

| Файл | Назначение |
|---|---|
| pygamesteel.py | Исходная программа с ошибками |
| pygamesteel_fixed.py | Исправленная программа |
| requirements.txt | Зависимости Python |
| nmapres.txt | Файл для результатов Nmap |
| test_privesc.sh | Скрипт для исследования SUID |

## Запуск программы

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python pygamesteel_fixed.py
```

## Отчёт

https://gist.github.com/lepexa228/824f00e7a04fee51b0049c909a9f40e9

## Лабораторная работа № 3

[Network Scanning](README_lab03.md)
