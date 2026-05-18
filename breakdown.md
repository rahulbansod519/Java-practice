Since 50 problems is a massive amount of content for a single message, we cannot do them all at once. If I did, the quality of explanations would drop, and the code would be truncated.

To ensure you actually **master** Java, we will follow a **Structured Roadmap**. I have divided the 50 problems into 6 progressive levels.

### The Master Plan: 50 Problems Roadmap

| Phase | Level | Focus Area | Problems |
| :--- | :--- | :--- | :--- |
| **1** | **The Foundation** | Syntax, Data Types, Operators, & Control Flow | 1–10 |
| **2** | **The Core (OOP)** | Classes, Objects, Inheritance, Polymorphism, Abstraction | 11–20 |
| **3** | **Data Handling** | Arrays, Strings, and Memory Management | 21–30 |
| **4** | **The Power Tools** | Exception Handling & Collections Framework | 31–40 |
| **5** | **Modern Java** | Generics, Lambda Expressions, and Streams API | 41–45 |
| **6** | **Advanced & Concurrency** | Multithreading, File I/O, and Design Patterns | 46–50 |

---

### How we will proceed:
1. I will provide problems in **batches of 5**.
2. Each problem will follow this strict format:
   * **The Concept:** A deep dive into the "Why."
   * **The Problem:** A clear task.
   * **The Solution:** Clean, industry-standard code.
   * **Complexity Analysis:** Time and Space complexity (essential for interviews).

---

# Phase 1: The Foundation (Problems 1–5)

### Problem 1: The Basic Arithmetic & Type Casting
**Concept:** Java is a **statically-typed** language. This means every variable must have a declared type. You must understand how different types (int, double, char) interact and the difference between *implicit* casting (widening) and *explicit* casting (narrowing).

**Problem:** Write a program that takes two integers and a double, performs addition, and then converts the final result into an integer (losing the decimal part).

**Solution:**
```java
public class Basics {
    public static void main(String[] args) {
        int a = 10;
        int b = 20;
        double c = 5.75;

        // Implicit casting: int + double = double
        double sum = a + b + c;
        System.out.println("Exact Sum: " + sum);

        // Explicit casting: (int) forces the double into an integer
        int truncatedSum = (int) sum;
        System.out.println("Truncated Sum: " + truncatedSum);
    }
}
```
**Complexity:** 
* Time: $O(1)$
* Space: $O(1)$

---

### Problem 2: Control Flow (The Decision Maker)
**Concept:** `if-else` statements and `switch` cases allow the program to branch. A `switch` is often more readable and faster than multiple `if-else` blocks when comparing a single variable against multiple constant values.

**Problem:** Create a "Grade Calculator." Input a score (0-100) and output a grade: A (90+), B (80-89), C (70-79), D (60-69), or F (below 60).

**Solution:**
```java
public class GradeSystem {
    public static void main(String[] args) {
        int score = 85;

        if (score >= 90) {
            System.out.println("Grade: A");
        } else if (score >= 80) {
            System.out.println("Grade: B");
        } else if (score >= 70) {
            System.out.println("Grade: C");
        } else if (score >= 60) {
            System.out.println("Grade: D");
        } else {
            System.out.println("Grade: F");
        }
    }
}
```
**Complexity:** 
* Time: $O(1)$
* Space: $O(1)$

---

### Problem 3: Loops (Iteration Logic)
**Concept:** Loops (`for`, `while`) are used to repeat a block of code. The `for` loop is best when you know the number of iterations; the `while` loop is best when you are waiting for a specific condition to be met.

**Problem:** Write a program to print the Fibonacci sequence up to $n$ terms. (Sequence: 0, 1, 1, 2, 3, 5, 8...).

**Solution:**
```java
public class Fibonacci {
    public static void main(String[] args) {
        int n = 10; // Number of terms
        int firstTerm = 0, secondTerm = 1;

        System.out.print("Fibonacci Series: ");

        for (int i = 1; i <= n; ++i) {
            System.out.print(firstTerm + ", ");

            // Compute the next term
            int nextTerm = firstTerm + secondTerm;
            firstTerm = secondTerm;
            secondTerm = nextTerm;
        }
    }
}
```
**Complexity:** 
* Time: $O(n)$
* Space: $O(1)$

---

### Problem 4: Prime Number Logic (Mathematical Logic)
**Concept:** This tests your ability to use nested logic and optimization. To check if a number is prime, you don't need to check all numbers up to $n$; you only need to check up to $\sqrt{n}$.

**Problem:** Check if a given number is Prime.

**Solution:**
```java
public class PrimeCheck {
    public static void main(String[] args) {
        int num = 29;
        boolean isPrime = true;

        if (num <= 1) {
            isPrime = false;
        } else {
            // Optimization: Loop only up to the square root of num
            for (int i = 2; i <= Math.sqrt(num); i++) {
                if (num % i == 0) {
                    isPrime = false;
                    break;
                }
            }
        }

        System.out.println(num + " is prime? " + isPrime);
    }
}
```
**Complexity:** 
* Time: $O(\sqrt{n})$
* Space: $O(1)$

---

### Problem 5: Array Manipulation (Memory Basics)
**Concept:** An array is a fixed-size data structure that stores elements of the same type in contiguous memory locations. Understanding how to traverse (loop through) an array is fundamental.

**Problem:** Find the largest and smallest element in an integer array.

**Solution:**
```java
public class ArrayMinMax {
    public static void main(String[] args) {
        int[] numbers = {12, 45, 2, 67, 34, 9, 88, 1};

        // Initialize with the first element
        int max = numbers[0];
        int min = numbers[0];

        for (int i = 1; i < numbers.length; i++) {
            if (numbers[i] > max) {
                max = numbers[i];
            }
            if (numbers[i] < min) {
                min = numbers[i];
            }
        }

        System.out.println("Largest: " + max);
        System.out.println("Smallest: " + min);
    }
}
```
**Complexity:** 
* Time: $O(n)$ (We visit each element once)
* Space: $O(1)$

---

### How to proceed from here:
1. **Complete these 5.** Type them out manually in an IDE (IntelliJ, Eclipse, or VS Code). **Do not copy-paste.**
2. **Test them** with different inputs (e.g., for Problem 4, try 1, 2, 15, 29).
3. **Tell me "Ready for Problems 6-10"** when you are done, and we will continue the journey!