在AttrType中加入了NULLTYPE，估计要大改（比如所有case）

在Condition中加入IS NULL 与 IS NOT NULL。

在增删查改的时候，首先判断一个属性可不可以是null，如果不能是null却尝试插入（删除等）null，就报错。如果属性不能是null，那么插入记录后，也要把null的bit vector的对应bit设置为0。对于可以是null的属性，在插入的时候也要设置对应位置的bit。（即，无论该属性是否可以是null，都要初始化bit vector中对应位置，若属性不能是null，则直接初始化该bit为0，否则根据是否是null来初始化）

我在RM_Record里加了三个接口，接口内部会自己算出来bit vector的offset，并对某一个bit set或return。不过传入的参数bitPos表示你要查询的attr是该rel中的第几个attr，这实际上应该保存在DataAttrInfo中，但我们没有保存，现在修改也有点麻烦，所以我的做法是在FindAttr中新增了一个默认参数，能够返回你所找的这个attr在对应的rel中是第几个（你可以看我今天commit里对FindAttr的修改）。由于是默认参数，所以之前你调用FindAttr的地方不用修改。

如果一个属性为null，则不把它插入到索引中。

我已经在ql_manager.cc:451加入了对insert里recordLength的修改。

我看你在insert里好像没有判断value的数量和attr的数量不一致的情况？在正常SQL里试一下会出什么情况，我估计会报错。如果会报错的话，增加对这个边界条件的特判。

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