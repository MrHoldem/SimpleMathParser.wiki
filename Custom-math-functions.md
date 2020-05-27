# EN/RU

# EN
## Parser processing of your functions.

If you are cramped within 15 standard complex functions:
"arcctg", "arctg", "acos", "asin", "ctg", "tg", "sqrt", "sin", "cos", "cth", "lg", "ln", "sh "," ch "," th "
You can add your own.

- Important! To add your function to the parser instance, it must have the following signature:
double NAME (double argument)

## Methods for working with functions
- void setFunctions (std :: map <std :: string, double (*) (double argument)> * funcs = nullptr, bool addFunctions = true);
Similar to how it was with constants. Pair: Name / Pointer to a function.
- void addFunction (std :: string name, double (* function) (double argument)); The first parameter is the name of your function (without brackets! Suppose, to add a factorial function, you can write: addFunction ("factorial", Factorial)).
- Now the parser (inside the instance for which you used the methods) will recognize the factorial () function;


## Parser processing of your functions.

If it became possible to you within 15 standard functions:
"arcctg", "arctg", "acos", "asin", "ctg", "tg", "sqrt", "sin", "cos", "cth", "lg", "ln", "sh "," h "," th "
You can add your own.

- Important! So she had this feature:
double name (double argument)

## Methods for using
- void setFunctions (std :: map <std :: string, double (*) (double argument)> * funcs = nullptr, bool addFunctions = true);
Just like it was with constants. Pair: Name / Pointer to a function.
- void addFunction (std :: string name, double (* function) (double argument)); To add a factorial function, you can write: addFunction ("factorial", Factorial)).
- now the parser will recognize the factorial () function;

# RU
## Обработка парсером ваших функций.

Если вам стало тесно в пределах 15 стандартных сложных функций: 
"arcctg", "arctg", "acos", "asin", "ctg", "tg", "sqrt", "sin", "cos", "cth", "lg", "ln", "sh", "ch", "th" 
Вы можете добавить собственные.

- Важно! Чтобы добавить вашу функцию в экземпляр парсера необходимо, чтобы она имела такую сигнатуру:
double NAME (double argument)

## Методы для работы с функциями
- void setFunctions(std::map<std::string, double(*)(double argument)> *funcs = nullptr, bool addFunctions = true);
Аналогично тому, как это было с константами. Пара: Имя / Указатель на функцию.
- void addFunction(std::string name, double(*function)(double argument)); Первый параметр - имя вашей функции (без скобок! Допустим, чтобы добавить функцию факториала, можно записать: addFunction("factorial", Factorial)).
- Теперь парсер (внутри того экземпляра для которого вы применяли методы) будет распознавать функцию factorial();


## Обработка парсером ваших функций.

Если вам стало возможным в пределах 15 стандартных функций:
"arcctg", "arctg", "acos", "asin", "ctg", "tg", "sqrt", "sin", "cos", "cth", "lg", "ln", "sh "," ч "," й "
Вы можете добавить собственные.

- Важно! Чтобы она имела такую ​​особенность:
двойное имя (двойной аргумент)

## Методы для работы с использованием
- void setFunctions (std :: map <std :: string, double (*) (двойной аргумент)> * funcs = nullptr, bool addFunctions = true);
Точно так же, как это было с константами. Пара: Имя / Указатель на функцию.
- void addFunction (std :: string name, double (* function) (двойной аргумент)); Чтобы добавить функцию факториала, можно записать: addFunction ("factorial", Factorial)).
- теперь парсер будет распознавать функцию factorial ();