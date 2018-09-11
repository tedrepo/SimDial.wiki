目前选取的 特征和 label

一、user side feature

    1. utt encoding
    2. goals encoding 当前选取了那几个 goal slot
    3. cur_goal encoding : 当前轮的goal slot编码
    4. cur_meted_goal encoding: 当前已经王城的goal
    5. user act slot encoding 当前用户 act slot 编码
    6. Cur emited slot  当前已经输出的slot编码
    7. cur ignore usr slot 当前可以ignore的slot

二、sys side feature

    1. Utt encoding
    2. Sys act slot encoding

三、Interact feature

    1. 系统追踪的槽位哪些与用户的槽位不同的encoding
    2. 系统追踪的goal 与 user的goal是否不同
    3. 用户改变约束值的编码
    4. 用户是否使用yes or no 方式回答
    5. Goal 是否改变了
    6. 当前轮是否结束了

四、 label
   1. State tracker label
      1.1 当前已经完成的goal的编码   0：没满足 1：满足了  2.没选中
      1.2 当前已经输出的slot的编码   0：没输出 2：输出了  3. Ignore
   2. goal 是否change了
      0 没有change 1.change了

   3. act slot label



1. 状态追踪的特征和label

2. goal policy 的特征和label

3. act slot 的特征和label
