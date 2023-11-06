计算与上一行的差值

    LAG(dteventtime) over(partition by openid order by dteventtime)

求和

* sum(...) over() 对所有行求和
* sum(...) over(order by ...) 连续求和
* sum(...) over(partition by ...) 同组内所有行求和
* sum(...) over(partition by ... order by ...) 同第1点中的排序求和原理，只是范围限制在组内

计数

    select recommendedby, count(*) 
	from cd.members
	where recommendedby is not null
	group by recommendedby
    order by recommendedby; 

取字符串子集

    substr(tdbank_imp_date,1,8) = '20220420'

分组随机抽取

    ROW_NUMBER() over(partition by is_punished order by rand())

排序筛选

    ROW_NUMBER() OVER (PARTITION BY id ORDER BY rev DESC)
    
截取子字符串

    split(date," ")[1]

按照条件统计 - 主动挂车3局

    count(distinct if(initiative_battleid_cnt>2,openid,null))
    count(if( strSysLang = 'ar', openid_, null ))

按照条件统计 - 人数统计

    count(distinct openid,dteventtime)

返回当前绑定渠道

    ROW_NUMBER() OVER (PARTITION BY openid ORDER BY openid_COUNT_DISTINCT DESC)	
    row_number = 1

正则表达式

    chatcontents LIKE "%挂%"
    chatcontents regexp '.*[0-9]{5,}.*'
    substr(vclientip, 0,locate('.',vclientip, locate('.',vclientip, locate('.',vclientip, 1)+1)+1)-1)
    regexp_extract(rankflow,'1-3113-([0-9]+)',1)

同时排序两个columns - 需要先列转行 然后rank 然后再行转列

    SELECT Id, Name, 
        MAX(CASE WHEN qname = 'q1' THEN SEQ END),
        MAX(CASE WHEN qname = 'q2' THEN SEQ END),
        MAX(CASE WHEN qname = 'q3 'THEN SEQ END),
        MAX(CASE WHEN qname = 'q4 'THEN SEQ END)
    FROM (SELECT t.*, tt.*, 
              DENSE_RANK() OVER (PARTITION BY t.Name ORDER BY tt.qq DESC) AS SEQ
       FROM @temp t CROSS APPLY
            ( VALUES (q1, 'q1'), (q2, 'q2'), (q3, 'q3'), (q4, 'q4') 
            ) tt(qq, qname)
      ) t
    GROUP BY t.Id, t.Name;

创建新的变量

    select name, 
	case when (monthlymaintenance > 100) then
		'expensive'
	else
		'cheap'
	end as cost
    from cd.facilities;  

判断时间

    SELECT * FROM table
    WHERE timestamp BETWEEN '2012-05-25 00:00:00' AND '2012-05-25 23:59:59' OR timestamp >= '2012-09-01'

返回最近date所在行的信息

    select firstname, surname, joindate
	from cd.members
	where joindate = 
		(select max(joindate) 
			from cd.members);  

join两个表

    select bks.starttime 
	from 
		cd.bookings bks
		inner join cd.members mems
			on mems.memid = bks.memid
	where 
		mems.firstname='David' 
		and mems.surname='Farrell'; 

join三个表 + concat用法

    select distinct mems.firstname || ' ' || mems.surname as member, facs.name as facility
	from 
		cd.members mems
		inner join cd.bookings bks
			on mems.memid = bks.memid
		inner join cd.facilities facs
			on bks.facid = facs.facid
	where
		facs.name in ('Tennis Court 2','Tennis Court 1')
    order by member, facility 

在表里增加一行信息

    insert into cd.facilities
    (facid, name, membercost, guestcost, initialoutlay, monthlymaintenance)
    values (9, 'Spa', 20, 30, 100000, 800); 

    insert into cd.facilities
    (facid, name, membercost, guestcost, initialoutlay, monthlymaintenance)
    select (select max(facid) from cd.facilities)+1, 'Spa', 20, 30, 100000, 800

更改表中数据

    update cd.facilities
    set
        membercost = 6,
        guestcost = 30
    where facid in (0,1); 

根据其他行信息更改某一行数据

    update cd.facilities facs
    set
        membercost = facs2.membercost * 1.1,
        guestcost = facs2.guestcost * 1.1
    from (select * from cd.facilities where facid = 0) facs2
    where facs.facid = 1;

删除 - 如果没有在另外一张表里出现过

    delete from cd.members where memid not in (select memid from cd.bookings)
    delete from cd.members mems where not exists (select 1 from cd.bookings where memid = mems.memid);
        
按照月份统计

    select facid, extract(month from starttime) as month, sum(slots) as "Total Slots"
	from cd.bookings
	where extract(year from starttime) = 2012
	group by facid, month
    order by facid, month;  

过滤aggregate functions输出的结果

    select facid, sum(slots) as "Total Slots"
        from cd.bookings
        group by facid
        having sum(slots) > 1000
        order by facid 

Inline定义一个database

    with sum as (select facid, sum(slots) as totalslots
	from cd.bookings
	group by facid
    )
    select facid, totalslots 
	from sum
	where totalslots = (select max(totalslots) from sum);

实现所有级别的aggregation

    select facid, extract(month from starttime) as month, sum(slots) as slots
	from cd.bookings
	where
		starttime >= '2012-01-01'
		and starttime < '2013-01-01'
	group by rollup(facid, month)
    order by facid, month; 

保留两位小数 decimal place

    trim(to_char(sum(bks.slots)/2.0, '9999999999999999D99'))
    select ROUND(CAST(longitude AS numeric),2) from my_points; 


求aggregate后的最大值

    select facid, total from (
	select facid, sum(slots) total, rank() over (order by sum(slots) desc) rank
        	from cd.bookings
		group by facid
	) as ranked
	where rank = 1 

    select facid, sum(slots) as totalslots
	from cd.bookings
	group by facid
	having sum(slots) = (select max(sum2.totalslots) from
		(select sum(slots) as totalslots
		from cd.bookings
		group by facid
		) as sum2);

    select facid, sum(slots) as total
    from cd.bookings
    group by facid
    order by total desc
    limit 1

根据收入等分成三个类别

    select name, case when class=1 then 'high'
		when class=2 then 'average'
		else 'low'
		end revenue
	from (
		select facs.name as name, ntile(3) over (order by sum(case
				when memid = 0 then slots * facs.guestcost
				else slots * membercost
			end) desc) as class
		from cd.bookings bks
		inner join cd.facilities facs
			on bks.facid = facs.facid
		group by facs.name
	) as subq
    order by class, name; 


计算rolling average of total revenue over the previous 15 days
https://pgexercises.com/questions/aggregates/rollingavg.html

    select 	dategen.date,
	(
		-- correlated subquery that, for each day fed into it,
		-- finds the average revenue for the last 15 days
		select sum(case
			when memid = 0 then slots * facs.guestcost
			else slots * membercost
		end) as rev

		from cd.bookings bks
		inner join cd.facilities facs
			on bks.facid = facs.facid
		where bks.starttime > dategen.date - interval '14 days'
			and bks.starttime < dategen.date + interval '1 day'
	)/15 as revenue
	from
	(
		-- generates a list of days in august
		select 	cast(generate_series(timestamp '2012-08-01',
			'2012-08-31','1 day') as date) as date
	)  as dategen
    order by dategen.date; 

时间变量

    select timestamp '2012-08-31 01:00:00'; 
    select cast('2012-08-31 01:00:00' as timestamp);
    # 减法
    select timestamp '2012-08-31 01:00:00' - timestamp '2012-07-30 01:00:00' as interval; 
    # 生成一个月的时间数据
    select generate_series(timestamp '2012-10-01', timestamp '2012-10-31', interval '1 day') as ts;   
    # 获取date
    select extract(day from timestamp '2012-08-31') 
    # 获取秒数
    select extract(epoch from (timestamp '2012-09-02 00:00:00' - '2012-08-31 01:00:00'));    
    cal.month + interval '1 month'   
    # truncates a date to a given minute, hour, day, month
    date_trunc('month',ts.testts) 

字符串操作

    upper(name) like 'TENNIS%'

包含括号 -SIMILAR TO uses the '_' character to mean 'any character', and the '%' character to mean 'any string'.

    select memid, telephone from cd.members where telephone ~ '[()]';          
    select memid, telephone from cd.members where telephone similar to '%[()]%';

padding zipcode到五位数
    select lpad(cast(zipcode as char(5)),5,'0') zip from cd.members order by zip  

remove电话号码中除数字以外的字符

    select memid, regexp_replace(telephone, '[^0-9]', '', 'g') as telephone

recursive用法 https://pgexercises.com/questions/recursive/getupward.html
``` 
with recursive recommenders(recommender, member) as (
	select recommendedby, memid
		from cd.members
	union all
	select mems.recommendedby, recs.member
		from recommenders recs
		inner join cd.members mems
			on mems.memid = recs.recommender
)
select recs.member member, recs.recommender, mems.firstname, mems.surname
	from recommenders recs
	inner join cd.members mems		
		on recs.recommender = mems.memid
	where recs.member = 22 or recs.member = 12
order by recs.member asc, recs.recommender desc          
``` 

Preceding and Following用法
```
select
name, weight,
min(weight) over (order by name ROWS between 1 preceding and 1 following)
from runners order by name
```

Row_number, Rank and Dense_rank的区别
```
select name, time,
 row_number() over (order by time),
 rank() over (order by time),
 dense_rank() over (order by time)
 FROM runners order by time
```
<img width="916" alt="image" src="https://user-images.githubusercontent.com/47627141/194810239-d5316f0c-02a1-4eba-a789-9bcf1a60a53b.png">

统计other cats weigh less than it的比率
```
percent_rank() over (order by weight) * 100
```     
统计cumulative distribution
```
select name, weight, cast(cume_dist() over (order by weight) * 100 as integer) as percent from cats order by weight
```

Lag and Lead用法
These functions allow you to examine the next or previous row. You may then compare this value to the current row
Consider a race where we wanted to see the time of the person in front of us and the amount of time we beat the person behind us by
```
select name, time,
 lag(time, 1) over (order by time) as time_of_person_infront_of_me,
 lead(time, 1) over (order by time) - time as how_much_i_was_infront_of_ther_person_behind_me
 FROM runners order by time
```

<img width="921" alt="image" src="https://user-images.githubusercontent.com/47627141/194845483-bb2acddd-42e0-4c6f-b3db-f5b86c6d5362.png">



NTH_VALUE()函数返回expression窗口框架第N行的值。如果第N行不存在，则函数返回[NULL](https://www.begtut.com/mysql/mysql-null.html)。N必须是正整数，例如1,2和3。
```
select name, time,
 nth_value(time, 3) over (order by time) - time as to_go_faster_to_make_podium,
 nth_value(time, 2) over (order by time RANGE BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) as time_of_second_runner,
 ntile(2) over (order by time) as which_half
 FROM runners order by time;
```
将空值替换成0
```
select name, weight, coalesce(weight - lag(weight, 1) over (order by weight), 0) as weight_to_lose FROM cats order by weight
select name, weight, breed, coalesce(cast(lead(weight, 1) over (partition by breed order by weight) as varchar), 'fattest cat') as next_heaviest from cats order by weight
```
aggregate functions用filter过滤掉不符合条件的数据
```
select country,
avg(time) as avg_time,
avg(time) filter (where weight < 90) as light_runners_time
from runners group by country
```

Array Agg allows us to select several entries into one
```
select array_agg(time) from runners
```
<img width="196" alt="image" src="https://user-images.githubusercontent.com/47627141/195274259-894400e0-e895-4530-88fc-2ec2bb01be15.png">

Window Clause - 出现重复性的over语句时可以使用
```
select name, weight, ntile(2) over ntile_window as by_half, ntile(3) over ntile_window as thirds, ntile(4) over ntile_window as quart from cats window ntile_window AS ( ORDER BY weight) order by weight, name
```
<img width="556" alt="image" src="https://user-images.githubusercontent.com/47627141/195278274-f3dfe22c-cb3f-4a04-9973-32372d56b33f.png">


提取姓氏
```
regexp_extract(nickname, '^(李|王|张|刘|陈|杨|赵|黄|周|吴|徐|孙|胡|朱|高|林|何|郭|马|罗|梁|宋|郑|谢|韩|唐|冯|于|董|萧|程|曹|袁|邓|许|傅|沈|曾|彭|吕|苏|卢|蒋|蔡|贾|丁|魏|薛|叶|阎)([\\x{4e00}-\\x{9fa5}]{1,2})$', 1) as surname
```
