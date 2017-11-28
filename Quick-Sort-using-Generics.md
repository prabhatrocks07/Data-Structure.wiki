    public class QuickSort {
	
	public static void main(String[] args) {
		Integer[] arrays = new Integer[]{87, 45, 76, 34, 90, 12, 56};
		sort(arrays, 0, arrays.length - 1);
		Arrays.stream(arrays).forEach(System.out::println);
		
	}
	
	private static <T extends Comparable<? super T>> void sort(T[] arr, int start, int end) {
		if(start < end) {
			int pivot = partion(arr, start, end);
			sort(arr, start, pivot -1);
			sort(arr, pivot +1, end);
		}
	}

	private static <T extends Comparable<? super T>> int partion(T[] arr, int start, int end) {
		int i = start - 1;
		int j = start;
		T pivot = arr[end];
		
		while (j < end) {
			if(arr[j].compareTo(pivot) < 0){
				i++;
				if(i != j){
					T tmp = arr[i];
					arr[i] = arr[j];
					arr[j] = tmp;
				}
			}
			j++;
		}
		arr[end] = arr[i+1];
		arr[i+1] = pivot;
		return i + 1;
	}
    }