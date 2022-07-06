Write a program (function!) that takes a list and returns a new list that contains all the elements of the first list minus all the duplicates.
def solution2(L):
    b = []
    for item in L :
        if item not in b:
            b.append(item)
    b.sort()
    return b

L = [2,3,3,4,5,5,5,5,5,5,7,34,8,5]
print(solution2(L))