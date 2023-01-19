# Insertion Sort(삽입 정렬)
## Insertion Sort(삽입 정렬) 란?
선택 정렬과 유사하지만, 좀 더 효율적인 정렬 알고리즘이다.

2번쨰 원소부터 시작하여 그 앞(왼쪽)의 원소들과 비교하여 갑입할 위치를 지정한 후, 원소를 뒤로 옮기고 지정된 자리에 자료를 삽입하여 정렬하는 알고리즘이다

## 구현

1. 정렬에 2번쨰 위치의 값을 temp에 저장한다

2. temp와 이전에 있는 원소들과 비교하며 삽입한다

3. 1번으로 돌아가 다음 위치의 값을 temp에 저장하고, 반복하여 정렬한다.

## 코드 
``` Python

list_a = [10,3,55,44,89,98,6]
temp = 0       # 임시로 해당위치 값을 저장하는 함수
prev = 0       

for i in range(1,len(list_a)):
    temp = list_a[i]
    prev = i-1      #해당 위치 이전 위치를 지정 
    while prev >=0 and list_a[prev] > temp:  # prev가 0보다 크고 비교하는 함수의 값이 해당위치 값보다 클떄 실행
        list_a[prev+1] = list_a[prev]     # 큰 값들을 뒤로 밀어내는 작업
        prev -= 1                         
    list_a[prev+1] = temp               # prev가 temp값보다 작은 값중에 제일 큰값 위치를 가리키는 중
                                        #prev+1에 temp값을 넣어주면 된다

print(list_a)

```