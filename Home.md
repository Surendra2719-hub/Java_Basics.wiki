Welcome to the Java_Basics wiki!
package Notes.Collection;
import java.util.*;
public class Session1st {
	
/*
	 * ============================================================

	 *        INTRODUCTION TO JAVA COLLECTION FRAMEWORK

	 *        (java.util package)

	 * ============================================================
	 *
	 *
	 * -----------------------------
	 * WHAT IS A FRAMEWORK ?
	 * -----------------------------
	 * A Framework is a collection of predefined classes and interfaces
	 * that provides a ready-made structure to solve common problems.
	 *
	 * Simple meaning:
	 * A reusable code structure already designed for developers.
	 *
	 *
	 * -----------------------------
	 * WHAT IS A COLLECTION ?
	 * -----------------------------
	 * Collection = A group of objects stored together as a single unit.
	 *
	 * Example:
	 * - List of students
	 * - Collection of numbers
	 *
	 *
	 * -----------------------------
	 * WHY COLLECTION FRAMEWORK ?
	 * -----------------------------
	 *
	 * Initially, Java used Arrays to store multiple values.
	 *
	 * Limitations of Arrays:
	 *
	 * 1) Fixed size (cannot grow or shrink dynamically)
	 * 2) Difficult data handling
	 * 3) No built-in methods for sorting, searching, or easy iteration
	 *
	 * To overcome these issues, Java first introduced
	 * Legacy Classes in JDK 1.0.
	 *
	 *
	 * -----------------------------
	 * LEGACY CLASSES
	 * -----------------------------
	 * Legacy classes are older data structure classes introduced
	 * before the collection framework.
	 *
	 * Types of Legacy Classes:
	 *
	 * 1) java.util.Vector
	 * 2) java.util.Stack
	 * 3) java.util.Dictionary
	 * 4) java.util.Hashtable
	 * 5) java.util.Properties
	 *
	 * Drawbacks of Legacy Classes:
	 *
	 * - Heavy synchronization (performance issues)
	 * - Design was not consistent
	 * - Limited flexibility
	 *
	 * Because of these drawbacks, Java introduced the
	 * Collection Framework in JDK 1.2.
	 *
	 *
	 * -----------------------------
	 * COLLECTION FRAMEWORK
	 * -----------------------------
	 * Collection Framework provides standardized classes
	 * and interfaces to store and manipulate groups of objects.
	 *
	 *
	 * -----------------------------
	 * COLLECTION FRAMEWORK CONTAINS
	 * -----------------------------
	 *
	 * 1) Interfaces:
	 *    - java.util.List
	 *    - java.util.Set
	 *    - java.util.Queue
	 *    - java.util.Map
	 *
	 * 2) Classes:
	 *    - java.util.ArrayList
	 *    - java.util.LinkedList
	 *    - java.util.HashSet
	 *    - java.util.HashMap
	 *
	 * 3) Methods (via utility classes):
	 *    - Sorting
	 *    - Searching
	 *    - Iteration
	 *
	 *
	 * -----------------------------
	 * PURPOSE OF COLLECTION FRAMEWORK
	 * -----------------------------
	 *
	 * - Store multiple objects
	 * - Handle data dynamically
	 * - Reduce coding effort
	 * - Improve performance
	 * - Increase code reusability
	 *
	 *
	 * -----------------------------
	 * VECTOR CLASS (INTRODUCTION)
	 * -----------------------------
	 * Vector is a legacy class that later became part
	 * of the Collection Framework.
	 *
	 * java.util.Vector extends java.util.AbstractList
	 * and implements java.util.List interface.
	 *
	 * It also implements:
	 * - java.lang.Cloneable        (Marker Interface)
	 * - java.io.Serializable       (Marker Interface)
	 * - java.util.RandomAccess     (Marker Interface)
	 *
	 *
	 * ============================================================
	 



	package com.collectionframework;

	import java.util.Vector;

	class Hello {
	    // No toString() method overridden here
	}

	public class Practice {
	    public static void main(String[] args) {

	        Vector v = new Vector();
	        // Non-generic (raw) Vector -> allows heterogeneous elements
	        // Different data types can be stored because elements are treated as Object type.

	        v.addElement(12);        // Integer (auto-boxed from int)
	        v.addElement(12.4);      // Double (auto-boxed from double)
	        v.addElement(true);      // Boolean (auto-boxed from boolean)
	        v.addElement("StringS"); // String object

	        v.addElement(new Hello());
	        // When printing the Vector, toString() is called on each element.
	        // Since Hello class does NOT override toString(),
	        // default Object class toString() method is used.
	        // Format: packageName.ClassName@hashcode (hashcode in hexadecimal)

	        System.out.println(v);
	    }
	}


	*/

		public static void main(String[] args) {
			Vector<String> v = new Vector(); //Generic -->Homogeneious type Elements
			v.add("aa");
			v.add("bb");
			v.add("cc");
			v.add("dd");
			v.add("ee");
			//v.add(12); //Error becouse it is homogenious to string elements Int values cant be accessed
			v.add(null);
			System.out.println(v);
		}
	
	
}
