JS核心语法：let强调变量，值可以修改
         const强调常量，值不能修改
在终端执行代码：bun 文件名.js
基础数据类型：1、字符串string：用单引号、双引号、反引号包裹
               const str1 = “你好”
               const str2 = ‘哈喽’
               const str3 = `嗨`
             2、数字number：整数、小数均可
               const num1 = 888
               const num2 = 99.99
             3、布尔值boolean：只有true和false两个值
               const isStudent = true
               const isPass = false
             4、空值null：表示“空”，手动赋值
               const emputy = null
             5、未定义undefined：表示未赋值
               let unassigned
类型检测：用typeof，输入
    console.log（typeof str/num等变量）
    可以输出该变量定义的类型
算数运算符（包括加减乘除、取余等）
          const a = 10
          const b = 3
          console.log(a + b)  // 13
          console.log(a - b)  // 7
          console.log(a * b)  // 30
          console.log(a / b)  // 3.333...
          console.log(a % b)  // 1（取余，求余数）
          console.log(a ** b) // 1000（幂运算，10的3次方）
比较运算符（可以输出布尔值true/false）
        console.log(true && true)   // true（两个都真才真）
        console.log(true && false)  // false
        console.log(true || false)  // true（一个真就真）
        console.log(!true)          // false（取反）
条件语句：if/else，单分支、双分支、多分支输出
    单分支：if () 
            { console.log() }
    双分支：if () 
            { console.log() }
        else
            { console.log() }
    多分支：if () 
            { console.log() }
        else if ()
            { console.log() }
        else if ()
            { console.log() }
        else 
            { console.log() }