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


