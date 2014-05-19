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

serfを利用したクラスタの死活監視の仕組みについて、以下の挙動になるよう変更を行っておく。

 * serfの各ノードは、タグ情報として「自分が属しているクラスタ」の情報（全ノードの名前を連結した文字列、またはそのハッシュ値）を持つ。
 * `sert members` の結果のうち、状態が「live」で且つタグ情報に含まれている所属クラスタの情報が自分と一致するノードだけを、「生存しているノード」と判断する。

また、droonga-engineは以下の挙動になるよう変更を行っておく。

 * 新しいcatalog.jsonが監視対象ディレクトリ(staging-catalog)以下に配置されたら、即座にそれを検知する。
 * effectiveDateが現在時刻より前であれば、監視対象ディレクトリに置かれたstagingなcatalog.jsonの内容を、メモリ上のcatalog.jsonの内容に即座に反映する。と同時に、ファイルへの書き込み権限がある場合は、本番のcatalog.jsonにも変更を反映する。

まず、必要であれば、クライアントからのreadなリクエストがnode1へ配送されないように、droonga-http-serverの設定を変更する。

次に、node1のcatalog.jsonを更新する。

    node1% droonga-catalog-modify-replicas  --dataset=Starbucks \
                                            --add-hosts="" \
                                            --remove-hosts=192.168.100.50 \
                                            --source=~/droonga/catalog.json \
                                            --output=~/droonga/staging-catalog/catalog.json


 * この時点で、node1はクラスタから切り離される。
  （生存ノードから見た時は、node1は死んだノードとして扱われる。）
 * node1自身から見た時は、node1だけのクラスタとなっている。

## step3: node1, node2それぞれでサブクラスタを形成する。

次に、node2だけのクラスタを作る。

    node1% scp catalog.json 192.168.100.52:/tmp/
    node2% droonga-catalog-modify-replicas  --dataset=Starbucks \
                                            --add-hosts=192.168.100.52 \
                                            --remove-hosts=192.168.100.51 \
                                            --source=/tmp/catalog.json \
                                            --output=~/droonga/staging-catalog/catalog.json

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

    node2% droonga-catalog-modify-replicas  --dataset=Starbucks \
                                            --add-hosts=192.168.100.52 \
                                            --remove-hosts="" \
                                            --source=~/droonga/catalog.json \
                                            --output=~/droonga/staging-catalog/catalog.json

新しいcatalog.jsonを展開する。

    node0% scp ~/droonga/staging-catalog/catalog.json 192.168.100.51:~/droonga/staging-catalog/
    node0% scp ~/droonga/staging-catalog/catalog.json 192.168.100.52:~/droonga/staging-catalog/

droonga-engineが新しいcatalog.jsonを自動的に検知する。

## step6: データの投入を再開する

せき止めていたデータの投入を再開する。

以上でノードの追加は完了である。