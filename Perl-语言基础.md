本文参考`Perl`经典教程《Perl语言入门》第三章到第九章的相关内容。涵盖如下主题：
* 列表与数组
* 子程序
* 输入与输出
* 哈希
* 正则
* 正则应用
* 正则处理文件

## 列表与数组

没有赋值就为undef

数组
数组表示: `$arr`
最后元素index：`$#arr`

列表
列表变量：`@list`
范围表示：`(1 .. 100)`
枚举表示: `(1, 100)`
列表简写：
```
qw(a b c d e f g)
```
栈/队列操作：
```
$num = pop(@arr)；
push(@arr, 123)；
$m = shift(@arr);
unshift(@arr,5);
```
操作
遍历
foreach
```
foreach $rock (qw(a b c)) {
  $rock = "$rock"; # 循环的变量
  $rock .= "\n"; # 加换行符号
}
# 默认控制变量
foreach(1..10) {
  print "$_";
}
```
翻转
```
@fred = reverse(@fred);
@arr = sort(@arr);
```

## 输入与输出
输入一行，是否为真，真的话就进入while循环。
```
while(<STDIN>) {
  print "I saw $_";
}
```
参数输入
```
while(<>) {
  chomp; # 去掉最后换行符
  print "$_";
}
# 可以手动传入参数，在文件开始写入这一句：
@argv = qw# a b c #
```
输出
`print`是普通输出。`printf`是格式化输出。
输出数组：
```
printf “The items are:\n”. (“%10s\n”x @items), @items;
```
文件句柄
```
$ ./your_program <dino >Wilma # dino输入，输出Wilma
$ cat fred barney | sort | ./your_program | grep something | lpr #管道
$netstat | ./your_program 2>/tmp/my_errors # 错误日志输出到文件
```
文件句柄的打开
```
open CONFIG, “dino”;
open CONFIG, “<dino”;
open BEDROCK, “>fred”;
open LOG, “>>logfile”;
```
退出
```
if(!open LOG, “>>logfile”){
  die “Cannot create logfile:$!”; # $!是系统给出的信息
}
```

## 哈希
类似JavaScript的Object。key-value。
```
$hash{$some_key}
# 引用整个hash
my %hash = (
  "name" => "harry"
);
my @k = keys %hash; # 取keys
my @v = values %hash; # 取values
```
each函数 exists函数 delete函数
```
#each
while (($key, $value) = each %hash){
  print “$key => $value\n”;
}
exists函数
if(exists $books{$dino}){
  print “Hey, there’s a libaray card for dino!\n”;
}
delete函数
delete $books{$person};
```

正则表达式
* 写在斜杠之间 `//`
* `*`为任意个。`+`为>=1个。`？`为0/1个。{8}特定次数。
* `|`选择符
* `[A-Za-z0-9_]`等价与`\w`
* 补集常用：`[^\d]`, `[^\w]`, 和`[^\s]`
* `m//`可以使用`m%https://%`来匹配.更换符号。和qw一样。
* `s//`意思是search and replace。`s/匹配/替换`。
* 修饰符。
* ^开头串锚点。$结尾锚点。`\bword\B`词语锚点。
* 绑定操作符`=~`。含义：这个模式默认将对`$_`进行匹配,但此时将对左边的字符串进行匹配。
* 匹配模式之后，`$1`直接保存在内存里。
* 优先级(高到低)：
  * ()
  * *+?
  * ^$\b\B
  * |