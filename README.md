# Array-4-gg
Practice program
class Solution:
    def findDuplicates(self, arr):
        seen = set()
        dup = []

        for num in arr:
            if num in seen:
                dup.append(num)
            else:
                seen.add(num)

        return dup
   Output:
   2 3 1 2 3

