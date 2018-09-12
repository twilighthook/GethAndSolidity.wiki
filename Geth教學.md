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
4. 選擇帳號用來打包區塊生成的
5. 選擇帳號給予default的資產

![genesis](https://github.com/twilighthook/GethAndSolidity/blob/master/genesis.jpg)<br>
在執行puppeth的地方會生成一個json檔<br>
就是生成我們的創始方塊了!<br>

* ### 步驟三：將創始區塊連接到各個node
>-> geth --datadir node1/data init myChain.json <br>
>-> geth --datadir node2/data init myChain.json <br>
>-> geth --datadir node3/data init myChain.json <br>

init 就是代表初始化，將 myChain.json 初始化到各個節點
