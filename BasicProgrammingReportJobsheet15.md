# PRACTICE JOBSHEET 15 - 1D ARRAYS, 2D ARRAYS, AND FUNCTIONS

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Arrays_and_Functions-blue)
![Jobsheet](https://img.shields.io/badge/Jobsheet-15-success)
![Class](https://img.shields.io/badge/Class-TI__1I-purple)

## Student Identity

- **Name:** Raul Ibrahim Hernov
- **NIM:** 264107020258
- **Study Program:** D-IV Informatics Engineering
- **Class:** TI_1I
- **Attendance Number:** 25

---

## 1. OBJECTIVE

In this practicum, I learn:

1. How to review one-dimensional arrays, two-dimensional arrays, and functions in Java.
2. How to choose the right array (1D or 2D) for the needs of a case study.
3. How to separate program logic into functions that are called from `main`.

> [!WARNING]
> **Delete this box before submitting.** The outputs below come from the examples in the jobsheet and from my hand calculations. I have not run the programs yet. Run each program, then replace the output blocks with the real output or a screenshot.

---

## 2. ASSIGNMENTS

### 2.1 Assignment 1: Internet Speed Evaluation for One Customer

An internet provider tests the speed of one customer 5 times in a row (in Mbps). A value of 0 means the connection dropped, so that test failed. The program counts the failed tests, calculates the average speed of the successful tests only, and shows the status.

I use a **1D array** (`double[5]`), because there is only one customer and one row of test values.

#### 2.1.1 Program Code Java

The file name is `Internet25.java`.

```java
import java.util.Scanner;

public class Internet25 {

    public static double calculateAverage(double[] testResults, int failedCount) {
        double total = 0;
        int successCount = testResults.length - failedCount;

        for (double value : testResults) {
            total += value;
        }

        if (successCount == 0) {
            return 0;
        }
        return total / successCount;
    }

    public static String determineStatus(double average) {
        if (average >= 20) {
            return "ACCEPTABLE";
        }
        return "NOT ACCEPTABLE";
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        double[] testResults = new double[5];
        int failedCount = 0;

        for (int i = 0; i < 5; i++) {
            System.out.print("Test #" + (i + 1) + " (Mbps): ");
            testResults[i] = sc.nextDouble();
            if (testResults[i] == 0) {
                failedCount++;
            }
        }

        double average = calculateAverage(testResults, failedCount);
        String status = determineStatus(average);

        System.out.println("Failed tests: " + failedCount);
        System.out.println("Average of successful tests: " + average + " Mbps");
        System.out.println("Status: " + status);
        sc.close();
    }
}
```

How the program works:

- The `for` loop reads 5 values into the array and counts the values that are 0.
- `calculateAverage()` adds all the values. Zero does not change the total, so I divide by the number of **successful** tests (`length - failedCount`), not by 5.
- If all tests fail, `successCount` is 0. The function returns 0 and avoids division by zero.
- `determineStatus()` returns `ACCEPTABLE` when the average is 20 or more. Both functions are called from `main`.

#### 2.1.2 Execution Result / Screenshot Output

Example from the jobsheet (25, 0, 30, 20, 0):

```
Test #1 (Mbps): 25
Test #2 (Mbps): 0
Test #3 (Mbps): 30
Test #4 (Mbps): 20
Test #5 (Mbps): 0
Failed tests: 2
Average of successful tests: 25.0 Mbps
Status: ACCEPTABLE
```

Check: failed = 2, successful = 3, average = (25 + 30 + 20) / 3 = 25.0, and 25.0 >= 20, so the status is ACCEPTABLE.

Other tests:

```
Test #1 (Mbps): 10
Test #2 (Mbps): 15
Test #3 (Mbps): 0
Test #4 (Mbps): 12
Test #5 (Mbps): 18
Failed tests: 1
Average of successful tests: 13.75 Mbps
Status: NOT ACCEPTABLE
```

```
Test #1 (Mbps): 0
Test #2 (Mbps): 0
Test #3 (Mbps): 0
Test #4 (Mbps): 0
Test #5 (Mbps): 0
Failed tests: 5
Average of successful tests: 0.0 Mbps
Status: NOT ACCEPTABLE
```

| Test values | Failed | Average | Status |
|---|---|---|---|
| 25, 0, 30, 20, 0 | 2 | 25.0 | ACCEPTABLE |
| 10, 15, 0, 12, 18 | 1 | 13.75 | NOT ACCEPTABLE |
| 0, 0, 0, 0, 0 | 5 | 0.0 | NOT ACCEPTABLE |

---

### 2.2 Assignment 2: Work Hours Summary for Several Employees

The HR department wants to summarize the work hours of several employees for 5 days. The number of employees is entered first. Work hours must be 0 to 12. If the value is not valid, the program shows `Invalid hours, please try again!` and asks again for the same day.

I use a **2D array** (`int[employees][5]`), because the data has rows (employees) and columns (days). The names are in a separate `String[]` array.

#### 2.2.1 Program Code Java

The file name is `Employee_25.java`.

```java
import java.util.Scanner;

public class Employee_25 {

    public static int findMaxHours(int[] hours) {
        int max = hours[0];
        for (int h : hours) {
            if (h > max) {
                max = h;
            }
        }
        return max;
    }

    public static String determineOvertimeStatus(int totalHours) {
        if (totalHours > 40) {
            return "OVERTIME";
        }
        return "NO OVERTIME";
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Number of employees: ");
        int n = sc.nextInt();
        sc.nextLine();

        String[] names = new String[n];
        int[][] hours = new int[n][5];
        int[] dayTotals = new int[5];

        for (int i = 0; i < n; i++) {
            System.out.print("Name of employee #" + (i + 1) + ": ");
            names[i] = sc.nextLine();

            int total = 0;
            for (int d = 0; d < 5; d++) {
                int h;
                while (true) {
                    System.out.print("Hours day " + (d + 1) + ": ");
                    h = sc.nextInt();
                    if (h >= 0 && h <= 12) {
                        break;
                    }
                    System.out.println("Invalid hours, please try again!");
                }
                hours[i][d] = h;
                total += h;
                dayTotals[d] += h;
            }
            sc.nextLine(); // remove the rest of the line before the next name

            int maxHours = findMaxHours(hours[i]);
            String status = determineOvertimeStatus(total);

            System.out.println(names[i] + " -> total: " + total
                    + ", max in a day: " + maxHours + ", status: " + status);
            System.out.println();
        }

        System.out.println("Total hours per day:");
        int bestDay = 0;
        for (int d = 0; d < 5; d++) {
            System.out.println("Day " + (d + 1) + ": " + dayTotals[d]);
            if (dayTotals[d] > dayTotals[bestDay]) {
                bestDay = d;
            }
        }
        System.out.println("Highest total: day " + (bestDay + 1)
                + " (" + dayTotals[bestDay] + " hours)");
        sc.close();
    }
}
```

How the program works:

- `while (true)` with `break` repeats the question for the same day until the hours are between 0 and 12.
- `findMaxHours()` gets one row of the 2D array (`hours[i]`) and returns the biggest value.
- `determineOvertimeStatus()` gets the total hours. The status is `OVERTIME` only when the total is **more than** 40. Exactly 40 is `NO OVERTIME`.
- Every valid value is also added to `dayTotals[d]`, so the total of each day is ready after the last employee.
- `sc.nextLine()` after the last `nextInt()` of an employee removes the rest of the line. Without it, the next name would be read as an empty text.

#### 2.2.2 Execution Result / Screenshot Output

Data from the jobsheet:

| Row | Name | Day 1 | Day 2 | Day 3 | Day 4 | Day 5 |
|---|---|---|---|---|---|---|
| 0 | Sari | 8 | 9 | 10 | 8 | 9 |
| 1 | Joko | 7 | 8 | 8 | 6 | 8 |

```
Number of employees: 2
Name of employee #1: Sari
Hours day 1: 8
Hours day 2: 9
Hours day 3: 10
Hours day 4: 8
Hours day 5: 9
Sari -> total: 44, max in a day: 10, status: OVERTIME

Name of employee #2: Joko
Hours day 1: 7
Hours day 2: 8
Hours day 3: 8
Hours day 4: 6
Hours day 5: 8
Joko -> total: 37, max in a day: 8, status: NO OVERTIME

Total hours per day:
Day 1: 15
Day 2: 17
Day 3: 18
Day 4: 14
Day 5: 17
Highest total: day 3 (18 hours)
```

Check:

| Employee | Total | Max in a day | Status |
|---|---|---|---|
| Sari | 8 + 9 + 10 + 8 + 9 = 44 | 10 | OVERTIME (44 > 40) |
| Joko | 7 + 8 + 8 + 6 + 8 = 37 | 8 | NO OVERTIME |

The total of each day: day 1 = 8 + 7 = 15, day 2 = 9 + 8 = 17, day 3 = 10 + 8 = 18, day 4 = 8 + 6 = 14, day 5 = 9 + 8 = 17. The highest total is day 3 with 18 hours.

Test with invalid hours (the program asks again for the same day):

```
Hours day 1: 15
Invalid hours, please try again!
Hours day 1: -2
Invalid hours, please try again!
Hours day 1: 8
```

---

### 2.3 Assignment 3: Student Grade Summary Using Functions

A lecturer wants to summarize the final grades of the students in one class. The number of students is not fixed. After each student, the program asks `Add another student? (y/n):`. For each student, the program reads the name, the Quiz, Midterm, and Final Exam scores, and 5 Assignment scores (0 to 100, ask again if not valid).

The formula of the Final Grade (FG):

```
FG = 35% Quiz + 15% Midterm + 30% Final Exam + 20% average Assignment
```

The status is `PASS` if FG is more than 50, otherwise `FAIL`.

I use a **1D array** (`double[5]`) for the 5 assignment scores of each student. The number of students is not fixed, so I use a `do-while` loop and counters.

#### 2.3.1 Program Code Java

The file name is `StudentGrade25.java`.

```java
import java.util.Scanner;

public class StudentGrade25 {

    public static double calculateFinalGrade(double quiz, double midterm,
                                             double finalExam, double avgAssignment) {
        return 0.35 * quiz + 0.15 * midterm + 0.30 * finalExam + 0.20 * avgAssignment;
    }

    public static String determineStatus(double finalGrade) {
        if (finalGrade > 50) {
            return "PASS";
        }
        return "FAIL";
    }

    // Read a score from 0 to 100, ask again if it is not valid
    public static double readScore(Scanner sc, String label) {
        double score;
        while (true) {
            System.out.print(label + " (0-100): ");
            score = sc.nextDouble();
            sc.nextLine(); // remove the rest of the line
            if (score >= 0 && score <= 100) {
                break;
            }
            System.out.println("Invalid score, please try again!");
        }
        return score;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int studentCount = 0;
        int passCount = 0;
        int failCount = 0;
        String again;

        do {
            System.out.print("Student name: ");
            String name = sc.nextLine();

            double quiz = readScore(sc, "Quiz");
            double midterm = readScore(sc, "Midterm");
            double finalExam = readScore(sc, "Final Exam");

            double[] assignments = new double[5];
            double totalAssignment = 0;
            for (int i = 0; i < 5; i++) {
                assignments[i] = readScore(sc, "Assignment #" + (i + 1));
                totalAssignment += assignments[i];
            }
            double avgAssignment = totalAssignment / assignments.length;

            double finalGrade = calculateFinalGrade(quiz, midterm, finalExam, avgAssignment);
            String status = determineStatus(finalGrade);

            System.out.printf("%s -> FG: %.2f, status: %s%n", name, finalGrade, status);
            System.out.println();

            studentCount++;
            if (status.equals("PASS")) {
                passCount++;
            } else {
                failCount++;
            }

            System.out.print("Add another student? (y/n): ");
            again = sc.nextLine().trim();
        } while (again.equalsIgnoreCase("y"));

        System.out.println();
        System.out.println("Number of students: " + studentCount);
        System.out.println("Passed: " + passCount);
        System.out.println("Failed: " + failCount);
        sc.close();
    }
}
```

How the program works:

- `do-while` runs the block at least once and repeats while the answer is `y`. This fits a number of students that is not known at the start.
- `readScore()` does the 0 to 100 check in one place, so I do not repeat the validation loop for every score.
- `calculateFinalGrade()` and `determineStatus()` are called from `main`, as the jobsheet asks.
- The limit is `> 50`, not `>= 50`. So FG exactly 50 is `FAIL`.

#### 2.3.2 Execution Result / Screenshot Output

The student data below is my own test data.

| Student | Quiz | Midterm | Final | Assignments | Average Assignment | FG | Status |
|---|---|---|---|---|---|---|---|
| Rina | 80 | 70 | 90 | 80, 85, 90, 75, 70 | 80 | 28 + 10.5 + 27 + 16 = **81.50** | PASS |
| Budi | 40 | 50 | 45 | 40, 50, 45, 55, 60 | 50 | 14 + 7.5 + 13.5 + 10 = **45.00** | FAIL |

```
Student name: Rina
Quiz (0-100): 80
Midterm (0-100): 70
Final Exam (0-100): 90
Assignment #1 (0-100): 80
Assignment #2 (0-100): 85
Assignment #3 (0-100): 90
Assignment #4 (0-100): 75
Assignment #5 (0-100): 70
Rina -> FG: 81.50, status: PASS

Add another student? (y/n): y
Student name: Budi
Quiz (0-100): 40
Midterm (0-100): 50
Final Exam (0-100): 45
Assignment #1 (0-100): 40
Assignment #2 (0-100): 50
Assignment #3 (0-100): 45
Assignment #4 (0-100): 55
Assignment #5 (0-100): 60
Budi -> FG: 45.00, status: FAIL

Add another student? (y/n): n

Number of students: 2
Passed: 1
Failed: 1
```

Check for Rina: 0.35 x 80 = 28, 0.15 x 70 = 10.5, 0.30 x 90 = 27, 0.20 x 80 = 16. The sum is 81.5, which is more than 50, so PASS.

Check for Budi: 0.35 x 40 = 14, 0.15 x 50 = 7.5, 0.30 x 45 = 13.5, 0.20 x 50 = 10. The sum is 45, which is not more than 50, so FAIL.

Test with an invalid score (the program asks again):

```
Quiz (0-100): 120
Invalid score, please try again!
Quiz (0-100): 80
```

---

## 3. CONCLUSION

From this practicum, I learn that the type of array should follow the shape of the data. A 1D array fits one row of data, such as the test results of one customer or the assignment scores of one student. A 2D array fits data with rows and columns, such as employees and days.

I also learn that putting the logic into functions makes `main` shorter and easier to read. Each function does one job (`calculateAverage`, `determineStatus`, `findMaxHours`, `determineOvertimeStatus`, `calculateFinalGrade`), and I can check each one alone. Input validation with a loop keeps the data in the right range before the program uses it. Careful conditions, such as dividing by the number of successful tests and using `> 40` and `> 50`, also decide whether the result is correct.
