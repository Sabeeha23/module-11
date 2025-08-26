

# EXP NO:21 C PROGRAM TO CREATE A FUNCTION TO FIND THE GREATEST NUMBER
### Developed by : Sabeeha Shaik
### Register number : 212223230176
## Aim:
To write a C program to create a function to find the greatest number

## Algorithm:
1.	Include the necessary header #include <stdio.h>.
2.	Use a series of if and else if statements to compare the values and return the maximum among them.
3.	Declare variables n1, n2, n3, n4, and greater to store user input and the result.
4.	Use scanf to take four integers as input.
5.	Call the max_of_four function with the input integers and store the result in the greater variable
 
## Program:
```
#include <stdio.h>

int max_of_four(int a, int b, int c, int d) {
    int greatest = a;
    if(b > greatest) greatest = b;
    if(c > greatest) greatest = c;
    if(d > greatest) greatest = d;
    return greatest;
}

int main() {
    int n1, n2, n3, n4;
    scanf("%d %d %d %d", &n1, &n2, &n3, &n4);
    int greater = max_of_four(n1, n2, n3, n4);
    printf("%d\n", greater);
    return 0;
}
```

## Output:
<img width="365" height="150" alt="image" src="https://github.com/user-attachments/assets/944d99c8-e99c-41a9-b657-aadb6454b582" />


## Result:
Thus, the program  that create a function to find the greatest number is verified successfully.


 
# EXP NO:22 C PROGRAM TO PRINT THE MAXIMUM VALUES FOR THE AND, OR AND  XOR COMPARISONS
## Aim:
To write a C program to print the maximum values for the AND, OR and XOR comparisons

## Algorithm:
1.	Define a function calculate_the_max that takes two integers n and k as parameters.
2.	Declare variables a, o, and x to store the maximum values for AND, OR, and XOR operations, respectively.
3.	Use nested loops to iterate through pairs of integers (i, j) from 1 to n.
4.	Within the loops, check conditions for AND, OR, and XOR operations and update the corresponding maximum values (a, o, x).
5.	Declare variables n and k to store user input.
6.	Use scanf to take two integers as input.
7.	Call the calculate_the_max function with input values.
 
## Program:
```
#include <stdio.h>

void calculate_the_max(int n, int k) {
    int a = 0, o = 0, x = 0;
    for(int i = 1; i <= n; i++) {
        for(int j = i+1; j <= n; j++) {
            if((i & j) < k && (i & j) > a) a = i & j;
            if((i | j) < k && (i | j) > o) o = i | j;
            if((i ^ j) < k && (i ^ j) > x) x = i ^ j;
        }
    }
    printf("%d\n%d\n%d\n", a, o, x);
}

int main() {
    int n, k;
    scanf("%d %d", &n, &k);
    calculate_the_max(n, k);
    return 0;
}
```

## Output:
<img width="365" height="207" alt="image" src="https://github.com/user-attachments/assets/488c64b4-cfea-424e-9d58-b43b81fb3ba3" />


## Result:
Thus, the program to print the maximum values for the AND, OR and XOR comparisons
is verified successfully.


 
# EXP NO:23 C PROGRAM TO WRITE THE LOGIC FOR THE REQUESTS
## Aim:
To write a C program to write the logic for the requests

## Algorithm:
1.	Declare variables noshel and noque to store the number of shelves and the number of queries, respectively.
2.	Use scanf to take two integers as input for the number of shelves and queries.
3.	Declare a 2D array shelarr to represent shelves and books, and an array nobookarr to store the number of books on each shelf.
4.	Declare variables k and c to keep track of the book index and the total number of books.
5.	Use a for loop to iterate over the queries.
 
## Program:
```
#include <stdio.h>

int main() {
    int shelves, queries;
    printf("Enter number of shelves and queries: ");
    scanf("%d %d", &shelves, &queries);

    int shelfBooks[shelves][100];
    int bookCount[shelves];
    for(int i = 0; i < shelves; i++)
        bookCount[i] = 0;

    for(int q = 0; q < queries; q++) {
        int type;
        printf("Enter query type (1:add, 2:print book, 3:print count): ");
        scanf("%d", &type);

        if(type == 1) {
            int shelf, book;
            printf("Enter shelf index and book value: ");
            scanf("%d %d", &shelf, &book);
            shelfBooks[shelf][bookCount[shelf]] = book;
            bookCount[shelf]++;
        }
        else if(type == 2) {
            int shelf, index;
            printf("Enter shelf index and book index: ");
            scanf("%d %d", &shelf, &index);
            printf("Book value: %d\n", shelfBooks[shelf][index]);
        }
        else if(type == 3) {
            int shelf;
            printf("Enter shelf index: ");
            scanf("%d", &shelf);
            printf("Number of books: %d\n", bookCount[shelf]);
        }
    }

    return 0;
}

```

## Output:
<img width="813" height="422" alt="image" src="https://github.com/user-attachments/assets/559b13c6-1de0-4440-9ebc-c9b5078a6975" />



## Result:
Thus, the program to write the logic for the requests is verified successfully.


 
# EXP NO:24 C PROGRAM PRINT THE SUM OF THE INTEGERS IN THE ARRAY.
## Aim:
To write a C program print the sum of the integers in the array.

## Algorithm:
1.	Declare a variable n to store the number of integers.
2.	Use scanf to take an integer n as input.
3.	Declare an array a of size n to store the integers.
4.	Declare a variable sum and initialize it to zero.
5.	Use a for loop to iterate n times:
6.	Use scanf to input each integer and add it to the sum.
7.	Print the final sum using printf.



## Program:
```
#include <stdio.h>

int main() {
    int n, sum = 0;
    printf("Enter number of integers: ");
    scanf("%d", &n);

    int a[n];
    for(int i = 0; i < n; i++) {
        printf("Enter integer %d: ", i+1);
        scanf("%d", &a[i]);
        sum += a[i];
    }

    printf("Sum of integers: %d\n", sum);
    return 0;
}
```

## Output:
<img width="550" height="317" alt="image" src="https://github.com/user-attachments/assets/e184b20c-c625-4052-ae34-26d5711454b0" />


 


## Result:
Thus, the program prints the sum of the integers in the array is verified successfully.


 
# EXP NO 25: C PROGRAM TO COUNT THE NUMBER OF WORDS IN A      SENTENCE



## Aim:

To write a C program that counts the number of words in a given sentence.

## Algorithm:

1.	Input the sentence: Take a sentence from the user.
2.	Initialize a counter variable: This will keep track of the number of words.
3.	Process each character of the sentence:
o	Iterate through the sentence, checking each character.
o	If a character is not a space, it may belong to a word. If it's the first non-space character after a space or at the start, increment the word count.
4.	Handle spaces and punctuation: Skip over spaces, punctuation marks, and consider each word as a sequence of characters separated by spaces.
5.	Display the result: After processing the sentence, output the total word count.



## Program:
```
#include <stdio.h>
#include <ctype.h>

int main() {
    char sentence[200];
    int i = 0, words = 0, inWord = 0;

    printf("Enter a sentence: ");
    fgets(sentence, sizeof(sentence), stdin);

    while(sentence[i] != '\0') {
        if(!isspace(sentence[i])) {
            if(inWord == 0) {
                words++;
                inWord = 1;
            }
        } else {
            inWord = 0;
        }
        i++;
    }

    printf("Number of words: %d\n", words);
    return 0;
}
```

## Output:
<img width="577" height="212" alt="image" src="https://github.com/user-attachments/assets/b3b4b8ad-ec64-4205-9e96-7ce4d82b4f28" />




## Result:

Thus, the program that counts the number of words in a given sentence is verified 
successfully.
