# Data Type In Java
## In Java There are Two Types of data type.
### 1. Premetive      2. Non _Premitive
#Premitive Data Types
| Data Type | Size  | Description|
|-----------|-------|-------------|
 | 1.byte    | 1byte | Stores whole numbers from -128 to 127          |
 | 2.short   | 2byte | Stores whole numbers from -32,768 to 32,767  |
 | 3.int     | 4byte | Stores whole numbers from -2,147,483,648 to 2,147,483,647  |
 | 4.long    | 8byte | Stores whole numbers from -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807  |
 | 5.float   | 4byte | Stores fractional numbers. Sufficient for storing 6 to 7 decimal digits  |
 | 6.double  | 8byte | Stores fractional numbers. Sufficient for storing 15 decimal digits  |
 | 7.boolean | 1bit  | Stores true or false values  |
 |8.char    | 2byte | Stores a single character/letter or ASCII values  |
### Primitive number types are divided into two groups:
**Integer types** stores whole numbers, positive or negative (such as 123 or -456), without decimals. Valid types are **byte**, **short**, **int** and **long**. Which type you should use, depends on the numeric value.
## Example:-
          `import java.util.*;
           class Main{
              public static void main(String args[])
              {
                 byte a=10;
                 short b=100;
                 int c=120000;
                 long d=10000000;
                 System.out.println("Display Numbers");   //use to display statement on screen
                 System.out.println(a);     //extract value of a and display on screen.
                 System.out.println(b);
                 System.out.println(c);
                 System.out.println(d);
              }
          }`
## Takking User input using Scanner Class.
   To take user input firstly create object of Scanner class and then accept user input using Scanner object.
## Scanner Class Contain bellow method as.
| Method Name             | Use of Method Description                                    |
| ----------------- | ------------------------------------------------------------------ |
|  nextShort()   |Use to accept short input from user     |
|  nextByte()    |Use to accept byte input from user     |
|  nextInt()    |Use to accept integer input from user     |
|  nextLong()    |Use to accept long input from user     |
|  nextFloat()    |Use to accept floating input from user     |
|  nextDouble()    |Use to accept double input from user     |
|  nextChar()    | Use to accept character input from user    |
|  nextBoolean()    |Accept boolean input true or false     |
## For Example
      `import java.util.*;
       class UserInput
       {
           public static void main(String args[])
           {
               Scanner sc=new Scanner(System.in);    //create scanner object as sc.
               int a=sc.nextInt();     //accept user input using scanner object
               int b=sc.nextInt();
               int sum=a+b;        //perform addition of two number.
               System.out.println("Addition of two number is "+sum);   //display summesion on screen. 
           }
       }`
### Booleans
A boolean data type is declared with the boolean keyword and can only take the values true or false
### Characters
The char data type is used to store a single character. The character must be surrounded by single quotes, like 'A' or 'c'

**Floating point types** represents numbers with a fractional part, containing one or more decimals. There are two types: **float** and **double**.