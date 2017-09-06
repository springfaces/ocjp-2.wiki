# Introduction

* Arrays are always safe with respect to type.

* For example if our program requirement is to add only String Objects then we can go for String[] for this array we can add only String type of Objects by mistake if we try adding any other type we will get compile time error.

     String [] s  = new String[600];

       s[0] = "raghu";
       s[1] = new Student();

* Hence in the case of arrays we can always give the grantee about the type of elements String[] array contains only string
Objects due to this arrays are always safe to use w.r.t type.

* But Collections are not safe to use w.r.t types for example if our program requirement is to hold String objects and if we are using arraylist by mistake if we are typing to add any other type to the list we won't get any compile time error but program may fail at run time.

