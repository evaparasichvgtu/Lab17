# Домашнее задание к Лабораторной работе №17

## Условия заданий

### Задание 1

Реализовать функции сортировки массива целых чисел:

- пузырьковая сортировка;
- шейкерная сортировка;
- сортировка простым выбором;
- сортировка вставками.

### Задание 2

Разработать программу для оценки эффективности алгоритмов сортировки. Реализовать формирование и вывод массива, ввод его размера и измерение времени выполнения сортировок с помощью функции `clock()`.

### Задание 3. Вариант 1

Провести вычислительный эксперимент по сравнению простых сортировок для массивов размером 100, 1000 и 10000 элементов.

## Блок-схемы

### Пузырьковая сортировка

<img width="659" height="531" alt="image" src="https://github.com/user-attachments/assets/4c21c7db-bf8a-4bc9-9bf9-93bc1cfaac5a" />


### Шейкерная сортировка

<img width="621" height="651" alt="image" src="https://github.com/user-attachments/assets/2535e407-363b-4367-9e57-f76ade511540" />


### Сортировка коктейльная

<img width="337" height="722" alt="image" src="https://github.com/user-attachments/assets/a24b9c68-d168-4602-b5bb-2ce0b70fac14" />

# Код

## Код программы

```c
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <stdlib.h>
#include <locale.h>
#include <time.h>
#include <string.h>

void sort_bubble(int* ptrarr, int n);
void sort_kokteil(int* ptrarr, int n);
void sort_select(int* ptrarr, int n);
void sort_insert(int* ptrarr, int n);
int* full_array(int* a, int n);
int put_array(int* a, int n);
void swap(int* a, int* b);
void shuffle(int* a, int n);
void generate(int* a, int n, int type);
int task_2(void);
int experiment(void);
typedef void (*Sort)(int*, int);

int main(void)
{
    setlocale(LC_ALL, "Rus");
    setlocale(LC_NUMERIC, "C");
    srand(17);
    // return task_2();
    return experiment();
}

void swap(int* a, int* b)
{
    int x = *a;
    *a = *b;
    *b = x;
}

void sort_bubble(int* a, int n)
{
    for (int i = n - 1; i > 0; i--)
        for (int j = 0; j < i; j++)
            if (a[j] > a[j + 1])
                swap(&a[j], &a[j + 1]);
}

void sort_kokteil(int* a, int n)
{
    int left = 0, right = n - 1, flag;
    while (left < right)
    {
        flag = 0;
        for (int j = left; j < right; j++)
            if (a[j] > a[j + 1])
            {
                swap(&a[j], &a[j + 1]);
                flag = 1;
            }
        if (!flag)
            break;
        right--;
        flag = 0;
        for (int j = right; j > left; j--)
            if (a[j - 1] > a[j])
            {
                swap(&a[j - 1], &a[j]);
                flag = 1;
            }
        if (!flag)
            break;
        left++;
    }
}

void sort_select(int* a, int n)
{
    for (int i = 0; i < n - 1; i++)
    {
        int min = i;
        for (int j = i + 1; j < n; j++)
            if (a[j] < a[min])
                min = j;
        if (min != i)
            swap(&a[i], &a[min]);
    }
}

void sort_insert(int* a, int n)
{
    for (int i = 1; i < n; i++)
    {
        int x = a[i], j = i - 1;
        while (j >= 0 && a[j] > x)
        {
            a[j + 1] = a[j];
            j--;
        }
        a[j + 1] = x;
    }
}

void shuffle(int* a, int n)
{
    for (int i = n - 1; i > 0; i--)
        swap(&a[i], &a[rand() % (i + 1)]);
}

int* full_array(int* a, int n)
{
    for (int i = 0; i < n; i++)
        a[i] = i;
    shuffle(a, n);
    return a;
}

int put_array(int* a, int n)
{
    for (int i = 0; i < n; i++)
        printf("%d ", a[i]);
    printf("\n");
    return 0;
}

void generate(int* a, int n, int type)
{
    for (int i = 0; i < n; i++)
        a[i] = i;
    if (type == 0)
        full_array(a, n);
    else if (type == 1)
    {
        int* pos = malloc(n * sizeof(int));
        if (pos == NULL)
            exit(EXIT_FAILURE);
        full_array(pos, n);
        for (int i = 0; i < n / 4 - 1; i++)
            swap(&a[pos[i]], &a[pos[i + 1]]);
        free(pos);
    }
    else if (type == 2)
        for (int i = 0; i < n; i++)
            a[i] = n - 1 - i;
    else
        for (int i = 0; i < n; i += 6)
            shuffle(a + i, n - i < 6 ? n - i : 6);
}

int task_2(void)
{
    int n;
    puts("введите размер массива (например, 100):");
    if (scanf("%d", &n) != 1 || n <= 0)
        return -1;

    int* a = malloc(n * sizeof(int));
    int* b = malloc(n * sizeof(int));

    if (a == NULL || b == NULL)
    {
        free(a);
        free(b);
        return -1;
    }

    Sort sorts[] = { sort_select, sort_bubble, sort_kokteil, sort_insert };
    const char* names[] = { "выбором", "пузырьковая", "коктейльная", "вставками" };

    full_array(a, n);
    puts("исходный массив:");
    put_array(a, n);

    for (int i = 0; i < 4; i++)
    {
        memcpy(b, a, n * sizeof(int));
        clock_t t = clock();
        sorts[i](b, n);
        double time = (clock() - t) * 1.0 / CLOCKS_PER_SEC;
        printf("\nсортировка %s: %.9f с\n", names[i], time);
        put_array(b, n);
    }

    free(a);
    free(b);
    return 0;
}

int experiment(void)
{
    int sizes[] = { 100, 1000, 10000 };
    Sort sorts[] = { sort_select, sort_bubble, sort_kokteil, sort_insert };
    const char* names[] = { "select", "bubble", "kokteil", "insert" };
    const char* types[] = { "random", "partial", "reverse", "nearly" };

    FILE* file = fopen("results.csv", "w");
    if (file == NULL)
        return -1;

    fprintf(file, "algorithm;size;type;seconds;relative\n");

    for (int s = 0; s < 3; s++)
    {
        int n = sizes[s], runs = n == 10000 ? 10 : 50;
        size_t bytes = (size_t)n * runs * sizeof(int);
        int* original = malloc(bytes);
        int* work = malloc(bytes);

        if (original == NULL || work == NULL)
        {
            free(original);
            free(work);
            fclose(file);
            return -1;
        }

        for (int type = 0; type < 4; type++)
        {
            double times[4], min;

            for (int r = 0; r < runs; r++)
                generate(original + r * n, n, type);

            for (int k = 0; k < 4; k++)
            {
                memcpy(work, original, bytes);
                clock_t t = clock();

                for (int r = 0; r < runs; r++)
                    sorts[k](work + r * n, n);

                times[k] = (clock() - t) * 1.0 / CLOCKS_PER_SEC / runs;

                for (int r = 0; r < runs; r++)
                    for (int j = 0; j < n; j++)
                        if (work[r * n + j] != j)
                        {
                            puts("error");
                            free(original);
                            free(work);
                            fclose(file);
                            return -1;
                        }
            }

            min = times[0];
            for (int k = 1; k < 4; k++)
                if (times[k] < min)
                    min = times[k];

            for (int k = 0; k < 4; k++)
            {
                double relative = min > 0 ? times[k] / min : 0;
                printf("%s %5d %7s %.9f %.2f\n",
                    names[k], n, types[type], times[k], relative);
                fprintf(file, "%s;%d;%s;%.9f;%.2f\n",
                    names[k], n, types[type], times[k], relative);
            }
        }

        free(original);
        free(work);
    }

    fclose(file);
    return 0;
}
```

### Сортировка вставками

<img width="690" height="808" alt="image" src="https://github.com/user-attachments/assets/a2b8f818-ac96-41e0-af3f-abc8383d3ff3" />

