# operational-systems
**Студентка:** Волошина Софія
**Група:** ІПЗ-42

# Лабораторна робота №1 Навігація, маніпулювання файловою ієрархією та базова фільтрація даних у GNU Bash

## Крок 1. Перевірка середовища
- Оболонка: GNU Bash
- Версія: 5.3.9(1)-release
- Поточний каталог (`pwd`): /home/admin1
- Користувач (`whoami`): admin1

# Лабораторна робота №2 Системні виклики ядра Linux для роботи з файловими дескрипторами
### Команди компіляції та запуску

## Завдання 1–2 (fd_demo.c):
```bash
gcc -Wall -Wextra -pedantic -o fd_demo fd_demo.c
./fd_demo
strace -e trace=openat,read,write,lseek,close ./fd_demo
```

## Завдання 3 (copy_file.c):
```bash
gcc -Wall -Wextra -pedantic -o copy_file copy_file.c
./copy_file notes.txt notes-copy.txt
cmp notes.txt notes-copy.txt
```

# Лабораторна робота №3 Керування життєвим циклом процесів у C/Linux

## Завдання 1–2 (process_demo.c):
```bash
gcc -Wall -Wextra -pedantic -o process_demo process_demo.c
./process_demo
```

## Завдання 3 (worker_children.c):
```bash
gcc -Wall -Wextra -pedantic -o worker_children worker_children.c
./worker_children
```

# Лабораторна робота №4 Створення та керування потоками POSIX Threads

## Завдання 1–2 (threads_demo.c):
```bash
gcc -Wall -Wextra -pedantic -pthread -o threads_demo threads_demo.c
./threads_demo
```

## Завдання 3 (sum_array.c):
```bash
gcc -Wall -Wextra -pedantic -pthread -o sum_array sum_array.c
./sum_array
```

# Лабораторна робота №5 Моделювання алгоритмів планування процесора

### Команди компіляції та запуску

```bash
gcc -Wall -Wextra -pedantic -o scheduler_sim scheduler_sim.c
./scheduler_sim
```

# Лабораторна робота №6 Синхронізація потоків м'ютексами та семафорами

### Команди компіляції та запуску

```bash
gcc -Wall -Wextra -pedantic -pthread -o race_demo race_demo.c
./race_demo

gcc -Wall -Wextra -pedantic -pthread -o race_fixed race_fixed.c
./race_fixed

gcc -Wall -Wextra -pedantic -pthread -o semaphore_demo semaphore_demo.c
./semaphore_demo
