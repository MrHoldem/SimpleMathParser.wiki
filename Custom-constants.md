## Добавление собственных констант

### Библиотека позволяет вам настраивать константы в программе, вы можете добавлять свои либо же переопределять встроенные.

## Метод InitializeConstants()
- Сигнатура: void InitializeConstants(std::map<char, double> *consts = nullptr, bool addConstants = true);
- Первый параметр - указатель на словарь ваших собственных констант, второй отвечает за добавление констант по умолчанию (Пи, е). Вызов этого метода без аргументов добавит стандартные константы.
- Каждый вызов этого метода сопрягается с очищением всех констант, что были до этого.
- Все неопределённые константы парсер считает равными единице.
- Важно! Константы могут быть только лишь односимвольными, никаких сочетаний вроде 'pi', вместо него 'p'.
- Важно! Этот метод - глобальный, а значит влияет на обработку всех выражений в программе.


## Что дальше?
Можно заметить неудобство (и лишь относительное удобство) последнего пункта про глобальность метода InitializeConstants(). 
Я считаю правильным инкапсулировать эту логику внутрь класса Expression.
Тоже самое я планирую и в отношении пользовательских функций.
Однако это в конечном итоге будет зависеть и от того, как это повлияет на скорость обработки выражений, так как она может пострадать. Надо будет найти грань.


## Adding your own constants

### The library allows you to configure constants in the program, you can add your own or redefine the built-in ones.

## InitializeConstants () Method
- Signature: void InitializeConstants (std :: map <char, double> * consts = nullptr, bool addConstants = true);
- The first parameter is a pointer to the dictionary of your own constants, the second is responsible for adding default constants (Pi, e). Calling this method with no arguments will add standard constants.
- Each call to this method is associated with clearing all the constants that were before.
- The parser considers all undefined constants equal to unity.
- Important! Constants can only be single-character, no combinations like 'pi', 'p' instead.