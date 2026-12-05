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
            
