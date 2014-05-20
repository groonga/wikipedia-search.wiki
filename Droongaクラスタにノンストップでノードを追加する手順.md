ノードを追加する操作において想定されるワークフローを検討する。

## 前提

 * node0/192.168.100.50
 * node1/192.168.100.51

の2つのレプリカがあると仮定する。
ここに

 * node2/192.168.100.52

を追加する。またこの時、

 * node2/192.168.100.51

を複製元として使う。

## 事前実装

serfを利用したクラスタの死活監視の仕組みについて、以下の挙動になるよう変更を行っておく。

 * serfの各ノードは、タグ情報として「自分が属しているクラスタ」の情報（全ノードの名前を連結した文字列、またはそのハッシュ値）を持つ。
 * `sert members` の結果のうち、状態が「live」で且つタグ情報に含まれている所属クラスタの情報が自分と一致するノードだけを、「生存しているノード」と判断する。

また、droonga-engineは以下の挙動になるよう変更を行っておく。

 * 新しいcatalog.jsonが監視対象ディレクトリ(staging-catalog)以下に配置されたら、即座にそれを検知する。
 * effectiveDateが現在時刻より前であれば、監視対象ディレクトリに置かれたstagingなcatalog.jsonの内容を、メモリ上のcatalog.jsonの内容に即座に反映する。と同時に、ファイルへの書き込み権限がある場合は、本番のcatalog.jsonにも変更を反映する。



## 基本方針

 1. node2をクラスタに仮追加する
 2. node1, node2をクラスタから一旦切り離す。
 3. node1, node2それぞれでサブクラスタを形成する。
 4. node1からnode2へデータを複製する。
 5. node1, node2を元のクラスタに戻す。

## step1: node2をクラスタに仮追加する

複製作業に関わらないノード（生存ノード、ここではnode0のみ）のcatalog.jsonに、node2の情報を加えて、最終的な構成の状態にあたるcatalog.jsonを用意する。

    node0% droonga-catalog-modify-replicas  --dataset=Starbucks \
                                            --add-hosts=192.168.100.52 \
                                            --catalog=~/droonga/catalog.json

この時、node2はまだクラスタのための設定が行われていないので、実際にはノードとして動作しない。
そのため、生存ノードから見た時、node2は「死んでいるノード」として扱われる。


## step2: node1, node2をクラスタから切り離す

node1, node2のcatalog.jsonのノード構成を変更し、クラスタから切り離す。

node1, node2のcatalog.jsonを更新する。

    node1% droonga-catalog-modify-replicas  --dataset=Starbucks \
                                            --add-hosts="" \
                                            --remove-hosts=192.168.100.50,192.168.100.52 \
                                            --source=~/droonga/catalog.json \
                                            --output=~/droonga/staging-catalog/catalog.json
    node2% droonga-catalog-modify-replicas  --dataset=Starbucks \
                                            --add-hosts="" \
                                            --remove-hosts=192.168.100.51,192.168.100.52 \
                                            --source=~/droonga/catalog.json \
                                            --output=~/droonga/staging-catalog/catalog.json


 * この時点で、node1, node2はクラスタから切り離される。
  （生存ノードから見た時は、node1は死んだノードとして扱われる。）
 * node1/node2自身から見た時は、node1/node2だけのクラスタとなっている。

この時、生存ノードは以下のモードに切り替わる。

 * readなメッセージが来た場合、生存ノード同士だけで配送先を決める。
 * writeなメッセージが来た場合、「配送するだけで、結果を待たない」という設定のメッセージを、生死に関わらずすべてのノードに送る。
 * 死んでいるノードへ配送するように指示されたメッセージは、内蔵のバッファに溜め込まれる。

## step3: node1, node2それぞれでサブクラスタを形成する。

[通常版と同様](./Droonga%E3%82%AF%E3%83%A9%E3%82%B9%E3%82%BF%E3%81%AB%E3%83%8E%E3%83%BC%E3%83%89%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B%E6%89%8B%E9%A0%86#step3-node1-node2%E3%81%9D%E3%82%8C%E3%81%9E%E3%82%8C%E3%81%A7%E3%82%B5%E3%83%96%E3%82%AF%E3%83%A9%E3%82%B9%E3%82%BF%E3%82%92%E5%BD%A2%E6%88%90%E3%81%99%E3%82%8B)

## step4: node1からnode2へデータを複製する。

[通常版と同様](./Droonga%E3%82%AF%E3%83%A9%E3%82%B9%E3%82%BF%E3%81%AB%E3%83%8E%E3%83%BC%E3%83%89%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B%E6%89%8B%E9%A0%86#step4-node1%E3%81%8B%E3%82%89node2%E3%81%B8%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E8%A4%87%E8%A3%BD%E3%81%99%E3%82%8B)

## step5: node1, node2を元のクラスタに戻す。

最終的な構成のクラスタのためのcatalog.jsonをnode1, node2に展開する。

    node0% scp catalog.json 192.168.100.51:~/droonga/staging-catalog/
    node0% scp catalog.json 192.168.100.52:~/droonga/staging-catalog/

droonga-engineが自動的に新しいcatalog.jsonを認識する。

ここで、node1とnode2は、生存ノードから見た時に、ステータスが「死んでいるノード」から「復帰中のノード」に切り替わる。

 * 生存ノードはバッファに溜め込んでおいたwriteなメッセージを、復帰中のノード（node1とnode2）に配送し始める。
 * バッファが空になるまでは、復帰中のノード宛のメッセージはバッファに貯まっていく。
 * バッファが空になったら、復帰中のノードは「生きている」状態に戻る。
 * 生存ノードの状態に戻った後は、通常通りメッセージが流れてくるようになる。

以上でノードの追加は完了である。