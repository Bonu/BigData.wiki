#### Welcome to the BigData wiki!

##### MAP:
The MAP is the name of a higher-order function that applies a given function to each element of a list, returning a list of results in the same order. It is often called apply-to-all when considered in functional form.

The concept of a map is not limited to lists: it works for sequential containers, tree-like containers, or even abstract containers such as futures and promises.

##### FOLD:
In functional programming, fold (also termed reduce, accumulate, aggregate, compress, or inject) refers to a family of higher-order functions that analyze a recursive data structure and through use of a given combining operation, recombine the results of recursively processing its constituent parts, building up a return value. Typically, a fold is presented with a combining function, a top node of a data structure, and possibly some default values to be used under certain conditions. The fold then proceeds to combine elements of the data structure's hierarchy, using the function in a systematic way.

Folds are in a sense dual to unfolds, which take a seed value and apply a function corecursively to decide how to progressively construct a corecursive data structure, whereas a fold recursively breaks that structure down, replacing it with the results of applying a combining function at each node on its terminal values and the recursive results (catamorphism, versus anamorphism of unfolds).



Fold is used when you want to compute a single scalar value from a list. It takes a list of items, and a function that combines pairs of items into one. For example, if you had a list of integers, and you wanted to compute the sum, you could call fold with + as the argument. If you wanted the product, you could instead pass *. Another example would be concatenating a list of strings into one.
The difference between the foldl and foldr functions is the order of operations. If you have the list [1,2,3,4,5], and you fold it using subtraction, a left fold would give you ((((1-2)-3)-4)-5)=- while a right fold would give you (1-(2-(3-(4-5)))).
If the operation is associative, it does not matter which you use. Left fold is tail-recursive, so if you have the choice you probably want to use a left fold.


```
There are 3 types of implementation
 Linear folds
 Tree-like folds
 Folds for non-empty lists
```

There are 3 components in Map Fold algorithms:

1. Initial Value
2. Map - f(x)
3. Fold - g(x)

```
package Solution;

import java.util.HashMap;

public class MapFold {
	static HashMap<Integer,Integer> fibonacciList=new HashMap<Integer,Integer>();
	public static int f(int d)
	{
		fibonacciList.put(0, 0);
		fibonacciList.put(1, 1);
		int result1=0;
		int result2=0;

		if(d>=0)
		{
	             if (d == 0) return 0;
		     if (d <= 2) return 1;
		     if(fibonacciList.get(d)!=null)
		     {
		    	 return fibonacciList.get(d);
		   	 }
		     else
		     {
			      if(fibonacciList.get(d-1)!=null)
			      {
			    	 result1 = fibonacciList.get(d-1);
			      }
			      else
			      {
			    	 result1 =f(d-1);
			    	 fibonacciList.put(d-1, result1);
			      }
			      if(fibonacciList.get(d-2)!=null)
			      {
			    	 result2 = fibonacciList.get(d-2);
			    	
			      }
			      else
			      {
			    	 result2 =f(d-2);
			    	 fibonacciList.put(d-2, result2);
			      }
			     return result1 + result2;
				}
		  }
		else
			return 0;
	}
	
	//public static int f(int x){
		
	//	   return x  >  0 ?  x * f(x-1) : 1;   
	//}
	
	public static int g(int x, int factorialValue){
		
	      int factorialSum=0;
	      factorialSum += factorialValue;
          return factorialSum;
	}
	
	
	
	public static int isPrime(int n) {
		if (n < 2) return 0;
		for (int i = 2; i <= n / 2; i++) {
			if (n % i == 0) return 0;
		}
		return 1;
	}	
	
		
	public static void main(String[] args) {
		int[] a = {1, 2, 3, 4 , 5 , 6, 7, 8, 9, 10};
		int[] b = new int[a.length];
		int[] c = new int[a.length];
		
		for (int i = 0; i < a.length; i++){
			b[i] = f(a[i]);
		}
		
		int x = 0;
		for (int i = 0; i < a.length; i++){
			x = g(x, b[i]);
			c[i] = x;
		}
		for (int i = 0; i < a.length; i++)
			System.out.print("\t"+ a[i] + " ");
		System.out.println();
		for (int i = 0; i < a.length; i++)
			System.out.print("\t"+ b[i] + " ");
		System.out.println();
		for (int i = 0; i < a.length; i++)
			System.out.print("\t"+ c[i] + " ");
		System.out.println();		
	}
}
```

This is an important departure from functional programming: in a fold operation, the aggregation function g is a function of the intermediate value and the next item in the list—which means that values can be lazily generated and aggregation can begin as soon as values are available. In contrast, the reducer in MapReduce receives all values associated with the same key at once. However, it is possible to start copying intermediate key-value pairs over the network to the nodes running the reducers as soon as each mapper finishes—this is a common optimization and implemented in Hadoop.

#### References:

[References](References)



