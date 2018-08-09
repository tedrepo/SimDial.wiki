1. us policy 训练特征 和 label
   1.1 user 部分特征
      1. utt_encoding :    用户自然语句的encoding
      2. goals_encoding:   指示 当前对话用户选用了那几个 goal
      3. user_act_slot_encoding:   slot_with_act  指示当前user 的act对应的槽位
      4. cur_goal encoding:   当前 goal 的encoding
      5. cur_meted_gaol :     当前已经完成的goal的encoding
   1.2 sys 部分特征
      1. utt_encoding:    dm自然语句的encoding
      2. dm_act_slot_encoding:    slot_with_act 指示当前sys 的act对应的槽位
      3. cur_goal_encoding:       dm 当前追踪的goal的encoding
   1.3 交互特征
      1. 当前dm       使用的槽位 哪些与约束的槽位值不同
      2. 当前dm的goal 哪个与usr的goal不同
      3. user_change_goal_encoding:   当前用户改变的约束槽的编码
      4. 当前是否使用yn request

2. dst 训练特征  和 label
