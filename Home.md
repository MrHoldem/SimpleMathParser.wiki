# EN/RU:

# EN:
### Basic information to use:

## # Briefly about expressions for the parser:
- Expressions may or may not contain a variable (the default is x), constants (set by default and personalized by you), functions (both standard ones like sqrt, and those you add as you wish), brackets , basic mathematical operations (+ - * / ^) and real numbers.
- There are no special conditions for the design of the expression, between the characters can be any number of spaces at your discretion. It is also not necessary to place multiplication signs around letters and brackets: the entries << 2x ^ 2 + x (11 + x) >> and << 2 • x ^ 2 + x • (11 + x) >> are identical.
- The case of letters matters: a and A will be considered two different values.
- Inappropriate characters like '?' will be automatically deleted before processing.
- It is important that the expressions are correct! It is not allowed, say, a different number of opening and closing brackets. If the parser considers the expression incorrect, it will throw an exception of the InvalidExpression type: public std :: exception.

## #How to work:
- All classes are in the smp (Simple Math Parser) namespace.
- The main class that you will work with is Expression.
You can pass a string with the expression you are interested in to its constructor, you can also install / reinstall the expression using the setExpression () method.
- Important! Calling the setExpression () method, or setting the expression through the constructor, is slower than other operations, so it is not advisable to use it in critical places of the program
- To get the result of processing the expression, you must call the getResult () method. If unknown x was present in your expression, then you can pass its value as an argument. If you do not, the x_value field inside the Expression class will be used. You can change the value of x_value using the setXValue () method.
- Important! In addition to the line with the expression, the constructor takes two more parameters. You, as the user of the class, should not touch them, as this may disrupt the operation of the class.


# RU
### Базовая информация для использования:

## #Кратко про выражения для парсера:
- Выражения могут содержать (а могут и не содержать) переменную (по умолчанию - х), константы (установленные по умолчанию и персонально вами), функции (как стандартные вроде sqrt, так и те, что вы сами добавите по своему желанию), скобки, базовые математические операции (+ - * / ^) и действительные числа. 
- Нет никаких особых условий по оформлению выражения, между символами может быть любое число пробелов на ваше усмотрение. Так же необязательно расставлять знаки умножения около букв и скобок: записи <<2x^2 + x(11 + x)>> и <<2•x^2 + x•(11 + x)>> идентичны. 
- Имеет значение регистр букв: a и A будут считаться двумя разными значениями.
- Неуместные символы, вроде '?' будут автоматически удалены перед обработкой.
- Важно, чтобы выражения были корректными! Не допускается, допустим, разное количество открывающихся и закрывающихся скобок. В случае, если парсер сочтёт выражение некорректным, он выбросит исключение типа InvalidExpression : public std::exception.

## #Как работать:
- Все классы находятся в пространстве имён smp (Simple Math Parser).
- Главный класс, с которым вы будете работать - Expression.
Вы можете передать в его конструктор строку с интересующим вас выражением, так же вы можете после установить/переустановить выражение с помощью метода setExpression().
- Важно! Вызов метода setExpression(), либо же установка выражения через конструктор, выполняется медленнее других операций, поэтому не желательно использовать в критических местах программы
- Для получения результата обработки выражения, необходимо вызвать метод getResult(). Если в вашем выражении присутствовал неизвестный x, то вы можете передать в качестве аргумента его значение. В случае, если вы этого не сделаете, будет использовано поле x_value внутри класса Expression. Вы можете изменить значение x_value с помощью метода setXValue().
- Важно! Помимо строки с выражением конструктор принимает ещё два параметра. Вам, как пользователю класса, не следует их трогать, так как это может нарушить работу класса.