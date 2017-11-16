    public class BinarySearch {

	public static void main(String[] args) {
		Integer[] arr = new Integer[]{11, 33, 44, 55, 66, 90};
		int value = 90;
		binarySearch(arr, value);
	}

	private static void binarySearch(Integer[] arr, int value) {
		int lowIndex = 0;
		int highIndex = arr.length-1;
		
		while (lowIndex <= highIndex) {
			int midIndex = (lowIndex + highIndex) / 2;
			if(arr[midIndex] < value) {
				lowIndex = midIndex+1;
			} else if(arr[midIndex] > value) {
				highIndex = midIndex-1;
			} else {
				System.out.println("Found match for " + value + " at index " + midIndex);
				lowIndex = highIndex+1;
			}
		}
		
	}

    }