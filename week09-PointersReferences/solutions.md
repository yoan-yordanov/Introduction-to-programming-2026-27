# Седмица 9 - Указатели и референции

# Седмица 9 - Указатели и референции

## Задача 1 - Размяна на две числа

```cpp
#include <iostream>

void swapPointers(int* a, int* b) {
    if (a == nullptr || b == nullptr) {
        return;
    }
    int temp = *a;
    *a = *b;
    *b = temp;
}

void swapReferences(int& a, int& b) {
    int temp = a;
    a = b;
    b = temp;
}

int main() {
    int x = 10;
    int y = 20;

    swapPointers(&x, &y);
    std::cout << "After swapPointers: x = " << x << ", y = " << y << '\n';

    swapReferences(x, y);
    std::cout << "After swapReferences: x = " << x << ", y = " << y << '\n';

    return 0;
}
```

- При `swapPointers` подаваме адресите на променливите (`&x`, `&y`), а чрез `*` променяме стойностите на съответните адреси. Проверката за `nullptr` предпазва от дерефериране на нулев указател.
- При `swapReferences` параметрите са псевдоними на оригиналните променливи, затова промяната директно се отразява в `main`.

## Задача 2 - Търсене на елемент и индекс

```cpp
#include <iostream>

const int* findElement(const int* arr, unsigned size, int el) {
    for (unsigned i = 0; i < size; ++i) {
        if (*(arr + i) == el) {
            return arr + i;
        }
    }
    return nullptr;
}

int main() {
    const unsigned ARR_SIZE = 5;
    int arr[ARR_SIZE] = { 14, 27, 35, 42, 59 };
    int target = 42;

    const int* found = findElement(arr, ARR_SIZE, target);

    if (found != nullptr) {
        unsigned index = found - arr;
        std::cout << "Found: " << *found << " at index " << index << '\n';
    } else {
        std::cout << "Not found\n";
    }

    return 0;
}
```

- `arr + i` е адресът на `i`-тия елемент, а връщането на `nullptr` сигнализира, че елементът не е открит.
- Изваждането `found - arr` връща броя елементи между началото на масива и намерения адрес, което съответства на индекса.

## Задача 3 - Насочване на указател към масива с по-голяма сума

```cpp
#include <iostream>

int sumArray(const int* arr, unsigned size) {
    int sum = 0;
    for (unsigned i = 0; i < size; ++i) {
        sum += *(arr + i);
    }
    return sum;
}

void pointToLargerSum(int* arr1, unsigned size1, int* arr2, unsigned size2, int*& ptr) {
    if (sumArray(arr1, size1) >= sumArray(arr2, size2)) {
        ptr = arr1;
    } else {
        ptr = arr2;
    }
}

int main() {
    const unsigned ARR_SIZE_1 = 4;
    int arr1[ARR_SIZE_1] = { 1, 2, 3, 4 };

    const unsigned ARR_SIZE_2 = 3;
    int arr2[ARR_SIZE_2] = { 10, 20, 5 };

    int* ptr = nullptr;
    pointToLargerSum(arr1, ARR_SIZE_1, arr2, ARR_SIZE_2, ptr);

    std::cout << "First element of larger-sum array: " << *ptr << '\n';
    return 0;
}
```

- `int*& ptr` е референция към указател – така промяната на адреса в `ptr` се запазва в `main`.

## Задача 4 - Обръщане на масив на място без `[]`

```cpp
#include <iostream>

void reverseArray(int* arr, unsigned size) {
    if (size <= 1) {
        return;
    }

    int* left = arr;
    int* right = arr + size - 1;

    while (left < right) {
        int temp = *left;
        *left = *right;
        *right = temp;

        ++left;
        --right;
    }
}

int main() {
    const unsigned ARR_SIZE = 5;
    int arr[ARR_SIZE] = { 1, 2, 3, 4, 5 };

    reverseArray(arr, ARR_SIZE);

    std::cout << "Reversed: ";
    for (unsigned i = 0; i < ARR_SIZE; ++i) {
        std::cout << *(arr + i) << ' ';
    }
    std::cout << '\n';

    return 0;
}
```

- Сравнението `left < right` спира обръщането, когато двата указателя се срещнат или разминат.

## Задача 5 - Намиране на най-малък и най-голям елемент

```cpp
#include <iostream>

void findMinMax(const int* arr, unsigned size, int* minVal, int* maxVal) {
    if (minVal == nullptr || maxVal == nullptr) {
        return;
    }

    *minVal = *arr;
    *maxVal = *arr;

    for (unsigned i = 1; i < size; ++i) {
        int current = *(arr + i);
        if (current < *minVal) {
            *minVal = current;
        }
        if (current > *maxVal) {
            *maxVal = current;
        }
    }
}

int main() {
    const unsigned ARR_SIZE = 6;
    int arr[ARR_SIZE] = { 12, -4, 27, 0, 19, -9 };

    int minVal = 0;
    int maxVal = 0;
    findMinMax(arr, ARR_SIZE, &minVal, &maxVal);

    std::cout << "Min: " << minVal << ", Max: " << maxVal << '\n';
    return 0;
}
```

- Чрез `*minVal` и `*maxVal` записваме двата резултата директно в променливите от `main`.

## Задача 6 - Сума на елементите между два указателя

```cpp
#include <iostream>

int sumBetween(const int* start, const int* end) {
    if (start == nullptr || end == nullptr) {
        return 0;
    }

    if (start > end) {
        const int* temp = start;
        start = end;
        end = temp;
    }

    int sum = 0;
    for (const int* current = start; current <= end; ++current) {
        sum += *current;
    }

    return sum;
}

int main() {
    const unsigned ARR_SIZE = 10;
    int data[ARR_SIZE] = { 5, 12, 7, 3, 19, 21, 8, 4, 15, 10 };

    int sum = sumBetween(&data[2], &data[6]);
    std::cout << "Sum: " << sum << '\n';

    return 0;
}
```

- Условието `current <= end` включва и крайния елемент, към който сочи `end`, а размяната при `start > end` гарантира валиден обход.

## Задача 7 - Ограничаване на стойност в интервал

```cpp
#include <iostream>

void clampValue(int& value, int minAllowed, int maxAllowed) {
    if (minAllowed > maxAllowed) {
        return;
    }

    if (value < minAllowed) {
        value = minAllowed;
    } else if (value > maxAllowed) {
        value = maxAllowed;
    }
}

int main() {
    int val1 = -5;
    clampValue(val1, 0, 100);
    std::cout << "Clamped 1: " << val1 << '\n';

    int val2 = 150;
    clampValue(val2, 0, 100);
    std::cout << "Clamped 2: " << val2 << '\n';

    int val3 = 42;
    clampValue(val3, 0, 100);
    std::cout << "Clamped 3: " << val3 << '\n';

    return 0;
}
```

- Тъй като `value` е подадена по референция (`int&`), промяната се вижда директно в `main`.

## Задача 8 - Броене на четни и нечетни числа

```cpp
#include <iostream>

void countEvenOdd(const int* arr, unsigned size, int* evenCount, int* oddCount) {
    if (evenCount == nullptr || oddCount == nullptr) {
        return;
    }

    *evenCount = 0;
    *oddCount = 0;

    for (unsigned i = 0; i < size; ++i) {
        if (*(arr + i) % 2 == 0) {
            ++(*evenCount);
        } else {
            ++(*oddCount);
        }
    }
}

int main() {
    const unsigned ARR_SIZE = 7;
    int arr[ARR_SIZE] = { 2, 7, 4, 9, 12, 15, 0 };

    int evenCount = 0;
    int oddCount = 0;
    countEvenOdd(arr, ARR_SIZE, &evenCount, &oddCount);

    std::cout << "Even: " << evenCount << ", Odd: " << oddCount << '\n';
    return 0;
}
```

- `++(*evenCount)` инкрементира стойността на адрес `evenCount` (скобите са нужни, защото `++` има по-висок приоритет от `*`).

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








