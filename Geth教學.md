為了利用Geth創造自己的私鏈，需要先下載 [Geth](https://geth.ethereum.org/downloads/) 和 [npm](https://nodejs.org/en/download/)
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

這就代表已經成功的建置自己的私鏈了

* ### 步驟六：佈署智能合約，運用Remix編輯Solidity
謝智能合約前我們先用miner.stop()將node1的console停下來
為了撰寫智能合約，我們藥用的Solidity的語言，這方面可以用[Remix編輯器](https://remix.ethereum.org)來寫Solidity
這部分我們可以來看到另一篇有關智能合約[簡單交易](https://github.com/twilighthook/SolidityTutorial/wiki/%E4%BA%A4%E6%98%93%E7%9A%84%E4%BE%8B%E5%AD%90(transaction-sample))的教學

看完之後我們來直接將他佈署在自己的私鏈上吧
在Remix的Compiler點選Details，找到WEB3DEPLOY的選項
WEB3就是佈署智能合約的一個套件，而web3j是用來在java端使用的，可在手機端運行
web3js則是在javascript使用的，大多使用在網頁端

並將其中所有的東西複製下來，大概長下面這樣
>var transactionContract = web3.eth.contract([{"constant":false,"inputs":[{"name":"destination","type":"address"}],"name":"sendMoney","outputs":[],"payable":true,"stateMutability":"payable","type":"function"},{"anonymous":false,"inputs":[{"indexed":false,"name":"from","type":"address"},{"indexed":false,"name":"to","type":"address"},{"indexed":false,"name":"sendValue","type":"uint256"}],"name":"sendEvent","type":"event"}]);
var transaction = transactionContract.new(
   {
     from: web3.eth.accounts[0], 
     data: '0x608060405234801561001057600080fd5b506101a6806100206000396000f300608060405260043610610041576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff168063338ccd7814610046575b600080fd5b61007a600480360381019080803573ffffffffffffffffffffffffffffffffffffffff16906020019092919050505061007c565b005b343373ffffffffffffffffffffffffffffffffffffffff1631101515156100a257600080fd5b7fba648552599a04070a3dc2efdbbcd528b1c64d9a64d42a6e9ed719987ef90f90338234604051808473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020018373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001828152602001935050505060405180910390a18073ffffffffffffffffffffffffffffffffffffffff166108fc349081150290604051600060405180830381858888f1935050505050505600a165627a7a72305820952c5b553fd688b84cb01945ae3ce9cf54e9fc3fff824a793f5c4807ed88edb20029', 
     gas: '4700000'
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
 })

將他複製之後回到node1的console貼上，若沒有出現error就代表成功了
接下來一個步驟就是再次執行miner.start()
以node1為礦工的身分將合約打包至區塊上面

打包完之後，輸入transactionContract，也就是你剛剛打包的合約名稱
可以看到你的合約中有哪些的function可以使用，和一些基本資料(例如是打包在哪一個區塊和其位址等)<br>
![contract](https://github.com/twilighthook/GethAndSolidity/blob/master/contract.jpg)<br>

接下來依樣將合約發佈在node2的console，只是這次不用複製下面部分的var function
>var transactionContract = web3.eth.contract([{"constant":false,"inputs":[{"name":"destination","type":"address"}],"name":"sendMoney","outputs":[],"payable":true,"stateMutability":"payable","type":"function"},{"anonymous":false,"inputs":[{"indexed":false,"name":"from","type":"address"},{"indexed":false,"name":"to","type":"address"},{"indexed":false,"name":"sendValue","type":"uint256"}],"name":"sendEvent","type":"event"}]);<br>



**以上就是一個建立私鏈並佈署智能合約的基礎概念<br>**
**區塊鏈本身還有很多不同的共識機制<br>**
**硬分叉軟分叉之類很有趣的東西<br>**
**智能合約也有很多小訣竅<br>**
**例如fee和gas的關係<br>**
**要如何撰寫智能合約才能達到最小gas消耗<br>**
**很多的問題都很值得寫篇文章來敘述<br>**
**此篇只是眾多學問中的冰山一角<br>**
**不管看這篇的文章是誰<br>**
**希望都能讓我知道你看過XD<br>**
**這會是驅動我在這片領域持續前進的一大動力<br>**