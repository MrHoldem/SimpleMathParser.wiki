## Обработка парсером ваших функций.

Если вам стало тесно в пределах 15 стандартных сложных функций: 
"arcctg", "arctg", "acos", "asin", "ctg", "tg", "sqrt", "sin", "cos", "cth", "lg", "ln", "sh", "ch", "th" 
Вы можете добавить собственные.

## Как это сделать?
- Во первых откройте файл SimpleMathParser.h и найдите на 32 строке строковый vector Functions
- Из-за недоработок 1.3 версии добавление немного осложнено: добавьте название вашей функции (которое будет обрабатывать парсер) в вектор. 
- Как вы можете заметить встроенные функции идут в порядке убывания длины названия. Это связано с той недоработкой. Чтобы избежать коллизий, рекомендую при добавлении собственной функции не нарушать этот порядок.
- Важно! У вас гарантировано возникнут проблемы, если название вашей функции содержит в начале или в середине название одной из уже добавленных функций (исключение если название содержится в конце, как тут: "Cos" и "aCos" ). Эта недоработка будет исправлена в следующей версии. Если пренебрегать этим правилом, может возникнуть ситуация, когда парсер распознает такую строку: "ctg(x)" как "c * tg(x)". 
- После добавления названия вам надо перейти в .hpp файл, после чего найти метод smp::Function_Oper::getResult(double x) на 763 строке. 
- По аналогии с тем, что там уже написано добавьте: else if(Functions[i] == "YOUR_FUNCTION")
- В этом блоке вы сможете описать любые манипуляции с аргументом вашей функции. 
- Аргумент функции можно получить через: sub_opers[0]->getResult(x)
- Важно! Внутри вашего блока кода должен быть return с итоговым значением.

## Что будет в будущем?
Сейчас всё это лишь в промежуточной, сырой версии, впоследствии я хочу исключить всю возню с файлами парсера.
Предполагается, что программист сможет вызывать метод по типу InitializeFunctions(), куда сможет передавать свой словарь с функциями, словарь будет заключать пару ИМЯ : УКАЗАТЕЛЬ НА ФУНКЦИЮ. 
Ваша функция, само собой, должна будет иметь такую сигнатуру: double (double)


## Parser processing of your functions.

If you are cramped within 15 standard complex functions:
"arcctg", "arctg", "acos", "asin", "ctg", "tg", "sqrt", "sin", "cos", "cth", "lg", "ln", "sh "," ch "," th "
You can add your own.

## How to do it?
- First, open the SimpleMathParser.h file and find the string vector Functions on line 32
- Due to flaws in version 1.3, adding is a bit complicated: add the name of your function (which the parser will process) into the vector.
- As you can see, the built-in functions go in decreasing order of the name length. This is due to that flaw. To avoid collisions, I recommend that you do not violate this order when adding your own function.
- Important! You are guaranteed to have problems if the name of your function contains at the beginning or in the middle the name of one of the already added functions (an exception if the name is at the end, like here: "Cos" and "aCos"). This defect will be fixed in the next version. If this rule is neglected, a situation may arise when the parser recognizes the following line: "ctg (x)" as "c * tg (x)".
- After adding the name, you need to go to the .hpp file, and then find the smp :: Function_Oper :: getResult (double x) method on line 763.
- By analogy with what is already written there, add: else if (Functions [i] == "YOUR_FUNCTION")
- In this block you can describe any manipulations with the argument of your function.
- The function argument can be obtained via: sub_opers [0] -> getResult (x)
- Important! Inside your code block should be return with the final value.

## What will happen in the future?
Now all this is only in the intermediate, raw version, later I want to exclude all the fuss with the parser files.
It is assumed that the programmer will be able to call a method of the type InitializeFunctions (), where he can transfer his dictionary with functions, the dictionary will enclose a pair of NAME: INDEX FOR FUNCTION.
Your function, of course, will have to have this signature: double (double)