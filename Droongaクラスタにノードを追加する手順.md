ノードを追加する操作において想定されるワークフローを検討する。

## 前提

 * node0/192.168.100.50
 * node1/192.168.100.51

の2つのレプリカがあると仮定する。
ここに

 * node2/192.168.100.52

を追加する。

## 基本方針

 1. データの投入を止める
 2. node1をクラスタから一旦切り離す。
 3. node1, node2それぞれでサブクラスタを形成する。
 4. node1からnode2へデータを複製する。
 5. node1, node2を元のクラスタに戻す。
 6. データの投入を再開する

## step1: データの投入を止める

writeなリクエストが来ないように、クローラを停止したり、バッファになっているfluentdの所でせき止めたりして、データの投入を停止する。

## step2: node1をクラスタから切り離す

node1のdroonga-engineを止める。

    node1% sudo service droonga-engine stop

この時点で、node1はクラスタから切り離される。

## step3: node1, node2それぞれでサブクラスタを形成する。

node1のcatalog.jsonを更新する。

    node1% droonga-catalog-remove-replicas  --dataset=Starbucks \
                                            --hosts=192.168.100.50 \
                                            --catalog=~/droonga/catalog.json

catalog.json.2014-05-19T15-30-42
catalog.json.2014y05m19d15h30m42s などの名前でバックアップが作成される。

    node1% sudo service droonga-engine restart

これで、node1だけのクラスタができた。

※node0はnode1のserfが起動した事を検知するが、何らかの方法で、serfのクラスタには組み込まれない事を検知することにする。

→案：serfの各ノードにタグ情報として「自分が属しているクラスタ」の情報（全ノードの名前を連結した文字列、またはそのハッシュ値）を持たせておき、それが一致している場合のみ、お互いに「生きているノード」と判断するようにする。

次に、node2だけのクラスタを作る。

    node1% scp catalog.json 192.168.100.52:~/droonga/
    node1% droonga-catalog-add-replicas  --dataset=Starbucks \
                                         --hosts=192.168.100.52 \
                                         --catalog=~/droonga/catalog.json
    node1% droonga-catalog-remove-replicas  --dataset=Starbucks \
                                            --hosts=192.168.100.51 \
                                            --catalog=~/droonga/catalog.json
    node1% sudo service droonga-engine restart

これで、node2だけのクラスタができた。

## step4: node1からnode2へデータを複製する。

drndumpでデータを複製する。

    node1% drndump --host=192.168.100.51 \
                   --dataset=Starbacks \
             droonga-client --host=192.168.100.52

※droonga-requestコマンドが標準入力からjsonsを受け取れる前提。

※step3, step4を1操作で行うコマンドの案

    node1% droonga-replicate --from-host=192.168.100.51 \
                             --from-port=10031 \
                             --to-host=192.168.100.52 \
                             --to-port=10031 \
                             --datasets=Starbacks \
                             --tag=starbacks

## step5: node1, node2を元のクラスタに戻す。

catalog.jsonのクラスタ構成を更新する。

    node0% droonga-catalog-add-replicas  --dataset=Starbucks \
                                         --hosts=192.168.100.52 \
                                         --catalog=~/droonga/catalog.json

新しいcatalog.jsonを展開する。

    node0% scp catalog.json 192.168.100.51:~/droonga/
    node0% scp catalog.json 192.168.100.52:~/droonga/

droonga-engineを再起動する。

    node0% sudo service droonga-engine restart
    node1% sudo service droonga-engine restart
    node2% sudo service droonga-engine restart

## step6: データの投入を再開する

せき止めていたデータの投入を再開する。

以上でノードの追加は完了である。