#include <stdio.h>
#include <stdlib.h>
    int main() {
    int n, newSize;
          printf(“25331A05D6\n”);
  printf("Enter initial size of array: ");
    scanf("%d", &n);
    int *arr = (int*)malloc(n * sizeof(int));
    if (arr == NULL) {
        printf("Memory allocation failed\n");
        return 1;
    }
    printf("Initial array:\n");
    for (int i = 0; i < n; i++) {
        arr[i] = i + 1;
        printf("%d ", arr[i]);
    }
    printf("\n");
    printf("Enter new size of array: ");
    scanf("%d", &newSize);
    arr = (int*)realloc(arr, newSize * sizeof(int));
    if (arr == NULL) {
        printf("Memory reallocation failed\n");
        return 1;
    } for (int i = n; i < newSize; i++) {
        arr[i] = i + 1;
    } printf("Resized array:\n");
    for (int i = 0; i < newSize; i++) {
        printf("%d ", arr[i]);
    }    printf("\n");
        free(arr);
        return 0;
}
