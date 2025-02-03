Welcome to the Leet-Code wiki!
Stack is a commonly used data structure, and many interview questions focus on understanding its properties and applications. Here are some typical stack interview questions:

### Basic Stack Operations:
1. **Implement a stack using arrays**.
2. **Implement a stack using linked lists**.
3. **Design a stack that supports getMin() in O(1) time and O(1) extra space**.
4. **Implement two stacks in a single array**.

### Stack Applications:
5. **Check for balanced parentheses in an expression**.
6. **Evaluate a postfix expression**.
7. **Convert an infix expression to a postfix expression**.
8. **Sort a stack using recursion**. https://www.geeksforgeeks.org/problems/sort-a-stack/1?utm_source=youtube&utm_medium=collab_striver_ytdescription&utm_campaign=sort-a-stack
9. **Reverse a stack using recursion**.
10. **Design a stack that supports getMax() in O(1) time and O(1) extra space**.
11. **Implement a stack that supports push, pop, and middle element removal in O(1) time**.
12. **Design a stack that can sort elements on each push operation**.

### Advanced Questions:
13. **Check for redundant brackets in an expression**.
14. **Find the next greater element for each element in an array**.
15. **Find the largest rectangle in a histogram**.
16. **Find the maximum area of a rectangle in a binary matrix**.
17. **Implement a stack with a limit on the maximum size**.
18. **Implement a stack with push, pop, and retrieve the middle element operations**.
19. **Design a stack that supports push, pop, and getMin() operations in O(1) time without using any extra space**.
20. **Evaluate an expression given in prefix notation**.

### Example Question: Check for Balanced Parentheses

**Problem Statement**: Given an expression string, write a program to check if the parentheses are balanced.

**Example**:
```cpp
#include <iostream>
#include <stack>
#include <string>

bool isBalanced(const std::string& expression) {
    std::stack<char> s;
    for (char ch : expression) {
        if (ch == '(' || ch == '{' || ch == '[') {
            s.push(ch);
        } else {
            if (s.empty()) {
                return false;
            }
            char top = s.top();
            s.pop();
            if ((ch == ')' && top != '(') || (ch == '}' && top != '{') || (ch == ']' && top != '[')) {
                return false;
            }
        }
    }
    return s.empty();
}

int main() {
    std::string expression = "{[()]}";
    if (isBalanced(expression)) {
        std::cout << "The expression is balanced." << std::endl;
    } else {
        std::cout << "The expression is not balanced." << std::endl;
    }
    return 0;
}
```

### Example Question: Evaluate a Postfix Expression

**Problem Statement**: Write a program to evaluate a postfix expression (Reverse Polish Notation).

**Example**:
```cpp
#include <iostream>
#include <stack>
#include <string>
#include <sstream>

int evaluatePostfix(const std::string& expression) {
    std::stack<int> s;
    std::istringstream iss(expression);
    std::string token;

    while (iss >> token) {
        if (std::isdigit(token[0])) {
            s.push(std::stoi(token));
        } else {
            int operand2 = s.top(); s.pop();
            int operand1 = s.top(); s.pop();
            switch (token[0]) {
                case '+': s.push(operand1 + operand2); break;
                case '-': s.push(operand1 - operand2); break;
                case '*': s.push(operand1 * operand2); break;
                case '/': s.push(operand1 / operand2); break;
            }
        }
    }

    return s.top();
}

int main() {
    std::string expression = "3 4 + 2 * 7 /";
    std::cout << "The result of the postfix expression is: " << evaluatePostfix(expression) << std::endl;
    return 0;
}
```

### Summary:
These questions cover various aspects of stacks, including their implementation, common applications, and more advanced problem-solving scenarios. Practicing these questions will help you understand stack operations and be well-prepared for stack-related interview questions.

If you need more details or specific explanations for any of these questions, feel free to ask!

Sure! Here are more stack interview questions that cover a variety of topics and scenarios:

### Intermediate Stack Questions:
1. **Find the maximum element in a stack in O(1) time**.
2. **Design a stack that supports push, pop, and findMiddle() in O(1) time**.
3. **Implement a stack using queues**.
4. **Implement a queue using stacks**.
5. **Check if a given string is a valid palindrome using a stack**.
6. **Reverse individual words in a given string using a stack**.
7. **Sort a stack without using any other data structures (other than recursion)**.
8. **Check if an arithmetic expression is valid using a stack**.

### Advanced Stack Questions:
9. **Implement a stack that supports push, pop, and getMin() in constant time without using an auxiliary stack**.
10. **Evaluate a mathematical expression given in infix notation with support for parentheses and operator precedence**.
11. **Implement an LRU Cache using a stack**.
12. **Check if a stack permutation is possible for a given input and output sequence**.
13. **Implement a circular buffer using a stack**.
14. **Find the nearest smaller element for each element in an array using a stack**.
15. **Implement an iterator for a stack that supports iteration in both directions**.
16. **Find the maximum sum of elements in any contiguous subarray using a stack**.
17. **Design a memory-efficient stack that supports push, pop, and min operations**.
18. **Solve the "Rainwater Trapping" problem using a stack**.
19. **Implement a stack with a fixed size limit and throw an exception if the limit is exceeded**.
20. **Implement a stack that can undo and redo operations**.

### Problem Statement Examples:

#### Example: Implement a Queue using Stacks
**Problem Statement**: Implement a queue using two stacks. The queue should support `enqueue` and `dequeue` operations.

**Solution**:
```cpp
#include <iostream>
#include <stack>

class Queue {
public:
    void enqueue(int x) {
        stack1.push(x);
    }

    int dequeue() {
        if (stack2.empty()) {
            if (stack1.empty()) {
                throw std::out_of_range("Queue is empty");
            }
            while (!stack1.empty()) {
                stack2.push(stack1.top());
                stack1.pop();
            }
        }
        int front = stack2.top();
        stack2.pop();
        return front;
    }

private:
    std::stack<int> stack1;
    std::stack<int> stack2;
};

int main() {
    Queue q;
    q.enqueue(1);
    q.enqueue(2);
    q.enqueue(3);
    std::cout << q.dequeue() << std::endl; // Output: 1
    std::cout << q.dequeue() << std::endl; // Output: 2
    q.enqueue(4);
    std::cout << q.dequeue() << std::endl; // Output: 3
    std::cout << q.dequeue() << std::endl; // Output: 4
    return 0;
}
```

#### Example: Check if a Given String is a Valid Palindrome Using a Stack
**Problem Statement**: Write a program to check if a given string is a valid palindrome using a stack. The string may contain non-alphanumeric characters, and it is case-insensitive.

**Solution**:
```cpp
#include <iostream>
#include <stack>
#include <cctype>

bool isPalindrome(const std::string& str) {
    std::stack<char> s;
    for (char ch : str) {
        if (std::isalnum(ch)) {
            s.push(std::tolower(ch));
        }
    }

    for (char ch : str) {
        if (std::isalnum(ch)) {
            if (s.empty() || s.top() != std::tolower(ch)) {
                return false;
            }
            s.pop();
        }
    }

    return s.empty();
}

int main() {
    std::string str = "A man, a plan, a canal: Panama";
    if (isPalindrome(str)) {
        std::cout << "The string is a palindrome." << std::endl;
    } else {
        std::cout << "The string is not a palindrome." << std::endl;
    }
    return 0;
}
```

### Summary:
These additional stack interview questions cover a range of topics, including implementing stacks using other data structures, handling complex stack operations, and solving real-world problems using stacks. Practicing these questions will help you strengthen your understanding of stack operations and be well-prepared for stack-related interview scenarios.


Absolutely! Let's dive deeper into the logic and implementation of sorting a stack using recursion in C++. We'll go step by step to understand how the recursive sorting and insertion process works.

### Problem Statement
We need to sort a stack such that the smallest elements are at the top and the largest elements are at the bottom. We'll use a recursive approach to achieve this without using any additional data structures.

### Approach
1. **Recursive Sort**: We'll recursively remove the top element of the stack, sort the remaining stack, and then insert the removed element back into the sorted stack.
2. **Sorted Insert**: We'll create a helper function to insert an element into a sorted stack at the correct position.

### Detailed Steps

#### Step 1: Base Case
In both the `sortStack` and `sortedInsert` functions, the base case is when the stack is empty. If the stack is empty, there's nothing to sort or insert, so we simply return.

#### Step 2: Removing the Top Element
In the `sortStack` function, we remove the top element of the stack and store it in a variable. This reduces the size of the stack by one element.

#### Step 3: Recursively Sort the Remaining Stack
We recursively call the `sortStack` function to sort the remaining stack. This process continues until the stack is empty (base case).

#### Step 4: Insert the Removed Element Back into the Sorted Stack
Once the remaining stack is sorted, we need to insert the removed element back into its correct position. This is done using the `sortedInsert` function.

### Example Stack
Let's take an example stack with the elements: `{3, 5, 1, 4, 2}`

**Original Stack**:
```
Top -> 2 4 1 5 3
```

### Implementation in C++

Here's the complete implementation with detailed explanations:

```cpp
#include <iostream>
#include <stack>

// Function to insert an element in a sorted way
void sortedInsert(std::stack<int>& s, int element) {
    // Base case: If the stack is empty or the top element is smaller or equal to the new element
    if (s.empty() || s.top() <= element) {
        s.push(element);
        return;
    }

    // Remove the top element
    int topElement = s.top();
    s.pop();

    // Recursively call to insert the element in the sorted stack
    sortedInsert(s, element);

    // Push the removed element back onto the stack
    s.push(topElement);
}

// Function to sort the stack using recursion
void sortStack(std::stack<int>& s) {
    // Base case: If the stack is empty
    if (s.empty()) {
        return;
    }

    // Remove the top element
    int topElement = s.top();
    s.pop();

    // Recursively sort the remaining stack
    sortStack(s);

    // Insert the removed element back into the sorted stack
    sortedInsert(s, topElement);
}

// Function to print the elements of the stack
void printStack(std::stack<int> s) {
    while (!s.empty()) {
        std::cout << s.top() << " ";
        s.pop();
    }
    std::cout << std::endl;
}

int main() {
    std::stack<int> s;
    s.push(3);
    s.push(5);
    s.push(1);
    s.push(4);
    s.push(2);

    std::cout << "Original stack: ";
    printStack(s);

    // Sort the stack
    sortStack(s);

    std::cout << "Sorted stack: ";
    printStack(s);

    return 0;
}
```

### Detailed Explanation

1. **sortedInsert Function**:
   - **Base Case**: If the stack is empty or the top element is smaller or equal to the new element, we insert the element onto the stack.
   - **Recursive Case**: If the top element is greater than the new element, we remove the top element and recursively call `sortedInsert` to insert the new element. After the recursive call, we push the removed element back onto the stack.

2. **sortStack Function**:
   - **Base Case**: If the stack is empty, we return.
   - **Recursive Case**: We remove the top element and recursively call `sortStack` to sort the remaining stack. After the recursive call, we use `sortedInsert` to insert the removed element back into the sorted stack.

3. **printStack Function**:
   - This function prints the elements of the stack from top to bottom. It makes a copy of the stack to avoid modifying the original stack while printing.

### Visualization of Sorting Process

**Initial Stack**:
```
Top -> 2 4 1 5 3
```

**Step-by-Step Sorting**:
1. Remove `2`, sort `{4, 1, 5, 3}`.
2. Remove `4`, sort `{1, 5, 3}`.
3. Remove `1`, sort `{5, 3}`.
4. Remove `5`, sort `{3}`.
5. Remove `3`, stack is now empty.
6. Insert `3` (base case), stack becomes `{3}`.
7. Insert `5` into `{3}`, stack becomes `{5, 3}`.
8. Insert `1` into `{5, 3}`, stack becomes `{5, 3, 1}`.
9. Insert `4` into `{5, 3, 1}`, stack becomes `{5, 4, 3, 1}`.
10. Insert `2` into `{5, 4, 3, 1}`, stack becomes `{5, 4, 3, 2, 1}`.

**Final Sorted Stack**:
```
Top -> 1 2 3 4 5
```

This approach effectively sorts the stack using recursion by breaking down the problem into smaller subproblems and building the sorted stack from the base case up.

If you have any further questions or need more details, feel free to ask!
