# Basics of Exceptions

## What are Java Exceptions?

In Java, Exception is an unwanted or unexpected event, which occurs during the execution of a program, i.e. at run time, that disrupts the normal flow of the program’s instructions. Exceptions can be caught and handled by the program. When an exception occurs within a method, it creates an object. This object is called the exception object. It contains information about the exception, such as the name and description of the exception and the state of the program when the exception occurred.

* Major reasons why an exception Occurs
* Invalid user input
* Device failure
* Loss of network connection
* Physical limitations (out-of-disk memory)
* Code errors
* Opening an unavailable file

### Exception Categorization

![image](https://github.com/vrjraj508/Java2024Interview/assets/28989453/80b05369-7d9e-41a9-87a8-4406dc18e906)



Errors represent irrecoverable conditions such as Java virtual machine (JVM) running out of memory, memory leaks, stack overflow errors, library incompatibility, infinite recursion, etc. Errors are usually beyond the control of the programmer, and we should not try to handle errors.

## Here we are going to learn about the basics of exception handling. As we can see in this program how we are creating exceptions and using them.

![image](https://github.com/vrjraj508/Java2024Interview/assets/28989453/403feef8-dde1-4bc6-9557-a4c5824bdfe7)

![image](https://github.com/vrjraj508/Java2024Interview/assets/28989453/48641891-2f45-480b-a1e8-7de1963d3f07)

# How Does JVM Handle an Exception?
Default Exception Handling: Whenever inside a method, if an exception has occurred, the method creates an Object known as an Exception Object and hands it off to the run-time system(JVM). The exception object contains the name and description of the exception and the current state of the program where the exception has occurred. Creating the Exception Object and handling it in the run-time system is called throwing an Exception. There might be a list of the methods that had been called to get to the method where an exception occurred. This ordered list of methods is called Call Stack. Now the following procedure will happen. 

The run-time system searches the call stack to find the method that contains a block of code that can handle the occurred exception. The block of the code is called an Exception handler.
The run-time system starts searching from the method in which the exception occurred and proceeds through the call stack in the reverse order in which methods were called.

If it finds an appropriate handler, then it passes the occurred exception to it. An appropriate handler means the type of exception object thrown matches the type of exception object it can handle.
If the run-time system searches all the methods on the call stack and couldn’t have found the appropriate handler, then the run-time system handover the Exception Object to the default exception handler, which is part of the run-time system. This handler prints the exception information in the following format and terminates the program abnormally.

![How JVM Handles Excpetion](https://github.com/vrjraj508/Java2024Interview/assets/28989453/76b30c41-2107-4553-8e35-c21f40f1eb04)

**Code Snippets that shows us examples of Various exceptions**

### Example 1:  Use An Exception 

```java
package com.basics.exceptions;
public class Exception01Basics {
    public static void main(String[] args) {
        try{
            int num = 345/0;
        }catch(ArrayIndexOutOfBoundsException e){
            e.printStackTrace();
        }   
        System.out.println("Rest of the code exist here");
    }
}

```

### Example 2:  Use An Exception 

```java

//Exception can be used to maintain the continuity of code and enables the code 
//To maintain the flow of the program even if it malfunctions
public class JavaExceptionExample{  
  public static void main(String args[]){  
   try{  
      //code that may raise exception  
      int data=100/0;  
   }catch(ArithmeticException e){System.out.println(e);}  
   //rest code of the program   
   System.out.println("rest of the code...");  
  }  
}  

```

# Creating User Defined Exceptions

Here in this program we are creating a user defined exception with a java exception called ArrayOutOFIndex Exception. We can see howe we can throw a user defined exception and get the output.

```java

// Java program to demonstrate user defined exception 

// This program throws an exception whenever balance 
// amount is below Rs 1000 
class MyException extends Exception 
{ 
	//store account information 
	private static int accno[] = {1001, 1002, 1003, 1004}; 

	private static String name[] = 
				{"Nish", "Shubh", "Sush", "Abhi", "Akash"}; 

	private static double bal[] = 
		{10000.00, 12000.00, 5600.0, 999.00, 1100.55}; 

	// default constructor 
	MyException() { } 

	// parameterized constructor 
	MyException(String str) { super(str); } 

	// write main() 
	public static void main(String[] args) 
	{ 
		try { 
			// display the heading for the table 
			System.out.println("ACCNO" + "\t" + "CUSTOMER" + 
										"\t" + "BALANCE"); 

			// display the actual account information 
			for (int i = 0; i < 5 ; i++) 
			{ 
				System.out.println(accno[i] + "\t" + name[i] + 
											"\t" + bal[i]); 

				// display own exception if balance < 1000 
				if (bal[i] < 1000) 
				{ 
					MyException me = 
					new MyException("Balance is less than 1000"); 
					throw me; 
				} 
			} 
		} //end of try 

		catch (MyException e) { 
			e.printStackTrace(); 
		} 
	} 
} 


```

### Output

![image](https://github.com/vrjraj508/Java2024Interview/assets/28989453/f1d061aa-cf9e-4fc0-9549-ada9d02e08e3)
