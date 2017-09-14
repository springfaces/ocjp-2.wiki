* Collection framework
* An Array is an indexed collection of fixed no of homogenous data elements.

* Limitations of Object arrays: 
  * arrays are ifxed in size ie once we created an array there is no chance of increasing or decreasing size based on our requriement hence to use arrays concept compulsary we should know the size in advanc, which may not be possible always.

* Array can hold only homogenours data elements 

## Arrays

* Arrays are fixed in size 
* Memory point of view array concept is not recommended to use
* performance point of view arrays concept is highly recommende to use 
* Arrays can hold only honogenous data elements
* There is no underlying data structures for arrays hence readymed method support is not available

## Collections

* Collections are growable in nature
* Memory point of view collections concept is highly recommended to use
* Performance point of view colections is not recommended to use
* Collections can hold both homogenous and heterogenous objects
* Underlying ds is abvailable for every collectoin class hence ready made mehtod support is availabe


**A group of individual objects as a single entity is called collection**

* It defines severalk classes and interfaces, which can be used to represent a group of objects as a single entity.

**9 Key interfaces of collection framework**
* Collection interface is a root interface of collection framework.
* Colection interfaces deinfes the most common method which can be applicalbe for any collection object
* Collections is a class, Collection is an interface

## List: 
 * It is the child interface of collection
 * If we want to represent a group of individual objects where insertion order is preserved and duplicates are allowed then we should go for list
 collection - - -- - > list-> Arraylist, LinkedList, Vector.
                        ArrayList ---- > LinkedList
                        Vector --------> Stack
*  Vector and stack classes are reenginered in 1.2 version to fit into collection framework.


