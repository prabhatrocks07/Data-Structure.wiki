    public class InsertionSortUsingGeneric {

	public static void main(String[] args) {
		Integer[] array = new Integer[]{23, 34, 23, 12, 34, 56, 45};
		sort(array);
		
		Arrays.stream(array).forEach(System.out :: println);
	}

	private static <T extends Comparable<? super T>> void sort(T[] arr) {
		for (int i = 1; i < arr.length; i++) {
			T key = arr[i];
			int j = i-1;
			
			while(j >= 0 && (key.compareTo(arr[j]) < 0)){
				arr[j+1] = arr[j];
				j--;
			}
			arr[j+1] = key;
		}
	}
    }
