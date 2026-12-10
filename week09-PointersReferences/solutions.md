# Седмица 9 - Указатели и референции

## Задача 9 - Зигзагообразна редица

```c++
#include <iostream>

// a0 >= a1 <= a2 >= a3 <= a4 >= a5 <= ...
bool isZigZag(const int* arr, unsigned size) {
    for (unsigned i = 0; i < size - 1; ++i) {
        if (i % 2 == 0 && *(arr + i) < *(arr + i + 1)) {
            return false;
        }
        if (i % 2 == 1 && *(arr + i) > *(arr + i + 1)) {
            return false;
        }
    }
    return true;
}

int main() {
    const unsigned ARR_SIZE = 7;
    int arr[ARR_SIZE] = { 5, 2, 7, 7, 9, 4, 6 };
    std::cout << "zigzag: " << (isZigZag(arr, ARR_SIZE) ? "true" : "false") << '\n';
    return 0;
}
```

- с `const int* arr` указваме, че елементите на масива не могат да се променят в рамките на тази функция

- ако `for (unsigned i = 0; i < size; ++i)`, тогава при последната итерация на цикъла `i = size - 1`. Тогава `arr + i + 1` = `arr + size - 1 + 1` = `arr + size`. Съответно се опитваме чрез този адрес да достъпим елемент извън рамките на масива, което ще доведе до неочаквано поведение.

## Задача 10 - Указател към указател

```c++
#include <iostream>

void updateValue(int** dptr, int newValue) {
    if (dptr == nullptr) {
        return;
    }
    int* ptr = *dptr;

    if (ptr == nullptr) {
        return;
    }
    *ptr = newValue;
}

void updateValueShort(int** dptr, int newValue) {
    if (dptr && *dptr) { // dptr != nullptr && *dptr != nullptr
        **dptr = newValue;
    }
}

int main() {
    int num = 10;
    int* ptr = &num;
    int** dptr = &ptr;

    std::cout << "old data: " << **dptr << '\n';
    updateValue(dptr, 20);
    std::cout << "new data: " << **dptr << '\n';
    return 0;
}
```

- Преди да дереференцираме указател, трябва да сме сигурни, че той не е нулевият.

## Задача 11 - Прехвърляне на елементи

```c++
#include <iostream>

unsigned removeElement(const int* arr, const unsigned size, int* res, const int el) {
    unsigned index = 0;
    for (unsigned i = 0; i < size; ++i) {
        if (*(arr + i) != el) {
            *(res + index) = *(arr + i);
            ++index;
        }
    }
    return index;
}

void printArray(const int* arr, const unsigned size) {
    for (unsigned i = 0; i < size; ++i) {
        std::cout << *(arr + i) << ' ';
    }
    std::cout << '\n';
}

int main() {
    const unsigned ARR_SIZE = 10;
    int arr[ARR_SIZE] = { 1, 2, 3, 4, 4, 5, 6, 4, 8, 8 };
    int res[ARR_SIZE];

    unsigned numCopiedElements = removeElement(arr, ARR_SIZE, res, 4);
    printArray(res, numCopiedElements);
    return 0;
}
```

## Задача 12 - Масив от указатели

```c++
#include <iostream>

bool containElement(int* ptrs[], int size, int lengths[], int el) {
    for (unsigned i = 0; i < size; ++i) {
        bool isElemOfCurrArray = false;

        for (unsigned j = 0; j < lengths[i]; ++j) {
            if (*(ptrs[i] + j) == el) {
                isElemOfCurrArray = true;
                break;
            }
        }

        if (!isElemOfCurrArray) {
            return false;
        }
    }
    return true;
}

int main() {
    int arr1[3] = { 1, 2, 3 };
    int arr2[4] = { 4, 5, 6, 2 };
    int arr3[2] = { 1, 2 };

    int* ptrs[3] = { arr1, arr2, arr3 }; // { &arr1[0], &arr2[0], &arr3[0] }

    int lengths[3] = { 3, 4, 2 };

    std::cout << (containElement(ptrs, 3, lengths, 2) ? "true" : "false") << '\n';
    return 0;
}
```

- Да припомним: `ptrs[i][j] = (ptrs[i])[j] = (*(ptrs + i))[j] = *(*(ptrs + i) + j)`
- В кода е използвано: `*(ptrs[i] + j)`. <br>`ptrs[i]` е елементът на позиция `i` в масива от указатели `ptrs`. <br>Всеки `ptrs[i]` е указател към първия елемент на масив от цели числа. <br>Съответно `ptrs[i] + j` е адресът на `j`-тият елемент в `i`-тият масив. <br>С оператора `*(ptrs[i] + j)` достъпваме елемента - цяло число.

## Задача 13 - Бутни елементите надясно

```c++
void shiftRight(int* arr, int size) {
    int last = *(arr + size - 1);
    for (int i = size - 1; i >= 1; --i) {
        *(arr + i) = *(arr + i - 1);
    }
    *arr = last;
}
```

- ако не запазим стойността на последния елемент в отделна променлива, след преместването на всички елементи надясно ще загубим тази стойност
- следната модификация на масива решава ли задачата?

    ```c++
    for (int i = 1; i < size; ++i) {
        *(arr + i) = *(arr + i - 1);
    }
    ```








