# Second Step

22/10/06
[Geth (Go Ethereum) API 変更点](https://www.webcyou.com/?p=11104)

----
22/10/05

[非同期外部プロセス起動で標準出力を受け取る際の注意点](https://qiita.com/skitoy4321/items/10c47eea93e5c6145d48)

----

22/10/04

https://stackoverflow.com/questions/41838955/c-sharp-interacting-with-cli-process-standard-input-not-working
----
22/10/02

- Ethereumとは
  - ether 内部通貨
  - アカウント
    - 20Byteのアドレス
    - 4つのフィールド
      - nonce トランザクション数
      - ether balance ether量
      - contract code コンストラクトコード
      - storage 任意のデータ
    - フィールドのデータはアカウント間のトランザクションで変化
    - ２つのタイプ
      - EOA(Externally Owned Accunt)
      - Contract  
    - EOAはユーザーによりコントロールされるアカウント
    - Contractは、EOAはトランザクションを介して生成。自動。
  - トランザクション
    - EOAがトランザクションを生成し、それをEthereumネットワークに送信する
    - 採掘者は受信したトランザクションの正当性をチェックする
    - 問題なければトランザクションの内容によって変化したアカウントの状態をブロックチェーンに埋め込む
    - 情報
      - ether送信額
      - 相手先アドレス
      - 送信アカウント署名
      - 任意データ
      - STARTGAS値、GASPRICE値
    - 最初の３つはデジタル署名
    - 任意データはトランザクションの相手先がContractの場合にコンストラクトコードに引き渡すデータ
    - 最後の２つは手数料

----
22/09/29

-[【Ethereum】GethプライベートネットワークとMetaMaskを連携する方法を解説](https://mo-gu-mo-gu.com/geth-private-network-metamask-integration/)

うーん。

色々HPを見て回ったけれど、やっぱりここが原典に近い気がするのでまずはここに書いてあることをやるのが良いと思う
[Ethereumn入門](https://book.ethereum-jp.net/)

----
22/09/28
Gethを使ってみる。

- [ブロックチェーンEthereum入門 1](https://www.intellilink.co.jp/column/fintech/2016/051300.aspx)
- [WindowsでEthereum環境構築はじめました。その１](https://plusplus-jp.hateblo.jp/entry/2018/05/18/160000)

Ethereum-Walletが起動しない。記事が古いのでもう使わないものなのかな？

