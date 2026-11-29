# Седмица 8 - Многомерни масиви

## Задача 1 - Въвеждане и извеждане на двумерен масив

```c++
#include <iostream>

int main() {
    const unsigned MAX_SIZE = 100;
    int matrix[MAX_SIZE][MAX_SIZE];

    unsigned numRows, numCols;
    do { // валидиране на входни данни
        std::cout << "Enter number of rows and columns < 100: ";
        std::cin >> numRows >> numCols;
    } while (numRows > MAX_SIZE || numCols > MAX_SIZE);

    std::cout << "Enter elements:\n";
    for (unsigned i = 0; i < numRows; ++i) {
        for (unsigned j = 0; j < numCols; ++j) {
            std::cin >> matrix[i][j]; 
        }
    }
    std::cout << "Matrix:\n";
    for (unsigned i = 0; i < numRows; ++i) {
        for (unsigned j = 0; j < numCols; ++j) {
            std::cout << matrix[i][j] << ' '; 
        }
        std::cout << '\n';
    }
}
```

## Задача 2 - Най-малък елемент

```c++
int getMinElement(int matrix[][MAX_SIZE], unsigned numRows, unsigned numCols) {
    int min = matrix[0][0];
    for (unsigned i = 0; i < numRows; ++i) {
        for (unsigned j = 0; j < numCols; ++j) {
            if (matrix[i][j] < min) {
                min = matrix[i][j];
            }
        }
    }
    return min;
}
```

Предполагаме, че размерите на двумерния масив са положителни цели числа и съответно има поне един елемент.

### Задача 3 - Сбор на матрици

```c++
#include <iostream>

constexpr unsigned MAX_SIZE = 100; // разликата между const и constexpr -> week07-Arrays

void sumMatrices(const int m1[][MAX_SIZE], const int m2[][MAX_SIZE], unsigned numRows, unsigned numCols) {
    for (unsigned i = 0; i < numRows; ++i) {
        for (unsigned j = 0; j < numCols; ++j) {
            std::cout << m1[i][j] + m2[i][j] << ' ';
        }
        std::cout << '\n';
    }
}

int main() {
    int m1[][MAX_SIZE] = { { 1, 2, 3 }, { 4, 5, 6 } };
    int m2[][MAX_SIZE] = { { -1, -2, -3 }, { 4, 5, 6 } };
    sumMatrices(m1, m2, 2, 3);
    return 0;
}
```

С ключовата дума `const` задаваме ограничение елементите на двумерния масив да не се променят в рамките на функцията.

### Задача 4 - Транспониране на матрица

```c++
const unsigned MAX_SIZE = 100;

void transposeSquareMatrix(int matrix[][MAX_SIZE], unsigned N) {
    for (int i = 0; i < N; ++i) {
        for (int j = i + 1; j < N; ++j) {
            int temp = matrix[i][j];
            matrix[i][j] = matrix[j][i];
            matrix[j][i] = temp;
        }
    }
}
```

За квадратната матрица: Обхождаме само елементите над главния диагонал и ги разменяме със съответните под главния диагонал.

```c++
void transposeAnyMatrix(const int matrix[][MAX_SIZE], unsigned numRows, unsigned numCols) {
    int transposed[MAX_SIZE][MAX_SIZE];
    for (unsigned j = 0; j < numCols; ++j) {
        for (unsigned i = 0; i < numRows; ++i) {
            transposed[j][i] = matrix[i][j];
        }
    }
    for (unsigned j = 0; j < numCols; ++j) {
        for (unsigned i = 0; i < numRows; ++i) {
            std::cout << transposed[j][i] << ' ';
        }
        std::cout << '\n';
    }
}
```

Ако искаме да принтираме в извикващата функция, трябва да подадем `transposed` като параметър във функцията. Трябва ли да подадем неговите размери?

## Задача 5 - Умножение на матрици

```c++
#include <iostream>

const unsigned numRowsA = 2;
const unsigned numColsA = 3;
const unsigned numRowsB = 3;
const unsigned numColsB = 2;

void multiplication(const int A[numRowsA][numColsA], const int B[numRowsB][numColsB], int C[numRowsA][numColsB]) {
    for (unsigned i = 0; i < numRowsA; ++i) {
        for (unsigned j = 0; j < numColsB; ++j) {
            C[i][j] = 0;
            for (unsigned k = 0; k < numColsA; ++k) {
                C[i][j] += A[i][k] * B[k][j];
            }
        }
    }
}

int main() {
    
    int A[numRowsA][numColsA] = { { 1, 2, 3 }, {4, 5, 6 } };
    int B[numRowsB][numColsB] = { { 7, 8 }, { 9, 1 }, { 2, 3 } };
    if (numColsA != numRowsB) {
        std::cout << "Invalid input\n";
        return 1;
    }
    const unsigned numRowsC = numRowsA;
    const unsigned numColsC = numColsB;
    int C[numRowsC][numColsC];
    multiplication(A, B, C);
    for (unsigned i = 0; i < numRowsC; ++i) {
        for (unsigned j = 0; j < numColsC; ++j) {
            std::cout << C[i][j] << ' ';
        }
        std::cout << '\n';
    }
    return 0;
}
```

Умножението на матриците А и B е дефинирано, когато броят на стълбовете на A е равно на броя на редовете на B. Получената матрица C има (брой редове на A) x (брой стълбове B).

```math
\begin{pmatrix}
a_{11} & a_{12} & a_{13} \\
a_{21} & a_{22} & a_{23}
\end{pmatrix}
\cdot
\begin{pmatrix}
b_{11} & b_{12} & b_{13} & b_{14} \\
b_{21} & b_{22} & b_{23} & b_{24} \\
b_{31} & b_{32} & b_{33} & b_{34}
\end{pmatrix}
=
\begin{pmatrix}
c_{11} & c_{12} & c_{13} & c_{14} \\
c_{21} & c_{22} & c_{23} & c_{24}
\end{pmatrix}
```

```math
c_{ij} = \sum_{k=1}^{3} a_{ik} \cdot b_{kj}
```

