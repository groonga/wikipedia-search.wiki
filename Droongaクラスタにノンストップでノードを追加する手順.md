ノードを追加する操作において想定されるワークフローを検討する。

## 前提

 * node0/192.168.100.50
 * node1/192.168.100.51

の2つのレプリカがあると仮定する。
ここに

 * node2/192.168.100.52

を追加する。

## 基本方針

 1. node1をクラスタから一旦切り離す。
 2. node1, node2それぞれでサブクラスタを形成する。
 3. node1からnode2へデータを複製する。
 4. node1, node2を元のクラスタに戻す。


## step1: node1をクラスタから切り離す

node1のdroonga-engineを止める。

    node1% sudo service droonga-engine stop

この時点で、node1はクラスタから切り離される。

また、node0（および他の生存ノード）は以下のモードに切り替わる。

 * readなメッセージが来た場合、生存ノードの中だけで配送先を決める。
 * writeなメッセージが来た場合、「配送するだけで、結果を待たない」という設定のメッセージを、生死に関わらずすべてのノードに送る。
 * 死んでいるノードへ配送するように指示されたメッセージは、内蔵のバッファに溜め込まれる。

## step2: node1, node2それぞれでサブクラスタを形成する。

[通常版と同様](./Droonga%E3%82%AF%E3%83%A9%E3%82%B9%E3%82%BF%E3%81%AB%E3%83%8E%E3%83%BC%E3%83%89%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B%E6%89%8B%E9%A0%86#step3-node1-node2%E3%81%9D%E3%82%8C%E3%81%9E%E3%82%8C%E3%81%A7%E3%82%B5%E3%83%96%E3%82%AF%E3%83%A9%E3%82%B9%E3%82%BF%E3%82%92%E5%BD%A2%E6%88%90%E3%81%99%E3%82%8B)

## step3: node1からnode2へデータを複製する。

[通常版と同様](./Droonga%E3%82%AF%E3%83%A9%E3%82%B9%E3%82%BF%E3%81%AB%E3%83%8E%E3%83%BC%E3%83%89%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B%E6%89%8B%E9%A0%86#step4-node1%E3%81%8B%E3%82%89node2%E3%81%B8%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E8%A4%87%E8%A3%BD%E3%81%99%E3%82%8B)

## step4: node1, node2を元のクラスタに戻す。

catalog.jsonのクラスタ構成を更新する。

    node0% droonga-catalog-add-replicas  --dataset=Starbucks \
                                         --hosts=192.168.100.52 \
                                         --catalog=~/droonga/catalog.json

新しいcatalog.jsoを展開する。

    node0% scp catalog.json 192.168.100.51:~/droonga/
    node0% scp catalog.json 192.168.100.52:~/droonga/

droonga-engineを再起動する。

    node0% sudo service droonga-engine restart
    node1% sudo service droonga-engine restart
    node2% sudo service droonga-engine restart

ここで、node1とnode2は、


また、他の生存ノードはバッファに溜め込んでおいたwriteなメッセージを、復帰したノード（node1とnode2）に配送し始める。
バッファが空になったら、通常通りメッセージが流れてくるようになる。

以上でノードの追加は完了である。