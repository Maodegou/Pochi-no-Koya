---
title: 错题记录1（链表/(ㄒoㄒ)/~~）
description: 记录馋嘴的Pochi吃到的错误
date: 2026-12-20
published: 2026-12-20
---

一：free 顺序：先 p=p->next 再 free(q)，否则野指针；
二：删开头连续节点要用 while 不是 if；
三：return 位置不能放错，导致函数提前结束；
四：prev=p 要在头节点删除之后赋值，否则指向已释放内存；
五：返回值要存住新头（return cur），不能返回 NULL 丢链表；
六：while(p!=NULL && p->data==t) 要判空，全删时不崩溃。
一定要记住啊！！！！！！