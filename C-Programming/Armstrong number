#include <stdio.h>

int main()
{
    int n, temp, rem, digits, sum, power;
    int i, j, count = 0;

    printf("Armstrong numbers between 1 and 5000 are:\n");

    for(n = 1; n <= 5000; n++)
    {
        temp = n;
        digits = 0;

        while(temp != 0)
        {
            digits++;
            temp = temp / 10;
        }

        temp = n;
        sum = 0;

        while(temp != 0)
        {
            rem = temp % 10;
            power = 1;

            for(j = 1; j <= digits; j++)
            {
                power = power * rem;
            }

            sum = sum + power;
            temp = temp / 10;
        }

        if(sum == n)
        {
            printf("%d ", n);
            count++;
        }
    }

    printf("\nTotal Armstrong numbers = %d", count);

    printf("\n-----------------------------\n");
    printf("Lab No.: 20(i), Name: Jeny Dangol, Roll No: 4, Section: B");

    return 0;
}
