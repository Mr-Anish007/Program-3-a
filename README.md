# Program-3-a
## C-Module 3
## EX_NO-03)a)-Function
### Date: 19-10-2025
### Name: Anish D
### Register Number:25010086
## AIM:
Write a C program for a function that accepts two numbers to calculate the sum and return the total number of carries.
## ALGORITHM:
1. Start the program.
2. Declare three integer variables: num1, num2, sum, and carry. Initialize sum and carry to 0.
3. Read two integer values (num1 and num2) from the user using scanf.
4. Use a for loop that continues as long as num1 > 0 or num2 > 0:
 
    a. Add the last digits of num1 and num2 and store in sum.

    b. If sum is greater than or equal to 10, increment carry by 1.

    c. Remove the last digit from num1 and num2 by dividing each by 10.

6. After the loop ends, print the value of carry.
7. End the program.

## PROGRAM:
```
#include<stdio.h>
int main()
{
    int num1,num2,sum=0,carry=0;
    scanf("%d%d",&num1,&num2);
    for(int i=0;num1>0||num2>0;i++){
        sum=(num1%10)+(num2%10);
        if(sum>=10)
        {
            carry+=1;
        }
        num1/=10;
        num2/=10;
    }
    printf("%d",carry);
}
```
## OUTPUT:
<img width="851" height="395" alt="image" src="https://github.com/user-attachments/assets/e956889f-2fcc-4eed-8cbc-3bc1a0cb6c4a" />

## RESULT:
Thus the program for a function that accepts two numbers to calculate the sum and return the total number of carries has been executed successfully
