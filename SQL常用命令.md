计算与上一行的差值

    LAG(dteventtime) over(partition by openid order by dteventtime)