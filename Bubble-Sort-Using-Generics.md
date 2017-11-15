    public class BubbleSort {

	public static void main(String[] args) {
		Integer[] arr = new Integer[]{ 2, 5, 12, 30, 98, 25, 4, 4};
		bubbleSort(arr);
		
		//Arrays.stream(arr).forEach(System.out :: print);
		Arrays.stream(arr).forEach(e -> System.out.printf("%d ", e));
	}
	
	private static <T extends Comparable<? super T>> void bubbleSort(T[] arr) {
		int n = arr.length;
		T temp;
		for (int i = 0; i < n-2; i++) {
			for (int j = 0; j < n-1-i; j++) {
				if(arr[j].compareTo(arr[j+1]) > 0){
					temp = arr[j];
					arr[j] = arr[j+1];
					arr[j+1] = temp;
				}
			}
		}
	}

    }