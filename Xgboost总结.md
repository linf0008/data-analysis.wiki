<img width="591" alt="image" src="https://user-images.githubusercontent.com/47627141/180200682-f2d124b8-89e8-4f36-a65d-3243b3e9d2b1.png">

scale_pos_weight是第一个元素的系数
scale_pos_weight越高正样本的召回率越高 - 因为当y=1的时候模型预测p(y)=1才能减小loss - 所以增大scale_pos_weight使得模型更倾向于预测1

Reduce False Positive - 减小正样本精确率的方法
1. Trick 增加负样本的数量 这样model倾向于预测为0
This is a little hacky, but it’s so simple it was kind of a face-palm moment when I realized it. So I thought I’d share.

I tried various types of models (SVM, LR, etc), tweaked class weightings, without any noticeable progess. Modifying loss functions became tricky as we have to worry about differentiability and stuff.

Finally I realized if I make duplicate entries for negative elements it forces the model to prefer false negatives over false positives (since FPs count twice) It’s kludgy as hell, but it has the added benefit that it works for absolutely any kind of model at all, and for NLP it weights the vocabulary for the critical class more heavily.

You can add n duplicates to tune how paranoid your model is about FPs.


