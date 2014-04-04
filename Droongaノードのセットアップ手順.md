## セットアップ時に決める事

catalog.jsonに含まれない以下のパラメータが必要である。

 * ユーザ名
   * セットアップするDroonga専用のユーザを作成するため必要。
   * `~(username)/` 以下に各種ソフトウェアをセットアップする。
   * ログは `/var/log/(username)` のパスにも使う。
 * fluent-plugin-droongaのバージョン
   * `~(username)/engine/` 以下にセットアップする。
   * rubyのバージョン
 * express-droongaのバージョン
   * nodeのバージョン
