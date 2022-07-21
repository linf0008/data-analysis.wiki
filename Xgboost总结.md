<img width="591" alt="image" src="https://user-images.githubusercontent.com/47627141/180200682-f2d124b8-89e8-4f36-a65d-3243b3e9d2b1.png">

scale_pos_weight是第一个元素的系数
增大scale_pos_weight可以增加正样本的召回率 - 因为当y=1的时候模型预测p(y)=1才能减小loss - 所以增大scale_pos_weight使得模型更倾向于预测1


