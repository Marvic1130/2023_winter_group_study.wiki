# Selection Sort (선택정렬)

## Selection Sort (선택정렬) 란?

가장 작은 값을 찾아서 제일 앞으로 이동시켜서 정렬하는 알고리즘.

가장 직관적이고 구현이 쉬운 알고리즘이다.

## 구현

1. 주어진 리스트 중에 최소값을 찾는다.

2. 그 값을 맨 앞에 위치한 값과 교체한다(패스(pass)).

3. 맨 처음 위치를 뺀 나머지 리스트를 같은 방법으로 교체한다.

30, 10, 49, 20, 12, 7, 34, 15 를 선택정렬 알고리즘을 사용하면

앞에서부터 가장 작은 수를 찾는다.

이때 가장 작은 값은 7 이므로 7과 맨 앞의 수를 교환한다.

**7**, 10, 49, 20, 12, 30, 34, 15

위의 과정을 반복한다.

**7, 10**, 49, 20, 12, 30, 34, 15

**7, 10, 12**, 20, 49, 30, 34, 15

**7, 10, 12, 15**, 49, 30, 34, 20

...

** 7, 10, 12, 15, 20, 30, 34, 49 **


## 코드

```c++

#include <iostream>
#define SIZE 8

int data[SIZE] = {30, 10, 49, 20, 12, 7, 34, 15};

void selectionSort(int data[]) {
    int indexMin, temp;
    for (int i = 0; i < SIZE - 1; i++) {
        indexMin = i;
        for (int j = i + 1; j < SIZE; j++) {
            if (data[j] < data[indexMin]) {
                indexMin = j;
            }
        }
        temp = data[indexMin];
        data[indexMin] = data[i];
        data[i] = temp;
    }
}

int main() {
    for (int i = 0; i < SIZE; i++) {
        std::cout << data[i] << ", ";
    }
    std::cout << std::endl;
    std::cout << std::endl;

    selectionSort(data);

    for (int i = 0; i < SIZE; i++) {
        std::cout << data[i] << ", ";
    }
    std::cout << std::endl;
}

```
