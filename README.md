# Лабораторная работа N12
## Домашнее задание
Напишите программу, которая вычисляет размер основных типов данных в байтах:
1) char
2) short int
3) unsigned short int
4) int
5) unsigned char
6) wchar_t
7) long long int
8) size_t
9) float
10) double
11) signed int
### Алгоритм и блок-схема
### Алгоритм
1. Начало
2. Ввод данных
3. Составления условия и программы
4. Конец
### Блок-схема
![diagram](lab12_block.png)
## Реализация программы
```c #define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <locale.h>

int task1(void);
int task2(void);
int task3(void);
int task4(void);
int task5(void);
int task6(void);

int main(void) {
    setlocale(LC_CTYPE, "RUS");
    task1();
    task2();
    task3();
    task4();
    task5();
    // task6(); // вызов task6 добавьте сами, если нужно
    return 0;
}

int task1(void) {
    int* pi, i = 5;
    float* pf, f = 2.1f;
    printf("%zu\n", sizeof(pi));   // %zu — правильный формат для size_t (sizeof)
    printf("%zu\n\n", sizeof(pf));
    (void)i; (void)f;              // чтобы компилятор не ругался на неиспользуемые переменные
    return 0;
}

int task2(void) {
    float PI = 3.14159f, * p1, * p2;
    p1 = p2 = &PI;
    printf("По адресу p1=%p хранится *p1=%g\n", (void*)p1, *p1);
    printf("По адресу p2=%p хранится *p2=%g\n\n", (void*)p2, *p2);
    return 0;
}

int task3(void) {
    int* pa, x = 5;
    pa = &x;
    printf("По адресу %p хранится *ptr=%d\n", (void*)pa, *pa);
    pa++; // сдвиг на sizeof(int) — выходим за пределы объекта x
    printf("По адресу %p хранится *ptr=%d (неопределенное поведение!)\n", (void*)pa, *pa);
    pa--; // сдвиг обратно
    printf("По адресу %p хранится *ptr=%d\n\n", (void*)pa, *pa);
    return 0;
}

int task4(void) {
    float array[10] = { 1.1f, 2.2f, 3.3f, 4.4f, 5.5f, 6.6f, 7.7f, 8.8f, 9.9f, 10.10f };
    float* ptr_a;
    ptr_a = array;
    printf("адрес начала массива: %p\n", (void*)ptr_a);
    for (int i = 0; i < 10; i++) {
        printf("адрес элемента: %p, значение: %g\n", (void*)(ptr_a + i), *(ptr_a + i));
    }
    printf("\n");
    for (int i = 9; i >= 0; i--) {
        printf("адрес элемента: %p, значение: %g\n", (void*)(ptr_a + i), *(ptr_a + i));
    }
    printf("\n");
    return 0;
}

int task5(void) {
    int x = 0x12345678;
    int* prt;
    unsigned char* a;
    prt = &x;
    a = (unsigned char*)prt;
    for (int i = sizeof(x) - 1; i >= 0; i--) {
        printf("%x\n", (unsigned int)*(a + i));  // приведение типа для %x
    }
    return 0;
}

int task6(void) {
    setlocale(LC_CTYPE, "RUS");
    int a[2];
    long size = (long)((char*)&a[1] - (char*)&a[0]);
    printf("Размер int: %ld байт\n", size);
    return 0;
}
