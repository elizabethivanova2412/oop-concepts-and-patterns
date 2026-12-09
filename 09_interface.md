# 9. Интерфейс

**Описание**

Интерфейс — спецификация поведения: набор методов, которые класс обязан реализовать, без указания реализации. В отличие от абстрактного класса, не задаёт состояние.

**Ключевые особенности Python**

- Нет ключевого слова `interface` — используется `ABC` с `@abstractmethod`.
- Класс, не реализовавший все абстрактные методы, не может быть инстанцирован.
- `@abstractmethod` совместим с `@staticmethod` и `@property`.
- Формально интерфейс и абстрактный класс не различаются — граница по соглашению.

**Учебная задача**

Создайте интерфейс `ISnowman` с абстрактным методом `build() -> str`. Реализуйте `ClassicSnowman` (три шара, морковка, ведро) и `MinimalSnowman` (один шар, камень вместо носа). Попытка создать экземпляр `ISnowman` должна вызывать исключение.

**Рабочий фрагмент кода**

```python
from abc import ABC, abstractmethod


class ISnowman(ABC):
    @abstractmethod
    def build(self) -> str:
        raise NotImplementedError("Метод должен быть реализован в подклассе")


class ClassicSnowman(ISnowman):
    def build(self) -> str:
        return "Классический снеговик: 3 шара, морковка, ведро"


class MinimalSnowman(ISnowman):
    def build(self) -> str:
        return "Минимальный снеговик: 1 шар, камень вместо носа"


for snowman in (ClassicSnowman(), MinimalSnowman()):
    print(snowman.build())

try:
    ISnowman()
except TypeError as e:
    print("Ошибка:", e)
```
