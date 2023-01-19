# Merge Sort(병합 정렬)

## Merge Sort(병합 정렬) 란?

큰 문제를 작은 문제 단위로 쪼개면서 해결해나가는 방식이다.

퀵정렬와 함께 많이 언급되는 빠른 정렬이다.

퀵정렬와는 반대로 안정 정렬에 해당한다.

## 구현

1. 리스트를 두개의 리스트로 계속 분할한다.

2. 각 리스트를 재귀적으로 합정렬을 적용해서 정렬을 실행한다

3. 두 리스트를 병합한다.

4. 리스트가 모두 정렬될떄까지 반복 실행하여 정렬한다.

## 코드

``` Python
list_a = [5,23,56,26,89,11,84,223,10]

def merge_sort(arr):
    def sort(unsorted_list):
        if len(unsorted_list) <= 1 :
            return 
        # 두개의 리스트로 분할, 아래에서 재귀적으로 실행 
        mid = len(unsorted_list) // 2
        left = unsorted_list[:mid]
        right = unsorted_list[mid:]
        merge_sort(left)
        merge_sort(right)
        merge(left, right)

    def merge(left, right):
        i = 0
        j = 0
        k = 0

        #두 분할된 리스트를 비교해서 작은 순서대로 리스트에 삽입
        while i < len(left) and j < len(right):
            if left[i] < right[j]:
                arr[k] = left[i]
                i += 1
                k += 1
            else:
                arr[k] = right[j]
                j += 1
                k += 1

        #나머지 값들을 리스트에 삽입
        while i < len(left):
            arr[k] = left[i]
            i += 1
            k += 1

        while j < len(right):
            arr[k] = right[j]
            j += 1
            k += 1
        print(arr)
    sort(arr)

merge_sort(list_a)
print(list_a)

```

## 퀵정렬과 병합정렬의 차이점 

퀵정렬 : 우선 피벗을 통해 정렬(partition) → 영역을 쪼갬(quickSort)

병합정렬 : 영역을 쪼갤 수 있을 만큼 쪼갬(mergeSort) → 정렬(merge)

병합정렬은 순차적인 비교로 정렬을 진행하므로, LinkedList의 정렬이 필요할 떄 사용하면 효율적이다.

LinkedList는 삽입, 삭제 연산에서 유용하지만 접근 연산에서는 비효율적이기때문에 임의로 접근하는 퀵정렬을 활용하면 오버헤드 발생이 증가하게 된다.

## 시간복잡도
<html>
<body>
<!--StartFragment-->

평균 | 최선 | 최악
-- | -- | --
Θ(nlogn) | Ω(nlogn) | O(nlogn)


<!--EndFragment-->
</body>
</html>

## 공간복잡도 

주어진 배열 안에서 정렬이 수행되므로 O(n)이다.

## 장점

1. 항상 일정한 시간 복잡도를 갖는다.

2. 상당히 안정성을 보이기 떄문에 대부분의 경우에 좋은 성능을 낸다.

3. 인접한 값들 간의 자리 교환이 발생하지 않는다.

## 단점 

1. 배열 자료구조를 사용할 경우 추가적인 메모리가 발생한다
