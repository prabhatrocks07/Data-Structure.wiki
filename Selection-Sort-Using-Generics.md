    public class SelectionSort {

	public static void main(String[] args) {
		Integer[] arr = new Integer[]{5, 1, 12, -5, 16, 2, 12, 14};
		selectionSort(arr);
		
		Arrays.stream(arr).forEach( e -> System.out.printf("%d ", e));
	}
	
	private static <T extends Comparable<? super T>> void selectionSort(T[] arr) {
		for (int i = 0; i < arr.length-1; i++) {
			int index = i;
			for (int j = i+1; j < arr.length; j++) {
				if(arr[index].compareTo(arr[j]) > 0) {
					index = j;
				}
			}
			
			T temp = arr[index];
			arr[index] = arr[i];
			arr[i] = temp;
		}
	}

    }