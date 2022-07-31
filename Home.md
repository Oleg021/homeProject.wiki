## Поиск прыжками O(sqrt (N)).
Сложность этого поиска будет корень от N.
Для работы с этим поиском нужно что бы массив был обязательно отсортирован.
Суть поиска заключается в том, что мы задаем длину прыжка по массиву(обычно это корень длинны массива), допустим это 5 и потом сравниваем пятый элемент массива с элементом который ищем, если он меньше, то мы снова прыгаем на 5 элементов и сравниваем с нужным нам.
### Пример кода
`
public static int searchJump(int[] array, int searchElement) {
    int arrayLength = array.length;
    int jump = (int) Math.sqrt(array.length);
    int previousStep = 0;

    while (array[Math.min(jump, arrayLength) - 1] < searchElement) {
        previousStep = jump;
        jump += (int) (Math.sqrt(arrayLength));
        if (previousStep >= arrayLength) {
            return -1;
        }
    }
    while (array[previousStep] < searchElement) {
        previousStep++;
        if (previousStep == Math.min(jump, arrayLength)) {
            return -1;
        }
    }

    if (array[previousStep] == searchElement) {
        return previousStep;
    }
    return -1;
}`
