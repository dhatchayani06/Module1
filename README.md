# Module1
# String Programs in C

## 1. Write a program to read a string and count the number of vowels using a separate function.

### Code
```c
#include <stdio.h>

void countVowels(char str[])
{
    int i, count = 0;

    for(i = 0; str[i] != '\0'; i++)
    {
        if(str[i]=='a' || str[i]=='e' || str[i]=='i' || str[i]=='o' || str[i]=='u' ||
           str[i]=='A' || str[i]=='E' || str[i]=='I' || str[i]=='O' || str[i]=='U')
        {
            count++;
        }
    }

    printf("Number of vowels = %d", count);
}

int main()
{
    char str[100];

    printf("Enter a string: ");
    scanf("%s", str);

    countVowels(str);

    return 0;
}
```

### Output
<img width="1920" height="996" alt="image" src="https://github.com/user-attachments/assets/7a5447af-fdbc-4a07-8753-d42ec3138ca4" />

## 2. Write a function to reverse a string without using library functions like strrev().

### Code
```c
#include <stdio.h>

void reverseString(char str[])
{
    int i, len = 0;
    char temp;

    while(str[len] != '\0')
    {
        len++;
    }

    for(i = 0; i < len/2; i++)
    {
        temp = str[i];
        str[i] = str[len-i-1];
        str[len-i-1] = temp;
    }

    printf("Reversed string: %s", str);
}

int main()
{
    char str[100];

    printf("Enter a string: ");
    scanf("%s", str);

    reverseString(str);

    return 0;
}
```

### Output
<img width="1920" height="983" alt="image" src="https://github.com/user-attachments/assets/364239e5-88a4-4c68-9735-49c07da52616" />

## 3. Write a program to check whether a given string is palindrome or not using functions.

### Code
```c
#include <stdio.h>

void palindrome(char str[])
{
    int i, len = 0, flag = 1;

    while(str[len] != '\0')
    {
        len++;
    }

    for(i = 0; i < len/2; i++)
    {
        if(str[i] != str[len-i-1])
        {
            flag = 0;
            break;
        }
    }

    if(flag)
        printf("Palindrome");
    else
        printf("Not a palindrome");
}

int main()
{
    char str[100];

    printf("Enter a string: ");
    scanf("%s", str);

    palindrome(str);

    return 0;
}
```

### Output
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/1c7e876b-4319-4fa4-95e4-e8cccb73070f" />

## 4. Write a function to calculate the length of a string manually.

### Code
```c
#include <stdio.h>

int stringLength(char str[])
{
    int len = 0;

    while(str[len] != '\0')
    {
        len++;
    }

    return len;
}

int main()
{
    char str[100];

    printf("Enter a string: ");
    scanf("%s", str);

    printf("Length of string = %d", stringLength(str));

    return 0;
}
```


### Output
<img width="1920" height="990" alt="image" src="https://github.com/user-attachments/assets/5cdde7c6-4b20-4d81-9316-75abfa8cf517" />


## 5. Write a function to count the number of words in a sentence.

### Code
```c
#include <stdio.h>

int countWords(char str[])
{
    int i, words = 1;

    for(i = 0; str[i] != '\0'; i++)
    {
        if(str[i] == ' ')
        {
            words++;
        }
    }

    return words;
}

int main()
{
    char str[100];

    printf("Enter a sentence: ");
    fgets(str, sizeof(str), stdin);

    printf("Number of words = %d", countWords(str));

    return 0;
}
```

### Output
<img width="1920" height="1061" alt="image" src="https://github.com/user-attachments/assets/ffbd112c-2c1b-4d71-8260-9e90f7b3a897" />


# Conclusion

These programs demonstrate the use of functions in C for performing various string operations such as counting vowels, reversing strings, checking palindrome, finding string length, and counting words in a sentence.



