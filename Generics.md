# Introduction

* Arrays are always safe with respect to type.

* For example if our program requirement is to add only String Objects then we can go for String[] for this array we can add only String type of Objects by mistake if we try adding any other type we will get compile time error.

     String [] s  = new String[600];

       s[0] = "raghu";
       s[1] = new Student();

* Hence in the case of arrays we can always give the grantee about the type of elements String[] array contains only string
Objects due to this arrays are always safe to use w.r.t type.

* But Collections are not safe to use w.r.t types for example if our program requirement is to hold String objects and if we are using arraylist by mistake if we are typing to add any other type to the list we won't get any compile time error but program may fail at run time.

* case 2: In the case of array at the time of retrieval it it not required to perform anytype casting.
But in the case of collections at the time of retrieval compulsory we should perform typecasting otherwise we will get compile time error.
 
* Hence in the case of collections typecasting is mandatory which is a bigger headache to the program
To Overcome the above problems of collections Type safe and type cast

* To Overcome the above problem of collections sun people introduced generics concepts the main objective of generics are 
    1. To provide type saftey to the collections so that they can hold only a particular type of objects
   
    2. To resolve type casting problems
 
    ex: to hold only string type of objects a generic version of arraylist we can declare as follows
                     ArrayList<String>  l = new ArrayList<String>();
   * At the time of retrieval it is not required to perform any type casting.

   * Usage of parent class reference to hold child class object is considered as polymorphism
   * Polymorphism concept is applicable only for base type but not for parameter ypes 


    for parameter type we can use on ly class or interface name we can't use primitive type usage leads to compile tikme
error

## Generic - classes

* Until 1.4 v a non Generic version of arraylits class is declared as follows

 ex: class ArrayList { add(Object o); Object get(int index); }

The argument to the add () method is object, hence we can add any type of object due to this we are not getting type safty 

The return type of get() method is Object hence at that time of retrieval its must to perform type casting


But in 1.5 V a Generic version of arraylist is declared as follows

  class ArrayList<T> { add<T t>  T get(int index) } 

For Example to hold only String type of object we have to create Generic Version of Arraylist Object as follows 
  Array List<String> l = new Array List<String>();

For this requirement the corresponding loaded version of Array list class is 
  class Array List< String>  {
    add(String s) ;
    String get(int index)
}

add method can take string as argument hence we can add only string type of objects by mistake if we are trying to add any 
other type we will get Compile time error we are getting type safety

The return type of get() method is string hence at the time of retrieval we can assign directly to the String type variable it is not required to perform any type casting 

The Generic we are associating a type parameter to the classes such type of parameter classes are called generic classes

Bounded Types:

We can bound the type parameter for a particular range by using extends keywords

class Test<T> { } 

As the type parameter we can pass any type hence it is unbounded type

As the type parameter we can pass either number type or its child classes it is bounded type.

 class Test<T extends Number> 
We can't bound type parameter by using implements and super keyword 

Generic method vs Wild Card character ?
m1(ArrayList<String> l)
this method is applicable for Array-list<String> 
with in the method we can add String type objects and null to the list if we are tyring to add any other type 
we will get compile time error 
      m1(ArrayList<string> l)
       l.add("a");
       l.add(null);
       l.add(10);
m1(Array-list<? extends x> l)
we can call this method by passing array-list of any type
if x is a class then we can call this method by passing array-list of either x or its child type
if x is an interface then we can call this method by passing array-list of either x type or its implementation class.
In this case also we can't add anytype of element to the list except null

Communication with the non-generic code
To provide compatibility with old version sun people provided the concept of generics in very few areas 

Generic concepts is applicable only at compile time to provide type safety to resolve type casting problems
at run time there is no such type of concept hence the following declarationare equal 






