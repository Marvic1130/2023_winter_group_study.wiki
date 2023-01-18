# Stack(스택)

## Stack (스택)란?

LIFO(Last In First Out, 후입선출): 가장 나중에 들어온 것이 가장 먼저 나옴

입력과 출력이 한 곳(방향)으로 제한

## 구현

1.스택 배열 생성하기을 한다.

이 배열에 스택의 요소들을 저장하여 사용하는데. 이때 가장 최근에 입력되었던 자료를 가리키는 top 변수가 필요합니다.
 
top 변수의 초기값은 0으로 설정하고, 데이터가 들어올 때마다 stack[top]에 저장 및 top 값을 증가시킨다.


2.is_empty 함수

함수 스택이 비어있는지 검사하는 함수이다.

top의 값이 –1과 같은지 비교 연산하여, top이 true(1), 거짓이면 false(0)를 반환한다.


3.is_full() 함수

스택이 가득 차있는지 검사하는 함수이다.

top의 값이 스택의 가장 큰 인덱스 (MAX_STACK_SIZE - 1)과 같은지 비교하여

같으면 스택이 가득차있다고 판단하여 true(1)을 반환하고,
그렇지 않다면 false(0)를 반환합니다.


4.push() 함수

스택에 새로운 요소를 삽입하는 함수이다.

새로운 요소를 삽입하기 이전에 스택이 가득 차있는지 is_full() 함수로 검사합니다.

만약 스택이 가득 차있다면 에러 메시지 출력 후 함수가 종료되며,
그렇지 않다면 top의 값을 증가시킨 후 top 가리키는 새로운 위치에 요소를 삽입합니다.

5.pop() 함수

스택에서 하나의 요소를 제거하는 함수이다.

현재 top이 가리키고 있는 위치의 요소를 스택에서 꺼내어 반환합니다.

먼저 요소를 제거하기 이전에 스택이 비어있는지 is_empty() 함수로 검사합니다.

만약 스택이 비어있다면 에러 메시지 출력 후 함수가 종료되고, 
그렇지 않다면 top이 가리키고 있는 위치의 값을 반환하고 top을 1 감소시킵니다.

## 코드

```c
#include<stdio.h>
#include<stdlib.h>

#define MAX_STACK_SIZE 3

int stack[MAX_STACK_SIZE];
int top = -1;

int is_empty() {
    if (top == -1)
        return 1;
    else 
        return 0;
}

int is_full() {
    if (top == (MAX_STACK_SIZE - 1))
        return 1;
    else
        return 0;
}

void push(int data) {
    if (is_full()) {
        printf("스택 포화 에러\n");
        return;
    }
    else {
        top++;
        stack[top] = data;
    }
}

int pop(){
        if (is_empty()) {
            printf("스택 공백 에러");
            exit(1);
        }
        else return stack[top--];
    }

    int main() {
        push(1);
        push(2);
        push(3);

        printf("%d\n", is_full());
        printf("%d\n", pop());
        printf("%d\n", pop());
        printf("%d\n", is_empty());

        return 0;
    }

```

