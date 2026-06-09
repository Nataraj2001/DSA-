## 1. Araay --> Explain the Two Sum problem with approach, time complexity, and a code example..
    def two_sum(num, target):
        n = len(num)
        for i in range(n):
          for j in range(i + 1, n):
            if num[i] + num[j] == target:
                return [i , j]
        return []
                
    print(two_sum([12,4,1,30], 130))

## 2. Array --> 
    
