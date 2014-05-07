[[実験環境（仮想環境）の構築]]に基づいて、以下の3ノードがセットアップ済みであると仮定する。

 * node0: 192.168.100.50
 * node1: 192.168.100.51
 * node2: 192.168.100.52

# Serfのインストール

各ノード上で行う。

 1. [ダウンロードページ](http://www.serfdom.io/downloads.html)からバイナリを入手し、パスの通ったディレクトリに実行ファイルを設置する。
    
        % wget https://dl.bintray.com/mitchellh/serf/0.5.0_linux_amd64.zip
        % unzip 0.5.0_linux_amd64.zip
        % sudo mv /usr/local/bin/
