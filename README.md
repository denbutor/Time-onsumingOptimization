Output before time consuming optimization:
---
Starting file processing (memory optimization)...

Counting finished. Sorting top-30 words...

Execution time (milliseconds): 12


Output after time consuming optimization:
---
Starting file processing (memory optimization)...

Counting finished. Sorting top-30 words...

Execution time (milliseconds): 11

Порівняння з попередніми версіями:
---
1. Паралельна обробка: Додано .parallel() для розпаралелювання обробки даних на багатоядерних процесорах.
2. Конкурентний Колектор: Використовується Collectors.groupingByConcurrent() замість Collectors.groupingBy(), забезпечує ефективний збір даних у багатопотоковому середовищі, зменшуючи конкуренцію між потоками.
3. Паралельне Сортування: Етап сортування також запускається паралельно (.parallelStream()), для гарантування правильного порядку виводу використовується метод .forEachOrdered().