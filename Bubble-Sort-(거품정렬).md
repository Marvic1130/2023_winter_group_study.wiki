# Bubble Sort (거품정렬)

## Bubble Sort(거품정렬) 란?

거품정렬이란 서로 인접한 두 원소를 검사하여 정렬하는 알고리즘이다.

인접한 2개의 값을 비교하여 크기가 순서대로 되어 있지 않으면 서로 교환한다.

## 구현

1. 0번 index와 1번 index를 비교하여 만약 0번 index의 값이 더 크다면 swap

2. 1번 index와 2번 index를 비교하여 만약 1번 index의 값이 더 크다면 swap

3. 위의 과정을 반복하다 마지막 index에 오면 마지막 index값은 정렬이 완료된다.

4. 그 다음은 마지막 index를 n 이라고하면 n-1까지 수행하고 다음은 n-2 ... 방식으로 수행하면 정렬이 완료된다.



30, 10, 49, 20, 12, 7, 34, 15 를 거품정렬 알고리즘을 사용하면

제일 앞에있는 30 과 10 을 비교한다.

이때 30 이 10 보다 크므로 swap

10, **30**, 49, 20, 12, 7, 34, 15

그 다음 30과 49를 비교한다.

10, 30, **49**, 20, 12, 7, 34, 15

그 다음 49와 20을 비교한다.

10 ,30, 20, **49**, 12, 7, 34, 15

이런식으로 반복하면 제일 큰 수가 제일 오른쪽에 오게된다.

10, 30, 20, 12, 7, 34, 15, **49**

큰수가 제일 오른쪽에 왔다면 다시 앞에서부터 위의 과정을 반복한다

10, 20, 12, 7, 30, 15, **34**, **49**

**7, 10, 12, 15, 20, 30, 34, 49**


## 코드

``` c++
#include <iostream>
#define SIZE 8

int data[SIZE] = {30, 10, 49, 20, 12, 7, 34, 15};

void bubbleSort(int data[]){
    int temp;
    for(int i = 0; i < SIZE; i++){
        for (int j = 1; j < SIZE-i; j++) {
            if(data[j-1] > data[j]){
                temp = data[j-1];
                data[j-1] = data[j];
                data[j] = temp;
            }
        }
    }
}

int main() {
    for (int i = 0; i < SIZE; i++) {
        std::cout << data[i] << ", ";
    }
    std::cout << std::endl;
    std::cout << std::endl;

    bubbleSort(data);

    for (int i = 0; i < SIZE; i++) {
        std::cout << data[i] << ", ";
    }
    std::cout << std::endl;
}

```