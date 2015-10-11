**What is Immutable:**

An object is consider immutable if its state can not change after it is constructed.
Immutable object are particularly useful in concurrent apllication.Since they can not change state,
they can not be corrupted by thread interference or observed in an incosisrance state.
1: State of immutable object can not be modified after construct
2: All field of immutable class should be final.
3: Object must be properly construct object refrence must not leak during construction process.



int length:  Returns the length of this string.
Boolean endWith: Test if this string end with spesifix suffix.
String replaceAll: Replace each substring of this string that matches 
                 the given regular expression with the given replacement.



**What is mutable?**

Mutable object have fields can be changed after it is created

Example:

Class Program

{

public static void main(string[] args)

{

String str="HALLO";
System.out.println(str);
String str1=str.toLower();
System.out.println(str1);

}