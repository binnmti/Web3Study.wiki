# Nethereumで実践
- [Nethereum](https://github.com/Nethereum)で全部出来ないかな？
- web3.Eth.GetContractでコントラクトアドレスとABIを渡す
- ABI(Application Binary Interface)とは、スマートコントラクトの実行や変数の取得に必要な情報をまとめたもの
- [Problem returning tokenURI(string) from contract](https://ethereum.stackexchange.com/questions/122452/problem-returning-tokenuristring-from-contract)
- ipfsでトークンURLは変える。これはhttpで聞けてJSONが返ってくる。その中にimageUrlがあってそれが画像
----
# 参考資料
- [NFTをUnityで表示する](https://qiita.com/1221_japan/items/620f8b1aff5a26c94341)
  - これを読むと「コントラクトアドレス」と「トークンID」が分かれば画像は表示できるぽい
```
例)
contractaddress : 0x2a46f2ffd99e19a89476e2f62270e0a35bbf0756
tokenID : 40913
```
- Ethereumと接続し、tokenURIを取得する。
  - これはEthereumに「コントラクトアドレス」と「トークンID」を渡せばtokenURIが取得出来ると書いてあるんだと思う。
  - ↑APIがあるのか？JSONで返るのか？そこがまだ良く分からない。(この辺か？[EthereumノードにJSON-RPC API経由でアクセスする](https://qiita.com/kanehara/items/5f09401813b52a326ac5))
  - そしてこれは画像ではない。画像はEthereumが持っているわけではなくIPFS が持っているんだと思う
  - [infura](https://infura.io/)()とweb3.jsを使っているが、一旦使わずに行けないかな？
  - [OpenZeppelin](https://github.com/OpenZeppelin/openzeppelin-contracts)はEthereumに関する開発を便利にするフレームワークを提供してくれるライブラリ

----
# 今後やること？
- [Nethereum 入門 (1) - 事始め](https://note.com/npaka/n/n2f83e595d548)
- [NFTを作ってみた](https://zenn.dev/web3ten0/articles/2bc1e95481638f)

# API
- [ERC721](https://docs.openzeppelin.com/contracts/4.x/erc721)
  - ERC721に則ればTokenURIが取れる？
- [ローカルブロックチェーン上でNFT（ERC-721）を作成した -独自コントラクト-](https://qiita.com/ksuhara/items/55296e5098bc27061d13#%E3%83%86%E3%82%B9%E3%83%88%E7%92%B0%E5%A2%83%E3%81%B8%E3%81%AE%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4)
  - Ethereumに関する開発を便利にするフレームワークを提供してくれるライブラリがOpenZeppelin
- [【solidity】スマートコントラクトで複雑なNFTを作るまで](https://cam-inc.co.jp/p/techblog/603394496142509097)←★良記事

# IPFS
[IPFS Core](https://richardschneider.github.io/net-ipfs-core/)

