# Ex19 Palindrome Check Using Deque
## DATE:08/12/2026
## AIM:
To design a program that checks whether a given message is a palindrome by removing all non-alphanumeric characters, converting all characters to lowercase, and using a deque data structure for comparison.

## Algorithm
1. Start the program.
2.Read the message and remove all non-alphanumeric characters.
3.Convert the message into lowercase and insert each character into a deque.
4.Remove and compare characters from the front and rear of the deque.
5.If all characters match, display "Palindrome"; otherwise display "Not Palindrome". 

## Program:
```
/*
Program to checks whether a given message is a palindrome by removing all non-alphanumeric characters.
Developed by:DHARSHINI.M 
RegisterNumber:  212225220025
*/
import java.util.*;

class PalindromeDeque {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        Deque<Character> deque = new ArrayDeque<>();

        System.out.print("Enter a message: ");
        String str = sc.nextLine();

        for (char ch : str.toCharArray()) {
            if (Character.isLetterOrDigit(ch)) {
                deque.addLast(Character.toLowerCase(ch));
            }
        }

        boolean palindrome = true;

        while (deque.size() > 1) {
            if (!deque.removeFirst().equals(deque.removeLast())) {
                palindrome = false;
                break;
            }
        }

        if (palindrome)
            System.out.println("The message is a Palindrome.");
        else
            System.out.println("The message is Not a Palindrome.");

        sc.close();
    }
}

```

## Output:

<img width="433" height="282" alt="image" src="https://github.com/user-attachments/assets/e36c3bda-13b2-4174-8123-beb25b6ad703" />



## Result:
The program successfully removes all non-alphanumeric characters, converts the text to lowercase, and uses a deque to efficiently compare characters from both ends. Hence, it determines whether the string is a palindrome.
