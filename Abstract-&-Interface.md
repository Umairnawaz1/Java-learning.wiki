**What is Abstract?**

A class must be declear abstract when it has one or more abstract mathod.
A mathod is declared abstract when it has a method heading, but no body – 
which means that an abstract method has no implementation code inside curly braces like normal methods do

Abstract class can have abstrat and non abstract mathod.

Astract class does not multiple inheritance.

Abstract class can have final,non final,static,and non static veriable.

Abstract class can have static mathod,main mathod and constructor.

Abstract class can extand only one abstract clas.

Abstract class can have protected,public and public abstract mathod.

**Example:**

public abstract class Shape
{

public abstract void draw();

}

**What is interface?**

Interface can extand any number of interfaces at a time.

Interface can extand only form an interfaces.

Interface can have only abstract method.

A class can implement any number of interface.

Interface can not have static method,main method or constructor.

The interface keyword is used to declear interface

**Example:**

Public interface Drawable{
  
    void draw();

}