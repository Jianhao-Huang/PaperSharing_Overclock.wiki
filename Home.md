
====== Overclocking NAND Flash Memory I/O Link in LDPC-Based SSDs ======
論文原文 : [[http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=6882148|Click Here]]
\\ 
===== 論文大綱 =====
\\ 
在這篇論文中，作者是採用 [[https://zh.wikipedia.org/wiki/%E4%BD%8E%E5%AF%86%E5%BA%A6%E5%A5%87%E5%81%B6%E6%AA%A2%E6%9F%A5%E7%A2%BC|LDPC]]這種Error Correction Code的NAND Flash來實作
  這篇論文作者主要是對over-clock時所產生的error做特性分析
  進而達成兩件事情 : 
  1. 減少LDPC decode的次數，所以能減少能量的消耗
  2. 提高因為overclock所造成的error的容忍度，降低解碼失敗率
  
===== Background =====
\\ 
在這裡我們先來看看Overclocking的基本想法
  首先，我們要知道Flash cell的Raw Bit Error Rate(RBER)會因為P/E cycle 和 retention而改變
  先看看下圖
圖1{{:rber_retention.jpg|}}
圖中藍線代表1000 P/E cycle，紅線則是5000P/E cycle
  因為在此的RBER皆是經由平均後得到的，下一張圖會呈現他們實際的分布
圖2{{:rber_retention_2.jpg|}}
這張圖的point A,B,C,D可以各自對應到圖1的A,B,C,D
  因為，我們工程師設計時大多都是考慮worst case所以我們可以發現 : 
  大部分的時後 ECC 還有很多可以利用的空間 <= 感覺大家都把腦經動到ECC頭上了 O.O
  因此作者就想要把沒有利用到的ECC拿來利用
  所以他可以讓SSD做overclocking(即使RBER會因此而提高)
  作者只要確保ECC能handle住I/O和cell裡的error即可
  這樣就能提升SSD的傳輸速度 ^_^
  
===== Proposed Techniques on Enhancing Link Error Mitigation =====
\\ 
  讓我們先來看看 overclocking的流程圖吧
圖3{{:flow_diagram.jpg|}}
  很顯然的，只要我們能夠透過ECC decoding更有效的降低I/O link的error
  我們就能 : 
    1. 降低資料重傳的次數
    2. 降低decode iteration的次數
  
  

===== 實驗結果=====
\\ 
  

