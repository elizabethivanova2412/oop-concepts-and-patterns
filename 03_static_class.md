# 3. Статический класс

**Описание**

Статический класс — класс, не предполагающий создания экземпляров и служащий пространством имён для связанных методов и констант. В Python отдельного механизма нет: эмулируется запретом на инстанцирование и статическими методами.

**Ключевые особенности Python**

- Нет ключевого слова `static class` — используется `@staticmethod` и запрет создания экземпляров.
- `@staticmethod` не получает ни `self`, ни `cls`.
- Запрет инстанцирования — через `__new__`, выбрасывающий исключение.
- Альтернатива — модуль, но класс даёт группировку и наследование.

**Учебная задача**

Создайте статический класс `SnowmanKit` с методами `make_body(radius)` (объём шара) и `make_nose(length)` (описание морковки). Попытка создать экземпляр должна вызывать исключение.

**Рабочий фрагмент кода**

```python
import math

class SnowmanKit:
    SNOW_DENSITY = 0.3

    def __new__(cls, *args, **kwargs):
        raise TypeError("SnowmanKit — статический класс, экземпляры не создаются")

    @staticmethod
    def make_body(radius: float) -> float:
        return (4 / 3) * math.pi * radius ** 3

    @staticmethod
    def make_nose(length: float) -> str:
        return f"Морковка длиной {length} см"

print(SnowmanKit.make_body(2.0))
print(SnowmanKit.make_nose(15))

try:
    SnowmanKit()
except TypeError as e:
    print("Ошибка:", e)
```
