Давайте сделаем компилятор арифметических выражений. Такой, который переведет исходный текст в [обратной польской форме записи](https://ru.wikipedia.org/wiki/%D0%9E%D0%B1%D1%80%D0%B0%D1%82%D0%BD%D0%B0%D1%8F_%D0%BF%D0%BE%D0%BB%D1%8C%D1%81%D0%BA%D0%B0%D1%8F_%D0%B7%D0%B0%D0%BF%D0%B8%D1%81%D1%8C) (ее еще называют RPN или ПОЛИЗ) в промежуточный код стековой машины. Но у нас не будет интерпретатора стекового кода, как вы, возможно, могли подумать. Далее мы переведем результат сразу в представление на языке Си. То есть у нас окажется компилятор RPN в Си.

# Начнем с синтаксического анализа

```Python
def scan(source):
  tokens = source.split()
  return [("Push", int(x)) if x[0].isdigit() else ("Op", x) for x in tokens]
```

Что мы здесь сделали? Функция scan получает от пользователя строку в обратной польской форме записи ("2 2 +").
А на выходе мы получаем промежуточное представление. Вот такое, например:

```
[
  ('Push', 2),
  ('Push', 2),
  ('Op', '+')
]
```

Итак, мы уже получили компилятор. Но уж очень он несерьезный. Вспомним, что изначально речь шла о коде на Си.

# Займемся трансляцией в Си

```Python
def trans(ir):
  code = []
  for tag, val in ir:
    if tag == "Push":
      code.append("st[sp] = %d;" % val)
      code.append("sp += 1;")
    elif tag == "Op":
        code.append("st[sp - 2] = st[sp - 2] %s st[sp - 1];" % val);
        code.append("sp -= 1;");
  return "\n".join(code)
```

Что здесь произошло? Давайте посмотрим на вывод данной функции (на том же примере с "2 2 +").

```
st[sp] = 2;
sp += 1;
st[sp] = 2;
sp += 1;
st[sp - 2] = st[sp - 2] + st[sp - 1];
sp -= 1;
```

Да, это уже похоже на код на Си. Переменная st это стек, а sp -- его указатель. Обычно с этим работают виртуальные стековые машины.
Вот только самой машины -- интерпретатора у нас-то и нет. Есть компилятор. Что нам осталось?
Осталось добавить обрамление для программы на Си.

# Наш первый компилятор в готовом виде

```Python
STACK_SIZE = 100
CCODE = r"""#include <stdio.h>
#define STACK_SIZE %d
int main(int argc, char** argv) {
int st[STACK_SIZE], sp = 0;
%s
printf("%%d\n", st[sp - 1]);
return 0;
}"""

def scan(source):
  tokens = source.split()
  return [("Push", int(x)) if x[0].isdigit() else ("Op", x) for x in tokens]

def trans(ir):
  code = []
  for tag, val in ir:
    if tag == "Push":
      code.append("st[sp] = %d;" % val)
      code.append("sp += 1;")
    elif tag == "Op":
        code.append("st[sp - 2] = st[sp - 2] %s st[sp - 1];" % val);
        code.append("sp -= 1;");
  return "\n".join(code)

def rpn_to_c(source):
  return CCODE % (STACK_SIZE, trans(scan(source)))

print(rpn_to_c("2 2 +"))
```

Остается скомпилировать вывод данной программы компилятором Си. Успехов!
