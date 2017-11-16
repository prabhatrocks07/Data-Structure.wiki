    public class BinarySearch {

	public static void main(String[] args) {
		Integer[] arr = new Integer[]{11, 33, 44, 55, 66, 90};
		int value = 90;
		int index = search(arr, value);
		System.out.println("Value found at : " + index);
	}

	private static int search(Integer[] arr, int value) {
		return binarySearch(arr, value, 0, arr.length - 1);
	}

	private static int binarySearch(Integer[] arr, int value, int start, int end) {

		if (start > end) {
			return -1;
		} else {
			int mid = (start + end) / 2;
			if (arr[mid] == value) {
				return mid;
			} else if (arr[mid] > value) {
				return binarySearch(arr, value, start, mid - 1);
			} else {
				return binarySearch(arr, value, mid + 1, end);
			}
		}

	}
    }