# Ex17 Reversing a String Using Stack Data Structure
## DATE:08/12/2026
## AIM:
To write a Java program that reverses an input string using a stack, without using built-in reverse functions.

## Algorithm
1.Start the program.
2.Read the input string from the user.
3.Push each character of the string into a stack.
4.Pop each character from the stack and form the reversed string.
5.Display the reversed string and stop the program. 
## Program:
```
/*
Program to reverses an input string using a stack
Developed by:DHARSHINI.M 
RegisterNumber:  21222522025
*/
import java.util.*;

class ReverseStringStack {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        Stack<Character> stack = new Stack<>();

        System.out.print("Enter a string: ");
        String str = sc.nextLine();

        for (int i = 0; i < str.length(); i++) {
            stack.push(str.charAt(i));
        }

        System.out.print("Reversed string: ");

        while (!stack.isEmpty()) {
            System.out.print(stack.pop());
        }

        sc.close();
    }
}

```

## Output:

<img width="381" height="285" alt="image" src="https://github.com/user-attachments/assets/d2843da0-32c4-4368-a13a-fd703d49a785" />


## Result:
Thus, the program successfully reverses the given string using a stack without relying on built-in reverse functions.
