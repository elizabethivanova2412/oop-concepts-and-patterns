## Аксессоры (getter, setter, deleter)

### Описание

Аксессоры – это методы, обеспечивающие контролируемый доступ к атрибутам объекта: получение (getter), изменение (setter) и удаление (deleter). В Python они реализуются через встроенную функцию `property`.

### Ключевые особенности Python

- `@property` превращает метод в атрибут только для чтения.
- `@<name>.setter` и `@<name>.deleter` позволяют определить поведение при присваивании и удалении.
- Позволяет сохранить синтаксис прямого доступа к атрибуту (`obj.x`), добавив логику проверки или побочные эффекты.

### Учебная задача

Создайте класс `Snowman` с приватным атрибутом `_carrots` (количество морковок-носов). Реализуйте getter, возвращающий количество, и setter, который запрещает установку отрицательного значения (выбрасывает `ValueError`).

### Рабочий фрагмент кода

```python
class Snowman:
    def __init__(self, carrots: int = 1):
        self._carrots = carrots

    @property
    def carrots(self) -> int:
        return self._carrots

    @carrots.setter
    def carrots(self, value: int) -> None:
        if value < 0:
            raise ValueError("Количество морковок не может быть отрицательным")
        self._carrots = value

    @carrots.deleter
    def carrots(self) -> None:
        del self._carrots


s = Snowman(1)

print(s.carrots)

s.carrots = 3
print(s.carrots)

try:
    s.carrots = -1
except ValueError as e:
    print("Ошибка:", e)

del s.carrots

```
