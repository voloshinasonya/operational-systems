# operational-systems
**Студентка:** Волошина Софія
**Група:** ІПЗ-42
**Робота:** Лабораторна робота №1

## Крок 1. Перевірка середовища
- Оболонка: GNU Bash
- Версія: 5.3.9(1)-release
- Поточний каталог (`pwd`): /home/admin1
- Користувач (`whoami`): admin1

## Лабораторна робота №2
### Команди компіляції та запуску

## Завдання 1–2 (fd_demo.c):
gcc -Wall -Wextra -pedantic -o fd_demo fd_demo.c
./fd_demo
strace -e trace=openat,read,write,lseek,close ./fd_demo

## Завдання 3 (copy_file.c):
gcc -Wall -Wextra -pedantic -o copy_file copy_file.c
./copy_file notes.txt notes-copy.txt
cmp notes.txt notes-copy.txt

## Лабораторна робота №3

## Завдання 1–2 (process_demo.c):
gcc -Wall -Wextra -pedantic -o process_demo process_demo.c
./process_demo

## Завдання 3 (worker_children.c):
gcc -Wall -Wextra -pedantic -o worker_children worker_children.c
./worker_children
