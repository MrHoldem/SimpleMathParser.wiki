# EN/RU

# EN

## Adding your own constants

### The library allows you to configure constants in the program, you can add your own or redefine the built-in ones for each instance of the Expression class.

- Important! All constants in the parser are single-character. No letter combinations like "pi" are allowed.
- By default, the parser includes two constants: Pi ('p') and e ('e').
- All letters that are not defined as constants, the parser will perceive as numbers equal to one, the entry "abc" the parser will perceive by default as: "1 • 1 • 1 = 1".

## Methods for working with constants:
- void setConstants (std :: map <char, double> * consts = nullptr, bool addConstants = true);
It is unlikely that you will need to use it. In any case, the first parameter is a pointer to a dictionary with your constants (name / value pair). The second argument is responsible for adding default constants. Calling this method with no arguments will reset the constants to the default constants.
- void addConstant (char symb, double value);
Allows you to add one new (or override the old) constant. Convenient in that it does not require work with a dictionary. The first parameter is the name, the second is the value.
- void resetConstants ();
It will reset all your constants (there won't even be those that are by default).


# RU
## Добавление собственных констант

### Библиотека позволяет вам настраивать константы в программе, вы можете добавлять свои либо же переопределять встроенные отдельно для каждого экземпляра класса Expression.

- Важно! Все константы в парсере - односимвольные. Никаких сочетаний букв, вроде "pi" недопустимы.
- По умолчанию в парсер включены две константы: Пи ('p') и e ('e').
- Все буквы, не определённые как константы, парсер будет воспринимать как числа, равные единице, запись "abc" парсер по умолчанию воспримет как: "1 • 1 • 1 = 1".

## Методы для работы с константами:
- void setConstants(std::map<char, double> *consts = nullptr, bool addConstants = true); 
Вряд ли вам понадобится его использовать. В любом случае, первый параметр - указатель на словарь с вашими константами (пара имя / значение). Второй аргумент отвечает за добавление констант по умолчанию. Вызов этого метода без аргументов сбросит константы до констант по умолчанию.
- void addConstant(char symb, double value);
Позволяет добавить одну новую (либо переопределить старую) константу. Удобен тем, что не требует работы со словарём. Первый параметр - имя, второй - значение.
- void resetConstants();
Сбросит все ваши константы (не будет даже тех, что по умолчанию). 