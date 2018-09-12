為了利用Geth創造自己的私鍊，需要先下載 [Geth](https://geth.ethereum.org/downloads/) 和 [npm](https://nodejs.org/en/download/)
記得找到自己對應的環境 
* windos 
* OS 
* Linux

(記得在安裝Geth要連同Development tools一起安裝)<br>
下載之後就開啟我們的cmd(此篇教學在windows環境下為主)，並且開始創造我們的乙太私鍊吧!<br><br>



* ### 步驟一：準備環境
在準備環境的過程我們先建立三個資料夾，node1、node2、node3

>-> mkdir node1<br>
>-> mkdir node2<br>
>-> mkdir node3<br>

接下來就各自進到這些資料夾建立帳號

>-> cd node1<br>
>-> geth --datadir ./data account new<br>

(使用data目錄為放置geth內容的地方，並且新增帳號)

在其中會要求你輸入要access此帳號的密碼，為了方便測試一開始可以先不設定就好
其他兩個也依此方式建立帳號

進到創立的node/data/keystore，可以看到有個檔案，檔名為UTC-datetime-address，而檔案最後面的字串就是我們的address<br>
所建立的address各為<br>
`node1 : 9c862bbbc255a985f3aff4db1ad797bd12fc73d0`<br>
`node2 : e704795fc9c58a3f39adafbb6f1f3aec190ca15d`<br>
`node3 : d1b97f4589542db15fe75050b7d78726bd812148`<br><br>

* ### 步驟二：創建初始區塊
為了建立初始區塊，我們可以利用geth內建的功能puppeth<br>
輸入後可以看到下面的訊息<br>
![puppeth](https://github.com/twilighthook/GethAndSolidity/blob/master/puppeth.jpg)<br>
首先先建立一個屬於自己的名稱<br>

![puppethSetting](https://github.com/twilighthook/GethAndSolidity/blob/master/puppeth%20setting.jpg)<br>
接下來就是一些設定的東西
1. 我們先選擇建立創始區塊
2. 選擇POA權威證明
3. 10秒鐘生產一個區塊的速度
4. 選擇帳號用來授權打包區塊生成的
5. 選擇帳號給予default的資產

![genesis](https://github.com/twilighthook/GethAndSolidity/blob/master/genesis.jpg)<br>
在執行puppeth的地方會生成一個json檔<br>
就是生成我們的創始方塊了!<br>

* ### 步驟三：將創始區塊連接到各個node
>-> geth --datadir node1/data init myChain.json <br>
>-> geth --datadir node2/data init myChain.json <br>
>-> geth --datadir node3/data init myChain.json <br>

init 就是代表初始化，將 myChain.json 初始化到各個節點

* ### 步驟四：啟動geth client，並且設定其連線
現在為了啟動geth client，先進到node1的資料夾

>->cd node1<br>

然後用連接client的指令，而因為node1是在一開始設定為授權打包的帳號，所以後面要加上--unlock <address> 
>->geth --datadir ./data --networkid 12345 --port 5001 --unlock 9c862bbbc255a985f3aff4db1ad797bd12fc73d0 console<br>

這個指令可以讓node用5001 port連接到network為12345的地方<br>

接下來用一樣的方式啟動node2，後面要加--ipcdisable，不然多開時可能會存取失敗<br>
>->cd node2<br>
>->geth --datadir ./data --networkid 12345 --port 5002 console --ipcdisable<br>

這裡要注意要用不一樣的port，不然會被占用<br>

* ### 步驟五：設定節點之間的聯繫
因為目前是在私鍊上，沒有進行打包共識等動作，節點之間還是尚未溝通的，所以我們必須將節點加到其他的位置<br>
先在node1剛剛啟動時找到其中一段敘述
>INFO [09-12|17:13:05.834] UDP listener up                          self=enode://769a6b70aef315593ede9b9fa5cf3b69bc91eca48b0d0e63094b65f133fa152a4bf88a2d818e4266d1c68705a2f9be97397ca2731e48e95c9f0f7c6b005bc982@[::]:5001

而這就是node1的資訊和位置<br>
複製enode後的那一段訊息，將裡面的[::]換成127.0.0.1，也就是本機位置<br>
在node2輸入<br>
>admin.addPeer("enode://769a6b70aef315593ede9b9fa5cf3b69bc91eca48b0d0e63094b65f133fa152a4bf88a2d818e4266d1c68705a2f9be97397ca2731e48e95c9f0f7c6b005bc982@127.0.0.1:5000")<br>

之後再到node1輸入<br>
>admin.peers

可以看到有一個新的節點被加入了<br>
就代表連接成功了<br>
之後在node1輸入miner.start()<br>
會看到下列訊息
>INFO [09-12|17:56:10.018] 🔗 block reached canonical chain          number=19 hash=e9bb07…be9809<br>
>INFO [09-12|17:56:10.032] 🔨 mined potential block                  number=26 hash=db274a…6f4c29<br>

而在node2會有下列訊息<br>
>INFO [09-12|17:56:00.025] Imported new chain segment               blocks=1  txs=0 mgas=0.000 elapsed=998.5µs  mgasps=0.000 number=25 hash=9fb6a4…84f7ea cache=0.00B

這就代表已經成功的建置自己的私鍊了

建立之後看進行交易或是發佈智能合約都行，此篇教學就到這，若有其他疑問歡迎提出XD