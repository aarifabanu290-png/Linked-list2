# Linked-list2
Data Structure Practicle program
4.Stack for Number Storage


class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class Stack:
    def __init__(self):
        self.top = None

    def push(self, data):
        new = Node(data)
        new.next = self.top
        self.top = new

    def pop(self):
        if self.top is None:
            print("Stack is empty")
        else:
            temp = self.top
            self.top = self.top.next
            print("Popped:", temp.data)

    def display(self):
        temp = self.top
        while temp:
            print(temp.data, end=" ")
            temp = temp.next
        print()

s = Stack()
s.push(10)
s.push(20)
s.push(30)
s.display()
s.pop()
s.display()

4.Output :
20 10
Popped: 30
20 10
