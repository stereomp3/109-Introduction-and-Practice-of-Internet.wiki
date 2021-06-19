## IPv4 <br>

IP位置需要向ICAA申請才能拿到 <br>
**需要IP, Network mask(網路遮罩), Default Gateway(Router; 預設路由器), DNS(8.8.8.8||8.8.4.4...)以上4種條件，才可以連上網路** <br>

* hierarchial(階層式) adressing: 分類找(more manageable)
* flat(平坦式) adressing: 直接找
* Routing: 找到最佳路徑!路由器會和路由器交換訊息，出現路由表，知道整個網路的狀況。Routing有分成靜態和動態。
靜態(Static): 需要人工設點，但比較省成本
動態(Dynamic): 動態路由協定(RIP、OSPF)的好處就是其中一條路徑斷掉可以改其他條
路由演算法: Dijkstra's algorithm(找最短路徑)