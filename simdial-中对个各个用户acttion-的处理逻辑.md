1. step 函数

   外界传入数据 inputs 
   step函数首先根据 inputs更新 user state中的当前的 1.对话者  2. 对话历史 3.将系统动作存入buffer中
   然后在while循环中中调用 policy 函数


2. policy 函数
   每次从 buffer 中 取出一个 system action ，然后生成对应 user action
   1.  sys action 是 IMPLICIT_COFIRM
        从 action 参数中取出 需要澄清的 slot name 和slot value
        判断 该slot 是否是用户slot 如果不是跑出异常
        如果是 当前曹值同用户约束的值一样 或者用户约束的值是none(ignore) 
               不做任何处理

        如果不满足约束，生成否认曹值的动作(reject) 或 否认+inform (reject + inform) 并返回

 