#include<stdio.h>
int main()
{
    int num, i, reverse = 0, orginal, reminder;

    printf(" ENTER YOUR NUMBER: ");
    scanf("%d", &num);

    orginal = num;

    while (num != 0)
    {
        reminder = num % 10;
        reverse = reverse * 10 + reminder;
        num /= 10;
    }
        if (orginal == reverse)
    {
        printf(" %d is palindrome number", orginal);
    }
    else  
    {
        printf(" %d is not palindrome number", orginal);
    }

    return 0;
}
