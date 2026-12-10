# Практическое задание № 9. Git

**Цель работы:** изучить основные команды Git, работу с индексом, коммитами и ветками, восстановление файлов, объединение веток и отправку изменений на GitHub.

**Среда выполнения:** Windows, PowerShell, текстовый редактор «Блокнот», Git, GitHub.  
**Дата выполнения:** 10.12.2026.  
**Задание:** на оценку 4 (включая задания на оценку 3).  
**Репозиторий:** [labsC](https://github.com/Molix13/labsC). Рабочая папка — `lab9_git`. В репозитории главная ветка называется `main`, поэтому вместо `master`, указанной в методичке, использовалась `main`.

## 1. Начальная настройка

В PowerShell были настроены имя и почта автора коммитов через `git config --global user.name` и `git config --global user.email`. В качестве текстового редактора Git настроен Блокнот (`git config --global core.editor notepad`).

Репозиторий был клонирован, после чего создана папка лабораторной работы и файл отчёта:

```powershell
git clone https://github.com/Molix13/labsC
cd labsC
mkdir lab9_git
cd lab9_git
New-Item README.md -ItemType File
```

Клонирование завершилось успешно. В локальной копии репозитория создана папка лабораторной работы.

![Успешное клонирование](screenshots/01_clone.png)

![Создание папки лабораторной](screenshots/01.png)

*Рисунок 1 — Клонирование и создание README.md (фрагменты терминала).*

Файл отчёта был открыт в Блокноте, заполнен начальным описанием, добавлен в индекс, закоммичен и отправлен на GitHub:

```powershell
notepad README.md
git add README.md
git commit -m "Create lab 9 report"
git push
```

Создан коммит `10a2ebd`. Отправка изменений в удалённую ветку `origin/main` прошла успешно.

## 2. Задание на оценку 3

### 2.1. Состояние репозитория и журнал (пункты 1–2)

```powershell
git status
git log
```

Команда `git status` показала, что текущая ветка — `main`, она синхронизирована с `origin/main`, а рабочее дерево не содержит изменений (`nothing to commit, working tree clean`). Команда `git log` отобразила начальный коммит `3ab3bd6` и коммит `10a2ebd` с начальным отчётом.

![Первый коммит отчёта, статус и журнал](screenshots/02.png)

*Рисунок 2 — Отправка отчёта, состояние репозитория и история коммитов.*

### 2.2. Создание и индексация sort.c (пункты 3–8)

```powershell
New-Item sort.c -ItemType File
notepad sort.c
```

В файл была добавлена функция пузырьковой сортировки без `main()`. Функция сравнивает соседние элементы массива и меняет их местами при нарушении порядка возрастания.

```c
void sort(int a[], int n) {
    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - i - 1; j++) {
            if (a[j] > a[j + 1]) {
                int temp = a[j];
                a[j] = a[j + 1];
                a[j + 1] = temp;
            }
        }
    }
}
```

```powershell
git status
git add sort.c
git status
git commit -m "Add sorting function"
git status
```

До `git add` файл находился в разделе `Untracked files`. После индексации — в `Changes to be committed` с пометкой `new file`. После коммита `c053450` рабочее дерево стало чистым, а локальная ветка опережала удалённую на один коммит.

![Создание, индексация и коммит sort.c](screenshots/03.png)

*Рисунок 3 — Изменение статуса файла на разных этапах.*

### 2.3. Изменение файла и повторные коммиты (пункты 9–17)

В файл был добавлен комментарий `// Bubble sort`. После сохранения `git status` показал неиндексированное изменение (`modified: sort.c`). Затем оно было добавлено в индекс:

```powershell
git status
git add sort.c
git status
```

После этого в файле появился второй комментарий `// Sorting in ascending order`, который не был сразу индексирован. Был выполнен коммит:

```powershell
git commit -m "Add first comment"
git status
git log --oneline
```

В коммит `fb517b6` попала только версия из индекса (первый комментарий). Второе изменение осталось в рабочей папке и отображалось в разделе `Changes not staged for commit`. Затем оно тоже было сохранено:

```powershell
git add sort.c
git commit -m "Add second comment"
git push
```

Создан коммит `8c77309`. Все коммиты были успешно отправлены в `origin/main`.

![Изменение файла, два коммита и push](screenshots/04.png)

*Рисунок 4 — Независимость рабочей папки и индекса.*

### 2.4. Работа с ветками (пункты 1–10 раздела «Ветки»)

```powershell
git branch mybranch
git branch
git switch mybranch
git status
Set-Content file1.txt "Molix13"
git add file1.txt
git commit -m "Add file1.txt"
git log --oneline --graph
git switch main
git log --oneline --graph
```

Создана ветка `mybranch`. Звёздочка в выводе `git branch` обозначает текущую ветку. После переключения `git status` сообщил `On branch mybranch`. В этой ветке создан файл `file1.txt` и коммит `18dd59b`. После возвращения в `main` новый коммит перестал отображаться в журнале текущей ветки, поскольку принадлежит отдельной линии истории.

![Создание mybranch и коммит file1.txt](screenshots/05.png)

*Рисунок 5 — Переключение между ветками и просмотр их истории.*

### 2.5. Независимые изменения и сравнение веток (пункты 11–15)

В ветке `main` был создан второй файл:

```powershell
Set-Content file2.txt "Second file"
git add file2.txt
git commit -m "Add file2.txt"
git log --oneline --graph --all
git switch mybranch
Get-ChildItem
git diff mybranch main
```

В `main` создан коммит `7be815f`. Граф показал расхождение веток после общего коммита `8c77309`: в `mybranch` находится `18dd59b`, а в `main` — `7be815f`.

После переключения в `mybranch` файл `file2.txt` отсутствует в рабочей папке, поскольку был создан только в `main`. Сравнение `git diff mybranch main` показало удаление `file1.txt` и добавление `file2.txt` при переходе от содержимого первой ветки ко второй.

![Граф веток, файлы и сравнение](screenshots/06.png)

*Рисунок 6 — Различия между main и mybranch.*

### 2.6. Отправка веток на GitHub (пункты 16–17)

Начальная версия README.md уже входила в историю обеих веток. Для публикации веток были выполнены команды:

```powershell
git push -u origin mybranch
git switch main
git push
git switch mybranch
```

Удалённая ветка `origin/mybranch` создана, а ветка `origin/main` обновлена. Вывод команд подтверждает публикацию обеих веток на GitHub.

![Публикация mybranch и main](screenshots/07.png)

*Рисунок 7 — Успешная отправка двух веток.*

## 3. Задание на оценку 4

### 3.1. Добавление main() и сравнение изменений (пункты 1–4)

В ветке `mybranch` файл `sort.c` был дополнен заголовком `#include <stdio.h>` и функцией:

```c
int main() {
    int a[] = {4, 2, 0};
    int n = sizeof(a) / sizeof(a[0]);

    sort(a, n);

    return 0;
}
```

```powershell
git diff
git diff --staged
```

`git diff` показал добавленные строки: подключение библиотеки и функцию `main()`. Знак `+` обозначает добавленную строку, `-` — удалённую. Вывод `git diff --staged` до индексации был пустым, так как изменений в индексе ещё не было.

![Изменения sort.c до индексации](screenshots/08.png)

*Рисунок 8 — Результат git diff после добавления main().*

![Продолжение просмотра git diff](screenshots/09.png)

*Рисунок 9 — Просмотр различий в терминальном постраничном режиме.*

### 3.2. Индексация и повторное изменение массива (пункты 5–12)

```powershell
git add sort.c
git diff
git diff --staged
```

После `git add sort.c` обычный `git diff` не показал изменений, потому что рабочая версия совпала с индексом. В то же время `git diff --staged` показал различия между индексом и последним коммитом.

![Сравнение до и после git add](screenshots/10.png)

*Рисунок 10 — Пустой вывод обычного git diff после индексации.*

Затем в Блокноте из массива было удалено число `0`, и строка приобрела вид:

```c
int a[] = {4, 2};
```

Новая правка не была индексирована. В результате `git diff` показал изменение массива с `{4, 2, 0}` на `{4, 2}`, а `git diff --staged` по-прежнему показывал добавление функции `main()` в ранее индексированной версии.

![Изменение массива после индексации](screenshots/11.png)

*Рисунок 11 — Сравнение рабочей версии файла с индексом.*

Команда `git status` показала `sort.c` одновременно в двух разделах: `Changes to be committed` и `Changes not staged for commit`. Это произошло потому, что Git хранил три состояния файла: последнюю зафиксированную версию, индексированную версию с тремя числами и рабочую версию с двумя числами.

### 3.3. Отмена индексации и коммит (пункты 13–16)

```powershell
git restore --staged sort.c
git status
git add sort.c
git commit -m "Add main function"
git log --oneline --graph
```

`git restore --staged sort.c` отменил индексацию, не изменив содержимое рабочего файла. После команды `git status` показывал только неиндексированные изменения. Затем была индексирована актуальная версия файла с массивом `{4, 2}` и создан коммит `eaa16e9`.

![Двойной статус файла, отмена индексации и новый коммит](screenshots/12.png)

*Рисунок 12 — Работа с областью Stage и снятие индексации.*

### 3.4. Восстановление рабочего файла (пункты 17–23)

В функцию `main()` была добавлена строка `printf("hello git\n");`. Команды `cat sort.c` и `git status` показали новое содержимое файла и неиндексированное изменение.

![Журнал и временное добавление printf](screenshots/13.png)

*Рисунок 13 — Содержимое файла до восстановления.*

```powershell
git restore sort.c
cat sort.c
git status
git push
```

Команда `git restore sort.c` восстановила рабочий файл из индекса. В результате строка `printf` исчезла, а `git status` сообщил, что рабочее дерево чистое. Коммит `eaa16e9` успешно отправлен в удалённую ветку `origin/mybranch`.

![Восстановленный файл и отправка ветки](screenshots/14.png)

*Рисунок 14 — Отмена незакоммиченного изменения и публикация ветки.*

## 4. Ветки и fast-forward merge

### 4.1. Подготовка greeting.txt (пункты 1–2)

После переключения в `main` был создан пустой файл `greeting.txt`:

```powershell
git switch main
New-Item greeting.txt -ItemType File
git add greeting.txt
git commit -m "Add file greeting.txt"
Set-Content greeting.txt "hello"
git add greeting.txt
git commit -m "Add content to greeting.txt"
```

Созданы два коммита: `31bde0d` (пустой файл) и `e1cb428` (добавление текста `hello`).

![Создание greeting.txt в main](screenshots/15.png)

*Рисунок 15 — Подготовка файла для эксперимента со слиянием.*

### 4.2. Создание ветки feature/uppercase (пункты 3–9)

```powershell
git branch feature/uppercase
git switch feature/uppercase
git status
Set-Content greeting.txt "HELLO"
git add greeting.txt
git commit -m "Convert greeting to uppercase"
git branch
git log --oneline --graph --all
```

После переключения `git status` показал ветку `feature/uppercase` и чистое рабочее дерево. В новой ветке содержимое файла было переведено в верхний регистр. Создан коммит `5616c0d`. Команда `git branch` отобразила три локальные ветки, а граф истории показал, что `feature/uppercase` находится на один коммит впереди `main`.

![Создание ветки и изменение greeting.txt](screenshots/16.png)

*Рисунок 16 — История трёх веток перед слиянием.*

### 4.3. Fast-forward merge (пункты 10–15)

```powershell
git switch main
cat greeting.txt
git diff main feature/uppercase
git merge feature/uppercase
cat greeting.txt
git branch -d feature/uppercase
```

До слияния `cat greeting.txt` вывела `hello`. Сравнение веток показало замену `hello` на `HELLO`. При выполнении `git merge feature/uppercase` Git вывел `Fast-forward`: указатель `main` был перемещён с `e1cb428` на `5616c0d` без создания отдельного коммита слияния. После объединения файл содержал `HELLO`, а ветка `feature/uppercase` была успешно удалена локально.

![Fast-forward merge и удаление ветки](screenshots/17.png)

*Рисунок 17 — Сравнение, объединение веток и результат.*

## 5. Объединение mybranch с main и отправка результата (пункты 16–19)

В главной ветке `main` было выполнено объединение с веткой `mybranch`. В отличие от fast-forward, в данном случае обе ветки содержали собственные коммиты, поэтому для их объединения был создан отдельный коммит слияния.

```powershell
git merge mybranch
git commit -m "Merge mybranch into main"
git log --oneline --graph --all
git push
```

Коммит слияния `c4a0a90` имеет сообщение `Merge mybranch into main`. В итоговом графе видно объединение двух линий истории: ветки `main` с коммитом `5616c0d` и ветки `mybranch` с коммитом `eaa16e9`. Изменения обеих веток вошли в главную ветку: добавлен `file1.txt`, а файл `sort.c` дополнен функцией `main()`.

Команда `git push` успешно обновила удалённую ветку `main` с `5616c0d` до `c4a0a90`.

![Итоговое слияние, граф истории и успешная отправка](screenshots/18.png)

*Рисунок 18 — Коммит слияния, итоговый граф веток и публикация результата на GitHub.*

## 6. Вывод

В ходе работы изучены основные команды Git: создание и индексация файлов, фиксация изменений, просмотр истории, сравнение версий, переключение между ветками и восстановление файлов. На практике продемонстрирована разница между рабочей папкой, индексом и последним коммитом. Выполнено объединение веток методом fast-forward и с созданием отдельного коммита слияния. Обе основные ветки опубликованы на GitHub, а итоговый коммит слияния успешно отправлен в `main`.

Практическая часть задания на оценку 4 завершена. Результаты оформлены в настоящем файле README.md с иллюстрациями выполненных действий.
