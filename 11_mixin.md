## 11. Примесь (mixin)

### Описание

Примесь (mixin) – это класс, предназначенный для добавления определённой функциональности другим классам через множественное наследование. Примеси не предназначены для самостоятельного использования и обычно не имеют собственного состояния.

### Ключевые особенности Python

- Примеси – это не отдельный синтаксис, а соглашение.
- Часто размещаются первыми в списке базовых классов, чтобы их методы имели приоритет в MRO.
- Идеально подходят для реализации сквозной функциональности (логирование, сериализация, кэширование).

### Учебная задача

Создайте примесь `GiftJsonMixin` с методом `to_json()`, который сериализует `__dict__` объекта в JSON‑строку. Примените её к классу `NewYearGift` с полями `name` и `recipient`.

### Рабочий фрагмент кода

```python
import json


class GiftJsonMixin:
    def to_json(self) -> str:
        return json.dumps(self.__dict__, ensure_ascii=False)


class NewYearGift(GiftJsonMixin):
    def __init__(self, name: str, recipient: str):
        self.name = name
        self.recipient = recipient


gift = NewYearGift("Снежный шар", "Евлампия")
print(gift.to_json())

mixin = GiftJsonMixin()
print(mixin.to_json())

print(NewYearGift.__mro__)
```
