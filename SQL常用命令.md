计算与上一行的差值

    LAG(dteventtime) over(partition by openid order by dteventtime)

求和

* sum(...) over() 对所有行求和
* sum(...) over(order by ...) 连续求和
* sum(...) over(partition by ...) 同组内所有行求和
* sum(...) over(partition by ... order by ...) 同第1点中的排序求和原理，只是范围限制在组内
    
