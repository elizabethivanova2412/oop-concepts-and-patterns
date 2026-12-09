# 6. Инкапсуляция

**Описание**

Инкапсуляция — скрытие внутреннего состояния объекта и доступ к нему только через публичный интерфейс. Защищает данные от некорректных изменений и позволяет менять реализацию без изменения внешнего кода.

**Ключевые особенности Python**

- Настоящих приватных полей нет: `_name` — соглашение, `__name` — name mangling (`_ClassName__name`), но доступ возможен.
- Инкапсуляция держится на соглашении, а не на принуждении.
- Публичный интерфейс задаётся методами и `@property`.
- `__slots__` ограничивает набор атрибутов.

**Учебная задача**

Создайте класс `Snowman` с приватным атрибутом `__temperature`. Реализуйте `cool(delta)` для понижения температуры и `is_melting()` для проверки. Прямое обращение к `__temperature` снаружи должно быть невозможно.

**Рабочий фрагмент кода**

```python
class Snowman:
    def __init__(self, temperature: float = -10.0):
        self.__temperature = temperature

    def cool(self, delta: float) -> None:
        self.__temperature -= delta

    def is_melting(self) -> bool:
        return self.__temperature > 0

    def __str__(self) -> str:
        return f"Снеговик при {self.__temperature}°C"


s = Snowman(-5.0)
print(s)
print("Тает?", s.is_melting())

s.cool(8)
print(s)
print("Тает?", s.is_melting())

try:
    print(s.__temperature)
except AttributeError as e:
    print("Ошибка:", e)
```
