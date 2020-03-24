    package com.yorbit.java.programming;

    import java.util.Arrays;

    /**
    * Program to check whether a given a list of integer numbers you need to find if the given number is prime number as well as it occurs in the Fibonacci series.
    * @author Prabhat
    * Date: Jan 03, 2020
    */
    public class FibonacciPrime {
	
	/**
	 * To check Fibonacci and prime for each item of input array 
	 * @param input int array
	 * @return
	 */
	public char[] checkFibonacciAndPrime(int[] input) {
		
		char[] result = new char[input.length];
		for (int i = 0; i < input.length; i++) {
			result[i] = checkPrime(input[i]) && checkFabonacci(input[i]) ? 'y' : 'n';
		}
		
		return result;
	}
	
	/**
	 * To check whether a number is prime or not
	 * @param num
	 * @return
	 */
	private boolean checkPrime(int num) {
		if(num == 1) {
			return false;
		}
		
		for (int i = 2; i <= Math.sqrt(num); i++) {
			if(num % i == 0) {
				return false;
			}
		}
		
		return true;
	}
	
	/**
	 * To check whether a number is Fibonacci or not
	 * @param num
	 * @return
	 */
	private boolean checkFabonacci(int num) {
		
		return isPerfectSquare(5*num*num-4) || isPerfectSquare(5*num*num+4);
	}
	
	/**
	 * To test whethere a number is perfect square or not
	 * @param num
	 * @return
	 */
	private boolean isPerfectSquare(int num) {
		
		int squareRoot = (int) Math.sqrt(num);
		return squareRoot*squareRoot == num;
	}

	public static void main(String[] args) {
		FibonacciPrime fibonacciPrime = new FibonacciPrime();
		//int[] input = {10, 3, 5, 4, 89};
		//int[] input = {5, 5, 10, 89, 1597};
		int[] input = {191, 233, 13, 144, 101};
		char[] result = fibonacciPrime.checkFibonacciAndPrime(input);
		System.out.println(Arrays.toString(result));
	}
    }
