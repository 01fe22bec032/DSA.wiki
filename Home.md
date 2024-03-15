Welcome to the DSA wiki!

 
#include <stdio.h>
 
//main function
int main() 
{
    //print Hello World
    printf("Hello World");
 
    return 0;
}

Odd even
#include <stdio.h>

void main() 

{

    int n;

    printf("Enter a number: ");

    scanf("%d", &n);

 

    if(n % 2 == 0)

        printf("%d is even number.", n);

    else

        printf("%d is odd number.", n);

}
Positive or Negative
    #include <stdio.h>

     

    void main()

    {

        int number;

     

        printf("Enter a number \n");

        scanf("%d", &number);

        if (number >= 0)

            printf("%d is a positive number \n", number);

        else

            printf("%d is a negative number \n", number);

    }

Largest of 3
#include <stdio.h>

 

int main()

{

    int a, b, c;

    printf("Enter three numbers: \na: ");

    scanf("%d", &a);

    printf("b: ");

    scanf("%d", &b);

    printf("c: ");

    scanf("%d", &c);

    if (a > b && a > c)

        printf("Biggest number is %d", a);

    if (b > a && b > c)

        printf("Biggest number is %d", b);

    if (c > a && c > b)

        printf("Biggest number is %d", c);

    return 0;

}
Add 2
#include <stdio.h>

 

int main()

{

    int a,b;

    printf("Enter Two Numbers: ");

 

    //Input Two Numbers

    scanf("%d %d",&a,&b);

    int sum=a+b;

 

    //print sum

    printf("Sum of %d and %d is: %d ",a,b,sum);

 

    return 0;

}
Armstrong
#include <stdio.h>
#include <math.h> // header file for pow() function
 
void main()
{
    int number, sum = 0, rem = 0, cube = 0, temp;
 
    printf ("Enter a number:");
    scanf("%d", &number);
    temp = number;
    while (number != 0)  // loop will continue until the number is not 0.
    {
        rem = number % 10;  // This will calculate the last digit of the number.
        cube = pow(rem, 3); // The cube of the last digit will be calculated here.
        sum = sum + cube;
        number = number / 10; // Now our least significant bit of the number be removed.
    }
    if (sum == temp)
        printf ("The given number is an Armstrong number");
    else
        printf ("The given number is not an Armstrong number");
}
#include <stdio.h>
 
int product(int, int);
 
int main()
{
    int a, b, result;
 
    printf("Enter two numbers to find their product: ");
    scanf("%d%d", &a, &b);
    result = product(a, b);
    printf("Product of %d and %d is %d\n", a, b, result);
    return 0;
}
 
int product(int a, int b)
{
    if (a < b)
    {
        return product(b, a);
    }
    else if (b != 0)
    {
        return (a + product(a, b - 1));
    }
    else
    {
        return 0;
    }
}