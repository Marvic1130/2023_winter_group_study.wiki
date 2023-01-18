# Array (배열)

## Array (배열)란?

배열이란 인덱스와 번호에 대응하는 데이터들로 이루어진 자료 구조이다.

배열을 같은 종류의 데이터들이 순차적으로 저장되어, 값의 번호가 곧 배열의 시작점으로부터 값이 저장되어 있는
상대적인 위치를 말한다.

## 구현

1. C언어에서 배열을 선언하는 방법으로는 자료형 배열 이름[배열의 크기] = {배열의 값};로 선언한다.

## 코드 

``` c

int arr[] = { 1, 2, 3, 4, 5, 6, 7 }; 
int n = sizeof(arr) / sizeof(arr[0]); //7 

```

# Array list (동적 배열)

## Array list(동적 배열)란?

동적으로 크기가 조정되는 배열이다.

한번 생성하면 크기가 고정되는 배열과 다르게 부족한 공간을 자동으로 늘려주는 선형리스트이다.


## 코드

```java

ArrayList<Integer> list = new ArrayList<>();

list.add(1); // 1 삽입
list.add(3);
list.add(1, 2); // 	index 1에 2 추가

System.out.println(list);

```

# Linked list

## Linked list란?

연속적인 메모리 위치에 저장되지 않는 선형데이터 구조이다.

코드에 정의되지 않은 로직 즉, 사용자로 부터 Node를 생성하라는 요청을 받았을 때 메모리를 Heap 영역에 공간을 할당하고 그 할당된 메모리를 기존 리스트에 붙이거나, 기존의 노드를 삭제하는 것이다.

## 구현 
1. 간단한 Single Linked List 만들기 

## 코드

```c

#include <stdio.h>
#include <stdlib.h>
typedef struct _Node {
    int data;            /* 저장할 데이터 */
    struct _Node* next;    /* 다음 노드를 가리킬 포인터*/
}Node;

```

