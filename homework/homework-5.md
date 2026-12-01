# Домашнее задание 5.

Ниже приведены пары задач, похожие между собой. Первая всегда с решением, вторую вы должны решить самостоятельно аналогичным способом.



## Задание 1. Проход по строке как по массиву. 

### 1. Пример задачи и решения:

**Условие**: Напишите функцию `int count_char(const char *str, char c)`, которая возвращает количество вхождений символа `c` в строке `str`. Проверьте работу функции.


**Решение**:
```c
#include <stdio.h>
#include <string.h>

int count_char(const char *str, char c) {
    int count = 0;
    int len = strlen(str);
    for (int i = 0; i < len; i++) {
        if (str[i] == c) {
            count++;
        }
    }
    return count;
}

int main() {
    char text[12] = "Hello world";
    printf("Count of '%c': %d \n", 'l', count_char(text, 'l'));

    return 0;
}
```

### 2. Решите задачу:
**Условие**: Напишите функцию `count_digits`, которая принимает строку и возвращает количество цифр ('0'-'9') в ней. Проверьте работу функции.

*Подсказка: в таблице ASCII символы '0'-'9' стоят подряд и имеют коды с 48 по 57, соответственно, к ним применимы операторы сравнения.*


## Задание 2. Арифметика указателей. 

### 1. Пример задачи и решения:

**Условие**: Решите задачу из задания 1.1, но с использованием арифметики указателей. Проверьте работу функции.


**Решение**:
```c
#include <stdio.h>
#include <string.h>

int count_char(const char *str, char c) {
    int count = 0;
    const char *p = str;
    while (*p != '\0') {
        if (*p == c) {
            count++;
        }
        p++;
    }
    return count;
}

int main() {
    char text[12] = "Hello world";
    printf("Count of '%c': %d \n", 'l', count_char(text, 'l'));

    return 0;
}
```

### 2. Решите задачу:
**Условие**: Решите задачу из задания 1.2, но с использованием арифметики указателей. Проверьте работу функции.


## Задание 3. Использование функций из библиотеки `ctype.h`. 

### 1. Пример задачи и решения:

**Условие**: Напишите функцию `to_upper_copy(const char *src, char *dst)`, которая принимает исходную строку `src` и строку для записи результата `dst`, и копирует в `dst` исходную строку, но со всеми строчными буквами, заменёнными на заглавные. Остальные символы не меняются. Проверьте работу функции.


**Решение**:
```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

void to_upper_copy(const char *src, char *dst) {
    size_t len = strlen(src);
    for (size_t i = 0; i < len; i++) {
        if (islower(src[i])) {
            dst[i] = (char)toupper(src[i]);
        } else {
            dst[i] = src[i];
        }
    }
    dst[len] = '\0';
}

int main() {
    char str[256];
    char result[256];

    printf("Enter a string: ");
    gets_s(str);

    to_upper_copy(str, result);
    printf("Result: %s\n", result);
    return 0;
}
```

### 2. Решите задачу:
**Условие**: Напишите функцию `get_alpha_and_numbers(const char *src, char *dst)`, которая принимает исходную строку `src` и строку для записи результата `dst`, и переписывает в `dst` только буквы и цифры из исходной строки. Проверьте работу функции.


## Задание 4. Использование функций из библиотеки `string.h`. 

### 1. Пример задачи и решения:

**Условие**: Напишите функцию `join_words`, которая принимает:
- двумерный массив символов `words` (массив строк),
- количество строк `n`,
- буфер `out`, куда нужно записать все слова, склеенные через пробел.

Для решения используйте функцию `strcat` из библиотеки `"string.h"`. 
Проверьте работу функции.


**Решение**:
```c
#include <stdio.h>
#include <string.h>

#define MAX_WORDS 10
#define MAX_WORD  64
#define MAX_OUT   1024

void join_words(char words[][MAX_WORD], int n, char *out) {
    out[0] = '\0';
    for (int i = 0; i < n; i++) {
        strcat(out, words[i]);
        strcat(out, " ");
    }
    out[strlen(out) - 1] = '\0';
}

int main() {
    char words[MAX_WORDS][MAX_WORD];
    char out[MAX_OUT];
    int n;

    printf("Enter number of words: ");
    scanf("%d", &n);
  
    for (int i = 0; i < n; i++) {
        printf("Word %d: ", i + 1);
        gets_s(words[i]);
    }

    join_words(words, n, out);
    printf("Result: %s\n", out);

    return 0;
}
```

### 2. Решите задачу:
**Условие**: Напишите функцию `join_filtered`, которая принимает:

- двумерный массив символов `words` (массив строк),
- количество строк `n`,
- строку-фильтр `skip` (слово, которое нужно пропускать),
- буфер `out`.

Функция должна склеить через пробел все слова, кроме тех, что совпадают со строкой `skip` (сравнение через `strcmp`). Проверьте работу функции.


## Задание 5. Использование функций из библиотеки `string.h` ч.2.

### 1. Пример задачи и решения:

**Условие**: Напишите функцию `count_char_strchr`, которая принимает строку и символ и возвращает количество вхождений этого символа в строку. Внутри функции нужно использовать `strchr` для поиска очередного вхождения. Проверьте работу функции.


**Решение**:
```c
#include <stdio.h>
#include <string.h>

int count_char_strchr(const char *str, char target) {
    int count = 0;
    const char *p = str;
    while ((p = strchr(p, target)) != NULL) {
        count++;
        p++;
    }
    return count;
}

int main() {
    char str[256];
    char c;

    printf("Enter a string: ");
    gets_s(str);

    printf("Enter a character: ");
    scanf(" %c", &c);

    int count = count_char_strchr(str, c);
    printf("Occurrences: %d\n", count);

    return 0;
}
```

### 2. Решите задачу:
**Условие**: Напишите функцию `int count_substr_strstr(const char *str, const char* sub)`, которая принимает строку `str` и подстроку `sub`, и возвращает количество ***неперекрывающихся*** вхождений `sub` в `str`. Внутри функции нужно использовать `strstr` для поиска очередного вхождения. Проверьте работу функции.
