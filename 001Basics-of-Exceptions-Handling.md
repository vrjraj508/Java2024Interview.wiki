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