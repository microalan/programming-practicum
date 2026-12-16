# Задание 1. Поиск ошибок


Найдите ошибки в коде.


### Задание 1.1
```c
int n = 10;
char str[n];
```

<details>
<summary>Ответ</summary>

`n` не является константной - нельзя создать статический массив.
</details>


### Задание 1.2
```c
char str[5] = "Hello";
```

<details>
<summary>Ответ</summary>

Длина строки должна быть 6, т.к. в конце строки должен быть нулевой символ `\0`.
</details>


### Задание 1.3
```c
const char str[12] = "Hello world";
str[0] = 'h';
```

<details>
<summary>Ответ</summary>

`str` объявлен как `const char[12]`, поэтому элементы массива нельзя изменять.
</details>


### Задание 1.4
```c
char str[6] = "Hello";
if (str == "Hello") 
    printf("equal");
```

<details>
<summary>Ответ</summary>

Сравнение указателей, а не содержимого. Для лексикографического сравнения строк нужно использовать `strcmp(str, "Hello") == 0`.
</details>


### Задание 1.5
```c
char str[6];
printf("%s", str);
```

<details>
<summary>Ответ</summary>

Массив `str` не инициализирован, поэтому `printf("%s", str)` читает неопределённое содержимое (мусор).
</details>


### Задание 1.6
```c
char str[10] = "Hello";
int n = strlen();
printf("Size: %d", n);
```

<details>
<summary>Ответ</summary>

Вызов `strlen()` без аргумента - функция требует указатель на строку `const char*`, а передано ничего. 
Правильно: `int n = strlen(str);`
</details>


### Задание 1.7
```c
char str[10] = "Hello";
char* p = str;
while(p != '\0'){
    printf("%c", *p);
}
```

<details>
<summary>Ответ</summary>

1. Неверное условие цикла: `p != 0` вместо `*p != '\0'` (указатель на разыменован).
2. Нет инкремента указателя `p++` - вечный цикл.

</details>


### Задание 1.8
```c
char str[10] = "Hello";
char* p = str;
while(*p != '\0'){
    printf("%c", *p);
    p+=2;
}
```

<details>
<summary>Ответ</summary>

Из-за размера шага 2 (`p+=2`) указатель "перешагнёт" нулевой символ и может выйти за границы массива.
</details>


### Задание 1.9
```c
char str1[10], str2[10];
strcpy(str1, str2);
```

<details>
<summary>Ответ</summary>

`str2` не инициализирован - `strcpy(str1, str2)` читает неопределённое содержимое (мусор) из `str2` в поисках `\0`.
</details>


### Задание 1.10
```c
char str[10];
for(int i = 0; i < 5; i++){
    scanf("%c", &str[i]);
}
strcat(str, "end");
```

<details>
<summary>Ответ</summary>

Массив `str` не является корректной C-строкой, поскольку не оканчивается на `\0`. `strcat` для добавления в конец сначала ищет нулевой символ.
</details>
