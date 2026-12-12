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

## Задача 3 - Сбор на матрици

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

## Задача 4 - Транспониране на матрица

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

## Задача 6 - Сума на главния и вторичния диагонал

Първи начин: (линейна сложност)

```c++
#include <iostream>

const unsigned N = 3;

int sumPrimary(const int matrix[][N]) {
    int sum = 0;
    for (unsigned i = 0; i < N; ++i) {
        sum += matrix[i][i];
    }
    return sum;
}

int sumSecondary(const int matrix[][N]) {
    int sum = 0;
    for (unsigned i = 0; i < N; ++i) {
        sum += matrix[i][N - i - 1];
    }
    return sum;
}

int main() {
    int matrix[N][N] = { { 1, 2, 10 }, { 4, 5, 6 }, { 7, 8, 9 } };
    std::cout << "Primary diagonal sum: " << sumPrimary(matrix) << '\n';
    std::cout << "Secondary diagonal sum: " << sumSecondary(matrix) << '\n';
    return 0;
}
```

Втори начин: (квадратна сложност)

Обхождате всеки елемент на матрицата и проверявате за неговите индекси `i` и `j`дали:
- `i == j`;
- `i + j == N - 1`.

Става, но за големи входове (например N = 10000) разликата в броя операции е значителна.

## Задача 7 - Магическа матрица

```c++
#include <iostream>

const unsigned MAX_SIZE = 10;

int getSumAtRow(const int matrix[][MAX_SIZE], unsigned N, unsigned row) {
    int sum = 0;
    for (unsigned col = 0; col < N; ++col) {
        sum += matrix[row][col];
    }
    return sum;
}

int getSumAtColumn(const int matrix[][MAX_SIZE], unsigned N, unsigned col) {
    int sum = 0;
    for (unsigned row = 0; row < N; ++row) {
        sum += matrix[row][col];
    }
    return sum;
}

bool isMagicMatrix(const int matrix[MAX_SIZE][MAX_SIZE], unsigned N) {
    int sumFirstRow = getSumAtRow(matrix, N, 0);
    int sumFirstCol = getSumAtColumn(matrix, N, 0);
    if (sumFirstRow != sumFirstCol) {
        return false;
    }
    for (unsigned row = 1; row < N; ++row) {
        if (sumFirstRow != getSumAtRow(matrix, N, row)) {
            return false;
        }
    }
    for (unsigned col = 1; col < N; ++col) {
        if (sumFirstCol != getSumAtColumn(matrix, N, col)) {
            return false;
        }
    }
    return true;
}

int main() {
    int matrix[MAX_SIZE][MAX_SIZE] = { {8, 1, 6}, {3, 5, 7}, {4, 9, 2}};
    std::cout << "Matrix is" << (isMagicMatrix(matrix, 3) ? "" : " not") << " magic.\n";
    return 0;
}
```

Прекрасен пример за разделяне на задачата на по-малки задачи чрез функции.

## Задача 8 - Нули над вторичния диагонал

```c++
#include <iostream>

constexpr unsigned N = 4;

bool areZeroesAboveSecondary(const int A[][N]) {
    for (unsigned i = 0; i < N; ++i) {
        for (unsigned j = 0; i + j < N - 1; ++j) {
            //std::cout << A[i][j] << ' ';
            if (A[i][j] != 0) return false;
        }
        //std::cout << '\n';
    }
    return true;
}

bool areZeroesUnderSecondary(const int A[][N]) {
    for (int i = N - 1; i >= 0; --i) {
        for (int j = N - 1; i + j > N - 1; --j) {
            //std::cout << A[i][j] << ' ';
            if (A[i][j] != 0) return false;
        }
        //std::cout << '\n';
    }
    return true;
}

int getDeterminantDiagonalMatrix(const int A[][N]) {
    int det = 1;
    for (unsigned i = 0; i < N; ++i) {
        det *= A[i][N - i - 1];
    }
    return det;
}

int main() {
    int matrix[N][N] = { { 0, 0, 0, 1}, 
                         { 0, 0, 2, 0 }, 
                         { 0, 3, 0, 0 }, 
                         { 4, 0, 0, 0 } };
    bool aboveSecondary = areZeroesAboveSecondary(matrix);
    std::cout << (aboveSecondary ? "Yes" : "No") << '\n';
    if (aboveSecondary && areZeroesUnderSecondary(matrix)) {
        std::cout << "det: " << getDeterminantDiagonalMatrix(matrix) << '\n';
    }
    return 0;
}
```

В функцията `areZeroesUnderSecondary` индексите `i` и `j` са `int`. Причината е, че при `i = 0` след стъпката `--i` `i` става най-голямото число за типа unsigned и външният цикъл не завършва.

## Задача 9 - Кратни редове на двумерен масив

```c++

constexpr unsigned MAX_SIZE = 10;

bool isMultiple(const int matrix[][MAX_SIZE], unsigned row1, unsigned row2, unsigned numCols) {
    int num1 = matrix[row1][0];
    int num2 = matrix[row2][0];
    int k;

    if (num2 == 0) {
        k = 0;
    }
    else {
        if (num1 % num2 != 0) {
            return false;
        }
        k = num1 / num2;
    }

    for (unsigned col = 1; col < numCols; ++col) {
        num1 = matrix[row1][col];
        num2 = matrix[row2][col];

        if (num2 == 0 && k != 0) { // Пример 2 след кода по-надолу
            return false;
        }

        if (num2 != 0 && (num1 % num2 != 0 || num1 / num2 != k)) { // Пример 3
            return false;
        }
    }
    return true;
}

bool isConditionSatisfied(const int matrix[][MAX_SIZE], unsigned numRows, unsigned numCols) {
    for (unsigned i = 0; i < numRows; ++i) {
        for (unsigned j = i + 1; j < numRows; ++j) {
            if (isMultiple(matrix, i, j, numCols) || isMultiple(matrix, j, i, numCols)) {
                return true;
            } 
        }
    }
    return false;
}
```

За всеки два реда с индекси  `i` и `j`, за които `0 <= i < numRows` и `i < j < numCols`, проверяваме дали единият може да се получи от другия чрез умножение с цяло число.


Трябва да разгледаме частните случаи, когато матрицата има нулеви елементи.<br>
Пример 1:<br>
```
5 7 0
0 0 0
```
В този случай втори ред се получава от първи, като се умножи с нула.


Пример 2:<br>
```
5 7 0
0 0 4
```
В този случай `k = 0`, но на последния стълб `0 * 0 != 4`. `isMultiple` връща лъжа.

Пример 3:<br>
```
1 2 3 4
-2 -4 -6 5
```
В този случай  `k = -2` и на последен стълб `5` не се дели на `4` - следвателно връщаме лъжа.
Нека вместо `5` имаме `8`. Toгава `4` дели `8`, но пък частното е различно от `k`.


## Задача 10 - Попълни с единици

```c++
#include <climits>

constexpr unsigned MAX_SIZE = 10;

unsigned countOnesAtRow(const int matrix[][MAX_SIZE], unsigned row, unsigned numCols) {
    unsigned count = 0;
    for (unsigned col = 0; col < numCols; ++col) {
        if (matrix[row][col] == 1) ++count;
    }
    return count;
}

void fillRowWithOnes(int matrix[][MAX_SIZE], unsigned row, unsigned numCols) {
    for (unsigned col = 0; col < numCols; ++col) {
        matrix[row][col] = 1;
    }
}

void modifyMatrix(int matrix[][MAX_SIZE], unsigned numRows, unsigned numCols) {
    for (unsigned row = 0; row < numRows; ++row) {
        if (countOnesAtRow(matrix, row, numCols) > 1) {
            fillRowWithOnes(matrix, row, numCols);
        }
    }
}
```

## Задача 11 - Плъзгаща се подматрица

```c++
const unsigned MAX_SIZE = 10;

// намира сумата на елементие на матрица с начални и крайни индекси
int sumSubmatrix(int matrix[][MAX_SIZE],
    unsigned startRow, unsigned endRow, 
    unsigned startCol, unsigned endCol) {
    
    int sum = 0;
    for (unsigned i = startRow; i <= endRow; ++i) {
        for (unsigned j = startCol; j <= endCol; ++j) {
            sum += matrix[i][j];
        }
    }
    return sum;
}


// изчислява сумата на всички възможни подматрици и връща максималната
int maxSumSubmatrix(int matrix[MAX_SIZE][MAX_SIZE], 
    unsigned M, unsigned N, unsigned p, unsigned q) {
    
    int maxSum = INT_MIN;
    for (unsigned i = 0; i <= M - p; ++i) {
        for (unsigned j = 0; j <= N - q; ++j) {
            int currSum = sumSubmatrix(matrix, i, i + p - 1, j, j + q - 1);
            if (currSum > maxSum) {
                maxSum = currSum;
            }
        }
    }
    return maxSum;
}
```

На функциите се подават коректни входни данни, т.е. в извикващата функция трябва да се извърши проверката: `1 <= p <= M` и `1 <= q <= N`.


Трябва ни някаква начална стойност.
`INT_MIN` е най-малкото цяло число, което може да се съхрани в тип `int`. Необходимо е да се включи библиотеката `climits`. Идеята е, че всяка друга сума на подматрица ще подобри `INT_MIN`. Винаги трябва да знаем колко големи/малки числа се подават на вход, за да изберем подходящ тип за променлива, в която да ги съхраним. Например числото `INT_MIN - 10` не се събира в `int` и ще се съхрани в такава променлива като `2147483638`.

## Задача 12 - Лексикографски най-малък стълб

```c++
bool isLexicLessThan(int matrix[][MAX_SIZE], unsigned numRows, unsigned leftCol, unsigned rightCol) {
    unsigned i = 0;
    while (i < numRows && matrix[i][leftCol] == matrix[i][rightCol]) {
        ++i;
    }
    return i < numRows && matrix[i][leftCol] < matrix[i][rightCol];
}

int getSumEven(int matrix[][MAX_SIZE], unsigned numRows, unsigned numCols) {
    unsigned indexMinLexicColumn = 0;
    for (unsigned j = 1; j < numCols; ++j) {
        if (isLexicLessThan(matrix, numRows, j, indexMinLexicColumn)) {
            indexMinLexicColumn = j;
        }
    }
    int sum = 0;
    for (unsigned i = 0; i < numRows; ++i) {
        if (matrix[i][indexMinLexicColumn] % 2 == 0) {
            sum += matrix[i][indexMinLexicColumn];
        }
    }
    return sum;
}
```
Нека `arr1` и `arr2` са масиви:
В тази задача може да считаме, че:<br> 
`arr1` е лексикографски по-малък от `arr2` т.с.т.к. на първия индекс `k`, на който се различават, `arr1[k] < arr2[k]`. 


Въпрос: масивът `arr1` лексикографски по-малък ли е от себе си?

## Задача 13 - Премахване на стълб

```c++
#include <iostream>

const unsigned MAX_SIZE = 10;

void initMatrix(int matrix[MAX_SIZE][MAX_SIZE], 
    const unsigned numRows, const unsigned numCols) {
    
    for (unsigned i = 0; i < numRows; ++i) {
        for (unsigned j = 0; j < numCols; ++j) {
            std::cin >> matrix[i][j];
        }
    }
}

void removeColumn(int matrix[][MAX_SIZE], 
    const unsigned numRows, unsigned& numCols, const unsigned k) {

    for (unsigned col = k; col < numCols - 1; ++col) {
        for (unsigned row = 0; row < numRows; ++row) {
            matrix[row][col] = matrix[row][col + 1];
        }
    }
    numCols--;
}

void printMatrix(const int matrix[][MAX_SIZE], 
    const unsigned numRows, const unsigned numCols) {

    for (unsigned i = 0; i < numRows; ++i) {
        for (unsigned j = 0; j < numCols; ++j) {
            std::cout << matrix[i][j] << ' ';
        }
        std::cout << '\n';
    }
}

int main() {
    unsigned numRows, numCols, k;
    std::cin >> numRows >> numCols >> k;
    int matrix[MAX_SIZE][MAX_SIZE];
    
    initMatrix(matrix, numRows, numCols);
    removeColumn(matrix, numRows, numCols, k);
    printMatrix(matrix, numRows, numCols);
    return 0;
}
```

За всяка от функциите си отговорете на въпроса защо някои от параметрите се подават с `const`.
Може ли и към останалите параметри да се добави това ограничение?

