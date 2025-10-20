# Program-6A
C module 6
EX NO-6)A)a c program to read and display an array of any 2 integer elements
DATE:20/10/25
NAME:JADE ADRINA J
REF NO:25017000
AIM:TO Write a c program to read and display an array of any 2 integer elements
ALGORITHM:
1)Take a array as input from the user.2)iterate the array using for loop.3)print each element using the printf() function.
PROGRAM:
```
#include<stdio.h>
int main()
{
    int a,i;
    scanf("%d",&a);
    int arr[a];
    for(i=0;i<a;i++){
        scanf("%d",&arr[i]);
    }
    for(i=0;i<a;i++){
        printf("the elements are %d\n",arr[i]);
    }
}
```
OUTPUT:
<img width="810" height="349" alt="Screenshot 2025-10-20 090410" src="https://github.com/user-attachments/assets/e86ceaae-7ca0-49ec-9aac-a967b9e477bd" />
RESULT:
Thus, a c program to read and display an array of any 2 integer elements has been executed successfully.
