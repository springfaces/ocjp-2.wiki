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
erro

