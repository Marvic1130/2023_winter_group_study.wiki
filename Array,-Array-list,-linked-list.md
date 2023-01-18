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

