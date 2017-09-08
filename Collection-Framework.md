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

* Collection: A group of individual objects as a single entity is called collection.
  * collection is an interface, can be used to represent a group of individual objects as a single entity where as 
  * Collections is an utitlity class, present in java.util package to define serverla utility methods for collections

*List: It is the child interface of the collection
  * If we want to represent a group of individual objects where insertion order is preserved and duplicates are allowed.
    Then we should go for List.

                 List ------------->ArrayList
                     |_________________ LinkedList
                     |__________________Vector -----> Stack


  * Vector and Stack are reengineered in 1.2 version to fit into Collectionframe work

## Set
* It is the child of collection
* If we want to represent a group of individual Object where duplicates are not allowed and insertion order is not preserved 
             collection ------------> set ---------------> HashSet----->LinkedHashSet

## SortedSet 
 * It is the child interface of set
 * If we want ot represent a gorup of individual objects, according to some sorting order then we shold go for sortedset
 
## NavigableSet
 * It is child interfacde of SortedSet to provide serveral method for navigation purposes
 * It is introduced in 1.6

               collection ----> set---> sortedset-----> navigableset----> Treeset

## Queue: 
  * It is the child interface of collection
  * if we want to represent a group of individual objects prior to processin then we should go for queue

    collection -----------queue -----------------priorityqueue
                            |
                            |
                            |--------------------BlockingQueue
                                                      |--------------------priorityBlockingqueue
                                                      |--------------------linkedblocking queue
 

 * All the above interfaces colleciton list set sortedset navigable set queue ment for representing a gorup of individual objects
 * If we want to represent a goup of objects are key pair then we should go for Map


## Map:
 * If we want to represent a group of objects as key-value pair then we should go for Map
 * Both key and value are objects only 
 * duplicate key are not allowed but duplicate values are allowed

 map (hasmap--hashtable, Identityhashmap, weakhashmap, hashtable, sortedmap navigablemap sortedmap, treemap.



### Collection Framework
* collectin (i) : 
   * If you want to represent a group of individual objects as a single entity then we should go for collections
   * collection interface defines the most common method which can be applied for any collection object
   * the following is the list of mehtods present in the collection interface
        * boolean add(Object o)
        * boolean addAll(Collection c)
        * boolean remove(Object o)
        * boolean removeAll(Collection c)
        * boolean retianAll(Collection c)
        * void clear()
        * boolean isEmpty()
        * int size()
        * boolean contains(Object o)
        * boolean contiansAll(Colleciton c)
        * Object[] toArray()
        * Iterator iterator()

## List 
 * List is the child interface of collection
 * If we want to represent a group of individual objects where duplicates are allowed and insertion order is preserved
 * Insertion order is preserved by means of index
 * we can differenitate duplicate object by using index. Hence index plays a very important role in List.
 *  List interface defines following methods
             * boolean add(int index, Object o)
             * boolean addAll(int index, Colleciton c)
             * Object remove(int index)
             * Object get(int index)
             * object set(int index, Object new)
             * int indexOf(Object o)
             * int lastIndexOf(Object o)
             * ListIterator listIterator()
     * List contians classes ArrayList, VectorList, Stack  

## ArrayList
