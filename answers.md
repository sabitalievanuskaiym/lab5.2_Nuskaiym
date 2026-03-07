# Answers — Class 5: ViewModel

Answer all questions below.

- Write **short but clear explanations**
- Do **not** delete the questions

---

## 1. What is `ViewModel` and what is it's purpose?

**Your answer:**

```text
1) это архитектурный компонент Android, предназначенный для хранения и управления данными, связанными с UI
ЦЕЛИ: Сохранение состояния при повороте экрана.Обычная Activity уничтожается и создается заново при повороте телефона. ViewModel остается в памяти, поэтому данные не пропадают.
Разделение логики и интерфейса на забирает на себя всю математику и обработку данных из MainActivity. Это делает код чище, Activity только рисует кнопки, а ViewModel решает, что произойдет при их нажатии.
```

---

## 2. Why is `data class` used for classes that hold state data? Why not just use a regular class?

**Your answer:**

```text
data class используется потому, что он автоматически предоставляет метод copy(), который критически важен для обновления состояния в Compose, и корректно реализует сравнение значений, что предотвращает лишние перерисовки экрана.
```

---

## 3. What are the differences between `StateFlow` and `mutableStateOf`? When to use them?

**Your answer:**

```text
Во ViewModel лучше использовать StateFlow, так как он лучше работает с асинхронными операциями и является стандартным инструментом Kotlin. В самом интерфейсе (UI) для локальных переменных лучше использовать mutableStateOf, так как он работает быстрее и проще внутри Compose.
```
