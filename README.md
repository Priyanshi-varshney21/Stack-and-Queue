# Stack-and-Queue
# IMPLEMENTATION OF STACK USING ARRAY
def __init__(self,size):
        self.size=size
        self.arr=[0]*size
        self.top=-1
    def push(self, x):
        if self.top==self.size-1:
            print("Stack is overflow")
            return 
        self.top+=1
        self.arr[self.top]=x
    def pop(self):
        if self.top==-1:
            print("stack is underflow")
            return
        x=self.arr[self.top]
        self.top-=1
        return x
    def peek(self):
        if self.top==-1:
            return -1
        return self.arr[self.top]
    def isEmpty(self):
        return self.top==-1

# VALID PARENTHESIS
def isValid(self, str: str) -> bool:
        stack=[]
        for i in range(len(str)):
            if str[i]=='(' or str[i]=='[' or str[i]=='{':   #OPENING 
                stack.append(str[i])
            else:
                if not stack:
                    return False
                top=stack.pop()
                if str[i]==")" and top!='(':
                    return False
                if str[i]=="}" and top!='{':
                    return False
                if str[i]=="]" and top!='[':
                    return False
        return len(stack)==0

#INFIX TO POSTFIX
def infixToPostfix(self, s: str) -> str:
        stack=[]
        ans=""
        priority={
            '+':1,'-':1,'*':2,'/':2,'^':3
             }
        for ch in s:
            if ch.isalnum():
                ans+=ch
            
            elif ch=='(':
                stack.append(ch)
            
            elif ch==')':
                while stack and stack[-1]=='(':
                    ans+=stack.pop()
                stcak.pop()
            else:
                while(stack and stack[-1]!='(' and
                    (priority[stack[-1]]>priority[ch]or
                    priority[stack[-1]]==priority[ch]and ch!='^'))
                ans+=stack.pop()
            stack.append(ch)

            while stack:
                ans+=stack.pop()
        return ans

# INFIX TO PREFIX
def infix_to_prefix(self, infix: str) -> str:
        #Reverse the s:
        s=s[::-1]
        new_s=""
        for ch in s:
            if ch=="(":
                new_s+=")"
            elif ch==")":
                new_s+="("
            else:
                new_s+=ch
        #POSTFIX
        stack=[]
        ans=""
        def priority(ch):
            if ch=="^":
                return 3
            elif ch=="*" or ch=="/":
                return 2
            elif ch=="+" or ch=="-":
                return 1
            else:
                return 0
        for ch in new_s:
            if ch.isalnum():
                ans+=ch
            elif ch=='(':
                stack.append(ch)
            elif ch==')':
                while stack and stack[-1] != '(':
                    ans += stack.pop()
                stack.pop()
            else:
                while stack and stack[-1]!='(':
                    priority(stack[-1])>priority(ch) or 
                    priority(stack[-1]) == priority(ch) and ch=="^")):
                    ans+=stack.pop()
                stack.append(ch)
        while stack:
            ans+=ans.pop()
        return s[::-1]

# PREFIX TO INFIX
def prefix_to_infix(prefix):
    stack = []

    for ch in reversed(prefix):
        if ch.isalnum():
            stack.append(ch)
        else:
            op1 = stack.pop()
            op2 = stack.pop()

            exp = "(" + op1 + ch + op2 + ")"
            stack.append(exp)

    return stack[-1]

# INFIX TO PREFIX
def infix_to_prefix(infix):
    stack = []
    result = []
    # Reverse the infix expression
    infix = infix[::-1]
    # Swap brackets
    infix = infix.replace('(', '#')
    infix = infix.replace(')', '(')
    infix = infix.replace('#', ')')
    precedence = {'+': 1, '-': 1,
                  '*': 2, '/': 2,
                  '^': 3}
    for ch in infix:
        if ch.isalnum():
            result.append(ch)
        elif ch == '(':
            stack.append(ch)
        elif ch == ')':
            while stack and stack[-1] != '(':
                result.append(stack.pop())
            stack.pop()
        else:
            while (stack and stack[-1] != '(' and
                   precedence.get(stack[-1], 0) > precedence.get(ch, 0)):
                result.append(stack.pop())
            stack.append(ch)
    while stack:
        result.append(stack.pop())
    # Reverse result to get prefix
    return ''.join(result[::-1])

# DAILY TEMPERATURE 
class Solution:
    def dailyTemperatures(self, temperatures):

        n = len(temperatures)

        ans = [0] * n

        for i in range(n):

            for j in range(i + 1, n):

                if temperatures[j] > temperatures[i]:

                    ans[i] = j - i
                    break

        return ans

# NEXT GREATER ELEMENT I
def nextLargerElement(self, arr):
        stack=[]
        ans=[-1]*len(arr)   # TO STORE THE ANS
        for i in range(len(arr)-1,-1,-1):
            while stack and stack[-1]<=arr[i]:
                stack.pop()
            if stack:
                ans[i]=stack[-1]
            stack.append(arr[i])
        return ans

# NEXT GREATER ELEMENT II
def nextGreaterElements(self, arr):
        ans=[-1]*len(arr)
        stack=[]
        n=len(arr)
        for i in range(2*n-1,-1,-1):
            while stack and stack[-1]<=arr[i%n]:
                stack.pop()
            if i<n:
                if stack:
                    ans[i]=stack[-1]
            stack.append(arr[i%n])
        return ans

# ASTEROID COLLISION
def asteroidCollision(self, arr):
        stack=[]
        for i in range(len(arr)):
            if arr[i]>0:
                stack.append(arr[i])

            else:
                while stack and stack[-1]>0 and stack[-1]<abs(arr[i]):
                    stack.pop()

                if len(stack)!=0 and stack[-1]==abs(arr[i]):
                    stack.pop()
                elif len(stack) ==0 or stack[-1]<0:
                    stack.append(arr[i])
        return stack

# SUM OF SUBARRARY MINIMUM
def sumSubarrayMins(self, arr):
        n=len(arr)
        MOD=10**9 + 7
        nsl=[-1]*n
        nsr=[n]*n
        #nsl
        stack=[]
        for i in range(n):
            while stack and arr[stack[-1]]>=arr[i]:
                stack.pop()
            if stack:
                nsl[i]=stack[-1]
            stack.append(i)
        
        #nsr
        stack=[]
        for i in range(n-1,-1,-1):
            while stack and arr[stack[-1]]>arr[i]:
                stack.pop()
            if stack:
                nsr[i]=stack[-1]

            stack.append(i)

        # ANS
        ans=0
        for i in range(n):
            left=i-nsl[i]
            right=nsr[i]-i
            ans+=arr[i]*left*right
        return ans%MOD
            

# NEXT SMALLER ELEMENT
def nextSmallerElements(self, arr):
        ans=[-1]*len(arr)
        stack=[]
        for i in range(len(arr)-1,-1,-1):
            while stack and stack[-1]>=arr[i]:
                stack.pop()
            if stack:
                ans[i]=stack[-1]
            stack.append(arr[i])
        return ans

class Solution:
    def subArrayRanges(self, nums):
        n = len(nums)

        pse = [-1] * n
        nse = [n] * n
        pge = [-1] * n
        nge = [n] * n

        stack = []

        # Previous smaller element
        for i in range(n):
            while stack and nums[stack[-1]] >= nums[i]:
                stack.pop()

            if stack:
                pse[i] = stack[-1]

            stack.append(i)

        stack = []

        # Next smaller or equal element
        for i in range(n - 1, -1, -1):
            while stack and nums[stack[-1]] > nums[i]:
                stack.pop()

            if stack:
                nse[i] = stack[-1]

            stack.append(i)

        stack = []

        # Previous greater element
        for i in range(n):
            while stack and nums[stack[-1]] <= nums[i]:
                stack.pop()

            if stack:
                pge[i] = stack[-1]

            stack.append(i)

        stack = []

        # Next greater or equal element
        for i in range(n - 1, -1, -1):
            while stack and nums[stack[-1]] < nums[i]:
                stack.pop()

            if stack:
                nge[i] = stack[-1]

            stack.append(i)

        minimum = 0
        maximum = 0

        for i in range(n):
            minimum += nums[i] * (i - pse[i]) * (nse[i] - i)

            maximum += nums[i] * (i - pge[i]) * (nge[i] - i)

        return maximum - minimum
        
# REMOVE K DIGITS
def removeKdigits(self, nums: str, k: int) -> str:
        stack=[]
        for digit in nums:
            while stack and k>0 and stack[-1]>digit:
                stack.pop()
                k-=1
            stack.append(digit)
        while k>0:
            stack.pop()
            k-=1
        ans="".join(stack)
        ans=ans.lstrip('0')
        return ans if ans else '0'
