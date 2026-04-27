class Node:
    def __init__(self, data):
        self.data = data
        self.next = None


head = None


def insertNodeAtTheBeginning(data):
    global head
    newNode = Node(data)

    if (head == None):
        head = newNode
    else:
        newNode.next = head
        head = newNode


def traverseLinkedList():
    current = head
    while current:
        print(current.data, end=" -> ")
        current = current.next
    print("None")


def insertNodeAtEnd(data):
    global head
    newNode = Node(data)

    if (head == None):
        head = newNode
        return

    current = head
    while current.next is not None:
        current = current.next

    current.next = newNode


def insertNodeAfterGivenNode(target_data, data):
    global head
    current = head


    while current is not None and current.data != target_data:
        current = current.next

    if current is None:
        print("The node does not exist")
        return

    newNode = Node(data)
    newNode.next = current.next
    current.next = newNode



insertNodeAtTheBeginning('dubaichewycookiesanotara')
insertNodeAtTheBeginning('ilocosempanadaanotara')

insertNodeAtEnd('chocolate')
insertNodeAfterGivenNode('dubaichewycookiesanotara', 'vanilla')

traverseLinkedList()