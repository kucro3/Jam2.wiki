[占位区]:https://github.com/kucro3/Jam2/wiki/Appendix-A#占位区
[常量操作区]:https://github.com/kucro3/Jam2/wiki/Appendix-A#常量操作区
[本地变量取操作区]:https://github.com/kucro3/Jam2/wiki/Appendix-A#本地变量取操作区
[数组取操作区]:https://github.com/kucro3/Jam2/wiki/Appendix-A#数组取操作区

## 附录A（字节码指令助记符（顺序区域分段列举））

### 目录
* [占位区][占位区]
* [常量操作区][常量操作区]
* [本地变量取操作区][本地变量取操作区]
* [数组取操作区][数组取操作区]

### 附表 
#### 占位区
指令|助记符|描述 
----|---|-----
0x00|nop|无操作

#### 常量操作区
指令|助记符|描述
----|---|-----
0x01|aconst_null|将null推送至栈顶
0x02|iconst_m1|将int型-1推送至栈顶
0x03|iconst_0|将int型0推送至栈顶
0x04|iconst_1|将int型1推送至栈顶
0x05|iconst_2|将int型2推送至栈顶
0x06|iconst_3|将int型3推送至栈顶
0x07|iconst_4|将int型4推送至栈顶
0x08|iconst_5|将int型5推送至栈顶
0x09|lconst_0|将long型0推送至栈顶
0x0A|lconst_1|将long型1推送至栈顶
0x0B|fconst_0|将float型0推送至栈顶
0x0C|fconst_1|将float型1推送至栈顶
0x0D|fconst_2|将float型2推送至栈顶
0x0E|dconst_0|将double型0推送至栈顶
0x0F|dconst_1|将double型1推送至栈顶
0x10|bipush|将单字节的常量值(-128~127)推送至栈顶
0x11|sipush|将双字节的常量值(-32768~32767)推送至栈顶
0x12|ldc|将int,float或String型常量值从常量池中推送至栈顶
0x13|ldc_w|将int,float或String型常量值从常量池中推送至栈顶(使用宽池地址进行索引)
0x14|ldc2_w|将long或double型常量值从常量池中推送至栈顶(使用宽池地址进行索引)
 
#### 本地变量取操作区
指令|助记符|描述
----|---|----- 
0x15|iload|将指定索引的int型本地变量推送至栈顶
0x16|lload|将指定索引的long型本地变量推送至栈顶
0x17|fload|将指定索引的fload型本地变量推送至栈顶
0x18|dload|将指定索引的dload型本地变量推送至栈顶
0x19|aload|将指定索引的引用型本地变量推送至栈顶
0x1A|iload_0|将索引为0的int型本地变量推送至栈顶
0x1B|iload_1|将索引为1的int型本地变量推送至栈顶
0x1C|iload_2|将索引为2的int型本地变量推送至栈顶
0x1D|iload_3|将索引为3的int型本地变量推送至栈顶
0x1E|lload_0|将索引为0的long型本地变量推送至栈顶
0x1F|lload_1|将索引为1的long型本地变量推送至栈顶
0x20|lload_2|将索引为2的long型本地变量推送至栈顶
0x21|lload_3|将索引为3的long型本地变量推送至栈顶
0x22|fload_0|将索引为0的float型本地变量推送至栈顶
0x23|fload_1|将索引为1的float型本地变量推送至栈顶
0x24|fload_2|将索引为2的float型本地变量推送至栈顶
0x25|fload_3|将索引为3的float型本地变量推送至栈顶
0x26|dload_0|将索引为0的double型本地变量推送至栈顶
0x27|dload_1|将索引为1的double型本地变量推送至栈顶
0x28|dload_2|将索引为2的double型本地变量推送至栈顶
0x29|dload_3|将索引为3的double型本地变量推送至栈顶
0x2A|aload_0|将索引为0的引用型本地变量推送至栈顶
0x2B|aload_1|将索引为1的引用型本地变量推送至栈顶
0x2C|aload_2|将索引为2的引用型本地变量推送至栈顶
0x2D|aload_3|将索引为3的引用型本地变量推送至栈顶

#### 数组取操作区

*注:此区指令依赖其索引可能抛出java.lang.ArrayIndexOutOfBoundsException*

指令|助记符|描述
----|---|-----
0x2E|iaload|将int型数组中指定索引处的数值推送至栈顶
0x2F|laload|将long型数组中指定索引处的数值推送至栈顶
0x30|faload|将float型数组中指定索引处的数值推送至栈顶
0x31|daload|将double型数组中指定索引处的数值推送至栈顶
0x32|aaload|将引用型数组中指定索引处的引用推送至栈顶
0x33|baload|将boolean或byte型数组中指定索引处的数值推送至栈顶
0x34|caload|将char型数组中指定索引处的数值推送至栈顶
0x35|saload|将short型数组中指定索引处的数值推送至栈顶