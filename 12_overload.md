# 12. Перегрузка

**Описание**

Перегрузка — использование одного имени (метода или оператора) для разных типов или числа аргументов. Различают перегрузку методов и перегрузку операторов.

**Ключевые особенности Python**

- Перегрузки методов по сигнатуре нет: одно имя — одна функция, повторное определение перезаписывает.
- Вместо неё — аргументы по умолчанию, `*args`/`**kwargs`, `singledispatch`.
- Перегрузка операторов — через dunder-методы: `__add__`, `__eq__`, `__len__`, `__str__` и т. д.
- Оператор вызывает dunder-метод левого операнда, при отсутствии — правого (отражённые методы).

**Учебная задача**

Создайте класс `Snowball` с полем `mass`. Реализуйте: `+` — новый снежок с суммарной массой; `==` — сравнение масс; `len()` — масса, округлённая до целого; `str()` — описание.

**Рабочий фрагмент кода**

```python
class Snowball:
    def __init__(self, mass: float):
        self.mass = mass

    def __add__(self, other: "Snowball") -> "Snowball":
        return Snowball(self.mass + other.mass)

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Snowball):
            return NotImplemented
        return self.mass == other.mass

    def __len__(self) -> int:
        return round(self.mass)

    def __str__(self) -> str:
        return f"Снежок массой {self.mass} кг"


a = Snowball(2.5)
b = Snowball(3.0)
c = a + b

print(a)
print(b)
print(c)
print("a == b:", a == b)
print("len(c):", len(c))
```
