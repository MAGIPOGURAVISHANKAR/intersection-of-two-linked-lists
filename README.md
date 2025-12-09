# intersection-of-two-linked-lists
class Solution(object):     def getIntersectionNode(self,A,B):         a,b=A,B         while a!=b:             a=a.next if a else B             b=b.next if b else A         return a
