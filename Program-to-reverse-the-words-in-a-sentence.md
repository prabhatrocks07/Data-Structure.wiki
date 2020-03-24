    package com.yorbit.java.programming;

    /**
    * Program to reverse the words in a sentence
    * @author M1025175
    * Date Jan 6, 2020
    */
     public class ReverseWordOfSentence {
	
	/**
	 * Method which accepts a input string and perform the logic to reverse the words of a sentence
	 * @param input
	 * @return
	 */
	public String reverseWords(String input) {
		String[] words = input.split(" ");
		StringBuilder sb = new StringBuilder();
		
		for (int i = 0; i < words.length; i++) {
			sb.append(reverseString(words[i]));
			
			if(i < words.length-1) {
				sb.append(" ");
			}
		}
		
		return sb.toString();
	}
	
	/**
	 * Reverse only alphabetic characters and skip for non-alphabetic characters 
	 * @param str
	 * @return
	 */
	private String reverseString (String str) {
		char[] ch = str.toCharArray();
		
		for (int i = str.length() -1, j = 0; j < i;) {
			if(!Character.isAlphabetic(str.charAt(j))) {
				j++;
			} else if(!Character.isAlphabetic(str.charAt(i))){
				i--;
			} else {
				char tmp = ch[j];
				ch[j] = ch[i];
				ch[i] = tmp;
				j++;
				i--;
			}
		}
		
		return new String(ch);
	}
	
	public static void main(String[] args) {
		ReverseWordOfSentence rev = new ReverseWordOfSentence();
		String input = "1 cup of hot coffee costs 8.00, whereas cold coffee costs 45.00.";
		//String input = "It Costs 25000rs for 1 LCD Projector.";
		//String input = "8990.33";
		System.out.println(rev.reverseWords(input));
	}
   }