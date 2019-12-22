## 引言
在tensorflow中实现一些逻辑判断的预计会有一些困难，在python中非常简单直观的逻辑，在tensor上操作有时候也会让人很抓狂。最近我就遇到这样的问题。感觉还是值得记录一下，供自己review，也供感兴趣的小伙伴参考。
## 背景：
在tfmodel中希望加入一些约束处理，不影响模型训练，但在inference时对预测值进行后处理。
用python简单描述如下：
* Cond_TH = 3 #条件阈值
* cond_feedback #条件反馈值
* cond_gap = Cond_TH - cond_feedback
* if cond_gap > 0.4:
*   maks_th >= 0.0016
* else if cond_gap > 0.3:
*   maks_th  >= 0.0017
* else if cond_gap > 0.2:
*   maks_th  >= 0.0018
* else if cond_gap > 0.1:
*   maks_th  >= 0.0019
* else if cond_gap > 0:
*   maks_th  >= 0.002
按照以上逻辑生成mask，然后再作用于最终结果，predict_score tensor对应的mask特征值大于maks_th，对应的predict_score值置为0
## tensorflow中的实现：
要用到的函数：1）比较：tf.less_equal()；2）定位：tf.where();3)取值：tf_reduce_min();
可参考函数：1）tf.cond();
* ``cond_th = tf.constant([3.2, 3.2, 3.2]) #``
* ``cond_feedback = tf.constant([3.1, 3.2, 3.3])``
* ``gap = cond_th[0] - cond_feedback[0] # 根据第一项计算gap``
* ``gap = 3.2 - cond_feedback[0]``
* ``benefit_list = tf.constant([0.0016, 0.0017, 0.0018, 0.0019, 0.0020])``
* ``gap_th = tf.constant([0.4, 0.3, 0.2, 0.1, 0])``
* ``cond = tf.less_equal(gap_th, gap)``
* ``cond1 = tf.where(cond, benefit_list*1, 1+benefit_list*0)``
* ``benefit_th = tf.reduce_min(cond1)``
* ``pred_score = tf.constant([0.08, 0.06, 0.15])``
* ``benefit_rate = tf.constant([0.0015, 0.0019, 0.002])``
* ``cond2 = tf.less(benefit_rate, benefit_th)``
* ``res = tf.where(cond2, pred_score*1, pred_score*0)``
