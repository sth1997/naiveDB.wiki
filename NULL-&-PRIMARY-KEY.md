在AttrType中加入了NULLTYPE，估计要大改（比如所有case）

在Condition中加入IS NULL 与 IS NOT NULL。

在增删查改的时候，首先判断一个属性可不可以是null，如果不能是null却尝试插入（删除等）null，就报错。如果属性不能是null，那么插入记录后，也要把null的bit vector的对应bit设置为0。对于可以是null的属性，在插入的时候也要设置对应位置的bit。（即，无论该属性是否可以是null，都要初始化bit vector中对应位置，若属性不能是null，则直接初始化该bit为0，否则根据是否是null来初始化）

如果一个属性为null，则不把它插入到索引中。

---------------------------------------------------------------------------------------------------------------------
下面的部分lhy不需要看

use切换DB

primary key初始时就建立索引，且索引不能被删除。

非终结符value中加入了NULL，所以用到value的可能都需要改

现在的insert是一次插入一条记录（因为redbase的sql只支持一次一条记录），但是我们的SQL支持一次插入多条记录。现在的实现方式是循环调用insert（多次，一次插入一条记录，在interp.c里搜索N_INSERT可以搜索到对函数Insert的调用），之后可以修改insert接口，实现一次插入多条记录。

我们的SQL中，opt_where_clause不能为空。

很奇怪的一点：比如createtable，在interp.c里，穿给sm的数组是在interp.c的栈空间上的（不是new出来的），而在sm里，竟然去把这个数组给delete了？？？

在nodes.c一开始开辟了静态内存nodepool，只有100个node，估计不够用。

理论上要在每条记录的后面加上bit vector来表示是否是null，但现在relcat和attrcat并没有这么做，也就是如果使用QL对这两个表操作的话就会跪