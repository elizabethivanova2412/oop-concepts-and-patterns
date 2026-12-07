## Аксессоры (getter, setter, deleter)

### Описание

Аксессоры — это методы, обеспечивающие контролируемый доступ к атрибутам объекта: получение (getter), изменение (setter) и удаление (deleter). В Python они реализуются через встроенную функцию `property`.

### Ключевые особенности Python

- `@property` превращает метод в атрибут только для чтения.
- `@<name>.setter` и `@<name>.deleter` позволяют определить поведение при присваивании и удалении.
- Позволяет сохранить синтаксис прямого доступа к атрибуту (`obj.x`), добавив логику проверки или побочные эффекты.

### Учебная задача

Создайте класс `Person` с приватным атрибутом `_age`. Реализуйте getter, возвращающий возраст, и setter, который запрещает установку отрицательного значения (выбрасывает `ValueError`).

### Рабочий фрагмент кода

```python
class Person:
    def __init__(self, age: int = 0):
        self._age = age

    @property
    def age(self) -> int:
        return self._age

    @age.setter
    def age(self, value: int) -> None:
        if value < 0:
            raise ValueError("age must be >= 0")
        self._age = value

    @age.deleter
    def age(self) -> None:
        del self._age


p = Person(25)

print(p.age)

p.age = 30
print(p.age)

try:
    p.age = -5
except ValueError as e:
    print("Ошибка:", e)

del p.age

```
