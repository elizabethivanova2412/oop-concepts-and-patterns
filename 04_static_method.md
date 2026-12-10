# 4. Статический метод

## Описание
Статический метод - это метод, который принадлежит классу, но не зависит от конкретного экземпляра (объекта). Он не принимает неявный первый аргумент (`self` или `cls`) и не может изменять состояние объекта или класса.

## Ключевые особенности Python
- Для объявления используется декоратор `@staticmethod`.
- Метод не получает ссылку на экземпляр (`self`) или класс (`cls`).
- Вызывается как через класс (`Class.method()`), так и через экземпляр (`obj.method()`).
- Используется для утилитарных функций, которые логически связаны с классом, но не нуждаются в доступе к его данным.

## Учебная задача
Создайте класс `TemperatureConverter` со статическим методом `celsius_to_fahrenheit(celsius)`, который переводит температуру из градусов Цельсия в Фаренгейты. Формула: `F = C * 9/5 + 32`.

## Рабочий фрагмент кода
```python
class TemperatureConverter:
    @staticmethod
    def celsius_to_fahrenheit(celsius: float) -> float:
        return (celsius * 9/5) + 32

print(TemperatureConverter.celsius_to_fahrenheit(0))   
print(TemperatureConverter.celsius_to_fahrenheit(100)) 

conv = TemperatureConverter()
print(conv.celsius_to_fahrenheit(25))                  
