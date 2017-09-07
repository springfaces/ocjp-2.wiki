### An Array is an indexed collection of fixed no of homogenous data element.

### Limitations of Object arrays:

* Array are fixed in size. Once we create an array there is no chance of increasing or decreasing size based on our requirement, Hence, to use arrays we should know the size in advance, which may not be possible always.

* Arrays can hold homogenous data elements 
                   Student[] s = new Student[1000];
                    s[1] = new Student[];
                    s[2] = new Customer[]; gives you compiler error.

* But we can resolve this problem by usign Objec type arrays
                    Object[] a = new Object[1000];
                     a[0] = new Student[];
                     a[1] = new Customer[];
* Arrays concept is not built on some datastructure, hence readymade method support is not availabel for every requirement
  compulsary programmer is responsible to implement the logic.

* To resolve the above problems Sun people introduce collections concepts

# Advantages of collections over arrays:
 1. Collections are growable in nature. Hence based on our requirement we can increase or decrease the size
 2. Collections can hold both homogenous and heterogeneous objects
 3. Every collection class is implemented based on some datastructure hence readymademethod support is available for 
 requirement

* Performance point of view collections are not recommended to use this is the limitation of collections

# Differnece between Arrays and Collections:


***

       * Arrays are fixed in size
       * Collections are growable in nature 
***

       * Memory point of view array concept is not recommended to use
       * Memory point of view Collection concept is highly recommneded to use 

***
       * Performance point of view arrays concept is highly recommended to use
       * Performance point of view Collections is not recommended to use

***  
       * Arrays can hold only homogenous data elements
       * Collections can hold both homogenous and heterogenous object

***
       * There is no underlying data structues for arrays. Hence readymade method support is not available 
       * Underlying Datastructue is available for every collection class, hence redadymade method support is available

***
       * Arrays can be used to hold both premietive and Objects
       * Collections can be used to hold only objects but not premitives
***


# Collection

     * A group of individual objects as a single entity is called Collection

## Collection Framework
     * It defines several classes and interfaces, which can be used to represent a group of objects as a single entity.

# 9 Key interfaces of Collection framework
     * Collection
     * List
     * Set
     * SortedSet
     * NavigableSet
     * Queue
     * Map
     * SortedMap
     * NavigableMap         
