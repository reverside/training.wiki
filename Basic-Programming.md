# Basic Programming

### Objective
This level is to ensure that a candidate the necessary programming & problem solving skills. It does not matter which language he/she is comfortable with , but he/she should be able to understand a problem and should be able to write necessary logic using any programming language to solve the problem .

##### Candidate must be comfortable with the followings :

* function
* variable
* condition
* iteration 

### Rules:
##### Write Pseudo Code :
Pseudocode is an informal way of programming description that does not require any strict programming language syntax. It is used for creating an outline or a rough draft of a program. So you can write pseudo code, matching to the programming language you are comfortable with. Syntax could be wrong , but logic should be correct.  No IDE shoud be used, Use pen/paper or any text editor to write code.

##### Write Just Method :
You should only write a method for each exerise. It should not be the main method. Someone should be able to pass data to the method to check the behaviour of the method. Test data should not be hardcoded inside the method. 
```
void add() { //Not allowed as this logic will work only for test data 5 & 6
  int a = 5;
  int b = 6;
  print(a+b)
}

public static void main(String args[]){ // Not allowed as this method can not be reusable
   int c = args[0] + args[1];
   print(c)
}
```
##### Don't Use Built-in Method or Library
Do not use any native or thrid party library unless mentioned. Objective of this test is to ensure you have a good control over programming, so do not use any built in function or lib
```
int[] sortNumbers(int[] numbers){
    Array.sort(numbers); // Not allowed, rather loop through the array to sort them
}
```
##### Assume Given Class is Complete
When a class is given to you , either assume that the properties are public or have getters/setters for the properties.

```
 class Person {
    String name;
 }

 Person p = new Person();

 // Either of the below will be correct
 p.name = "reverside";
 print(p.name);
 or 
 p.setName("reverside");
 print(p.getName());
```

###### example:
Exercise :
 
Write a program to add any two numbers

Progarm :
```
int add(int num1, int num2) {
    return num1 + num2;
}
```
### Exercises:
* Find largest number among 3 numbers 
* Print numbers from 1 to N , but if number is multiple of 3 it must print FIZZ and if multiple of 5, it must print BUZZ. But if it is multiple of both 3 and 5 it muct print FIZZBUZZ.
* Find if a number exists in an array of numbers
* Reverse a string without using any built-in function

Given :
``` 
class Student { 
    int rollNumber; 
    long score; 
    String subject; 
}
```
* Find the 2nd topper from an array of students
* Find number of students for each subject from an array of students
* Find the toppers in each subject from an array of students
* Sort an array of students in an ascending order based on their roll number
