基本语法
1、标识符：字母开都，字母、数字和下划线组成。如 A5678_9876HJ，小于40个字符，Excel2002以上中文版等，可以用汉字且长度可达254个字符。
2、运算符：
（1）赋值运算符 =
（2）数学运算符： &、+ (字符连接符)、+(加)、-（减）、*（乘）、/（除）、Mod（取余）、\（整除）、-（负号）、^（指数）
（3）逻辑运算符：Not（非）、And（与）、Or（或）、Xor（异或）、Eqv（相等）、Imp（隐含）
（4）关系运算符： = （相等）、<>（不等）、>（大于）、<（小于）、>=（不小于）、<=（不大于）、Like、Is
（5）位运算符 Not（逻辑非）、And（逻辑与）、Or（逻辑或）、Xor（逻辑异或）、Eqv（逻辑等）、Imp（隐含）
3、数据类型：
VBA共有12种数据类型，具体见下表，此外用户还可以根据以下类型用Type自定义数据类型。
 
数据类型	类型标识符	字节
字符串型 String	$	字符长度(0-65400)
字节型 Byte	无	1
布尔型 Boolean	无	2
整数型 Integer	%	2
长整数型 Long	&	4
单精度型 Single	!	4
双精度型 Double	#	8
日期型 Date	无	8 公元100/1/1-9999/12/31
货币型 Currency	@	8
小数点型 Decimal	无	14
变体型 Variant	无	以上任意类型，可变
对象型 Object	无	4
 
4、变量与常量
（1）VBA允许使用未定义的变量，默认是变体变量Variant。
 
（2）在模块通用说明部份，加入 Option Explicit 语句可以强迫用户进行变量定义。
 
（3）变量定义语句及变量作用域
 
Dim         变量 as 类型	'定义为局部变量	如 Dim        xyz  as  integer
Private     变量 as 类型	'定义为私有变量	如 Private    xyz  as  byte
Public      变量 as 类型	'定义为公有变量	如 Public     xyz  as  single
Global      变量 as 类型	'定义为全局变量	如 Globlal    xyz  as  date
Static      变量 as 类型	'定义为静态变量	如 Static     xyz  as  double
 
    一般变量作用域的原则是，那部份定义就在那部份起作用，模块中定义则在该模块那作用。
（4）常量为变量的一种特例，用Const定义，且定义时赋值，程序中不能改变值，作用域也如同变量作用域。
     如下定义：Const Pi=3.1415926 as single
5、数组
   在内存中表现为一个连续的内存块，必须用Global或Dim语句来定义。定义规则如下：
   Dim 数组名([lower to ]upper [, [lower to ]upper, ….]) as type ;Lower缺省值为0。二维数组是按行列排列，如XYZ(行，列)。
 
除了以上固定数组外，VBA还有一种功能强大的动态数组，定义时无大小维数声明；在程序中再利用Redim语句来重新改变数组大小，原来数组内容可以通过加preserve关键字来保留。如下例：Dim array1() as double : Redim array1(5) : array1(3)=250 : Redim preserve array1(5,10)
6、注释
注释语句是用来说明程序中某些语句的功能和作用；VBA中有两种方法标识为注释语句。单引号 ’ ;如：’定义全局变量；可以位于别的语句之尾，也可单独一行Rem ;如：Rem 定义全局变量；只能单独一行。
7、书写规范
（1）VBA不区分标识符的字母大小写，一律认为是小写字母；
 
（2）一行可以书写多条语句，各语句之间以冒号 : 分开；
 
（3）一条语句可以多行书写，以空格加下划线 _ 来标识下行为续行；
 
（4）标识符最好能简洁明了，不造成歧义。

语句
1、判断语句
（1）If … Then … Else 语句
If condition Then [statements][Else elsestatements]
If <条件> Then <条件满足时的执行语句>
If … Then语句有几种形式分别用于不同的情况：
①当只有一个条件时，可使用下面的结构：
If <条件> Then <条件满足时的执行语句> [Else <条件不满足时的执行语句>]
其中，Else子句可选。如果该语句不在同一行中，则应在后面加上End If语句，即：
If <条件> Then
  [指令]
End If
或：
If <条件> Then
  [指令]
Else
  [指令]
End If
当条件为真时，执行Then后面的语句并结束If…Then语句的执行，否则执行Else后面的语句或结束If…Then语句的执行。
②当有两个或多个条件时，可使用嵌套的If … Then 结构：
If <条件> Then
  [指令]
ElseIf <条件1> Then
  [指令]
[Else]
  [指令]
End If
上面只是两层嵌套，可以根据情况使用多层嵌套。当条件为真时，执行Then后面的语句并结束If…Then语句的执行，否则判断条件1，当条件1为真时，执行Then后面的语句并结束If…Then语句的执行，否则执行Else后面的指令。
（2)Select Case语句
当需要作出三种或三种以上的条件判断时，最后使用Select Case语句。其基本语法为：
Select Case <测试表达式>
  [Case 条件表达式1]
     [指令]
  [Case 条件表达式2]
     [指令]
  ……
  [Case Else]
     [指令]
End Select
例如：
Select Case Pid
Case “A102”
Price = 102
Case “A103”
Price = 103
……
Case Else
Price = 000
End Select
（3）Choose 函数
choose(index, choce-1,choice-2,…,choice-n)，可以用来选择自变量串列中的一个值，并将其返回，index 必要参数，数值表达式或字段，它的运算结果是一个数值，且界于 1 和可选择的项目数之间。choice 必要参数，Variant表达式，包含可选择项目的其中之一。
如： GetChoice = Choose(Ind, "Speedy", "United", "Federal")
（4）Switch函数：
 Switch(expr-1, value-1[, expr-2, value-2 _ [, expr-n,value-n]]) switch函数和Choose函数类似，但它是以两个一组的方式返回所要的值，在串列中，最先为TRUE的值会被返回。 expr 必要参数，要加以计算的 Variant 表达式。value 必要参数。如果相关的表达式为 True，则返回此部分的数值或表达式，没有一个表达式为 True，Switch 会返回一个 Null值。
2、循环语句
（1）For … Next循环
其语法如下：
For <计数器=开始数> To <结束数> [step 步长]
  [指令]
  [Exit For]
  [指令]
Next [计数器]
从开始到结束，反复执行For和Next之间的指令块，除非遇到Exit For语句，将提前跳出循环。其中，步长和Exit For语句以及Next后的计数器均为可选项。
For…Next循环中可以再包含For…Next循环，即For…Next循环可以嵌套使用。
For Words = 10 To 1 Step -1             ' 建立 10 次循环
    For Chars = 0 To 9                    ' 建立 10 次循环
        MyString = MyString & Chars            ' 将数字添加到字符串中
    Next Chars                            ' Increment counter
    MyString = MyString & " "           ' 添加一个空格
Next Words
（2）For Each…Next语句:主要功能是对一个数组或集合对象进行，让所有元素重复执行一次语句
For Each element In group Statements [Exit for] Statements Next [element] 如1： For Each rang2 In range1 With range2.interior .colorindex=6 .pattern=xlSolid End with Next 这上面一例中用到了 With…End With 语句，目的是省去对象多次调用，加快速度；语法为： With object [statements] End With
（3）
1) Do While循环
只有在满足指定的条件时才执行Do While循环。有两种形式：
■ 第一种形式
Do [While 条件]
  [指令]
  [Exit Do]
  [指令]
Loop
当条件满足时执行指令。
■ 第二种形式
Do
  [指令]
  [Exit Do]
  [指令]
Loop [While 条件]
先执行指令，然后再判断条件，如果条件满足则再次执行指令。
其中Exit Do语句表示提前退出指令块。
2) Do Until循环
与Do While循环一样，也有两种形式；
■ 第一种形式
Do [Until 条件]
  [指令]
  [Exit Do]
  [指令]
Loop
■ 第二种形式
Do
  [指令]
  [Exit Do]
  [指令]
Loop [Until 条件]
执行指令，直到条件满足时退出循环。
3) While … Wend循环
其语法为：
While <条件>
  [指令]
Wend
当条件满足时，则执行指令。

内部函数
1、测试函数
IsNumeric(x)                        ‘是否为数字, 返回Boolean结果，True or False
IsDate(x)                           ‘是否是日期, 返回Boolean结果，True or False
IsEmpty（x）                         '是否为Empty, 返回Boolean结果，True or False
IsArray(x)                                ‘指出变量是否为一个数组。
IsError(expression)                       ‘指出表达式是否为一个错误值
IsNull(expression)                    '指出表达式是否不包含任何有效数据 (Null)。
IsObject(identifier)                   ‘指出标识符是否表示对象变量
2、数学函数
Sin(X)、Cos(X)、Tan(X)、Atan(x)  三角函数，单位为弧度
Log(x) 返回x的自然对数
Exp(x)返回 ex
Abs(x) 返回绝对值
Int(number)、Fix(number) 都返回参数的整数部分，
区别：Int 将 -8.4 转换成 -9，而 Fix 将-8.4 转换成 -8
Sgn(number) 返回一个 Variant (Integer)，指出参数的正负号
Sqr(number) 返回一个 Double，指定参数的平方根
VarType(varname) 返回一个 Integer，指出变量的子类型
Rnd（x）返回0-1之间的单精度数据，x为随机种子
3、字符串函数
Trim(string)                         去掉string左右两端空白
Ltrim(string)                        去掉string左端空白
Rtrim(string)                        去掉string右端空白
Len(string)                          计算string长度
Left(string, x)                      取string左段x个字符组成的字符串
Right(string, x)                     取string右段x个字符组成的字符串
Mid(string, start,x)                 取string从start位开始的x个字符组成的字符串
Ucase(string)                        转换为大写
Lcase(string)                        转换为小写
Space(x)                             返回x个空白的字符串
Asc(string)                          返回一个 integer，代表字符串中首字母的字符代码
Chr(charcode)                        返回 string，其中包含有与指定的字符代码相关的字符
4、转换函数
CBool(expression)                      转换为Boolean型
CByte(expression)                      转换为Byte型
CCur(expression)                       转换为Currency型
CDate(expression)                      转换为Date型
CDbl(expression)                       转换为Double型
CDec(expression)                       转换为Decemal型
CInt(expression)                       转换为Integer型
CLng(expression)                       转换为Long型
CSng(expression)                       转换为Single型
CStr(expression)                       转换为String型
CVar(expression)                       转换为Variant型
Val(string)                            转换为数据型
Str(number)                            转换为String
5、时间函数
Now                 返回一个 Variant (Date)，根据计算机系统设置的日期和时间来指定日期和时间。
Date                返回包含系统日期的 Variant (Date)。
Time                返回一个指明当前系统时间的 Variant (Date)。
Timer               返回一个 Single，代表从午夜开始到现在经过的秒数。
TimeSerial(hour, minute, second)    返回一个 Variant (Date)，包含具有具体时、分、秒的时间。
DateDiff(interval, date1, date2[, firstdayofweek[, firstweekofyear]])
                                    返回 Variant (Long) 的值，表示两个指定日期间的时间间隔数目
Second(time)      返回一个 Variant (Integer)，其值为 0 到 59 之间的整数，表示一分钟之中的某个秒
Minute(time)      返回一个 Variant (Integer)，其值为 0 到 59 之间的整数，表示一小时中的某分钟
Hour(time)        返回一个 Variant (Integer)，其值为 0 到 23 之间的整数，表示一天之中的某一钟点
Day(date)         返回一个 Variant (Integer)，其值为 1 到 31 之间的整数，表示一个月中的某一日
Month(date)       返回一个 Variant (Integer)，其值为 1 到 12 之间的整数，表示一年中的某月
Year(date)        返回 Variant (Integer)，包含表示年份的整数。
Weekday(date, [firstdayofweek])  返回一个 Variant (Integer)，包含一个整数，代表某个日期是星期几

