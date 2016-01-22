* Date: 2015/05/16 - 2015/05/17
* Place: [おんやど恵](http://www.onyadomegumi.co.jp/)

  * チェックインは、15:00から
  * 会議室借りられるのは、13:00から

* 集合場所と時間: 湯河原駅に12:00

  * 例) 新橋10:06 - 湯河原11:52 (東海道本線)

* 昼食はどこ?

  * ここで！ → [割烹 しらこ](http://tabelog.com/kanagawa/A1410/A141002/14003420/) → 今日から20日まで休みだった

----

自分のために当日やりたいことを整理しておく。（関）

1. コメントをもらって吸収できていないパッチを投稿

   * ~~https://issues.apache.org/jira/browse/HADOOP-7947~~ Fixed
   * ~~https://issues.apache.org/jira/browse/HADOOP-10971~~ Fixed

2. コメントしたチケットの修正後パッチをレビュー

   * ~~https://issues.apache.org/jira/browse/HADOOP-11807~~ Fixed

3. そんなに大変でなさそうなチケットを実施

   * ~~https://issues.apache.org/jira/browse/HADOOP-11928~~ resolved
   * ~~https://issues.apache.org/jira/browse/MAPREDUCE-168~~ MRv2 では job -list all のヘッダが変わっていたため、対応しない
   * ~~https://issues.apache.org/jira/browse/MAPREDUCE-6200~~ Fixed

4. パッチ投稿済みのチケットについて、実行結果を追加するなりして ping

   * ~~https://issues.apache.org/jira/browse/HADOOP-10993~~ resolved
   * ~~https://issues.apache.org/jira/browse/HADOOP-11406~~ Fixed
   * ~~https://issues.apache.org/jira/browse/HADOOP-11884~~ Fixed

5. 追加

   * ~~https://issues.apache.org/jira/browse/HADOOP-11142~~ Fixed
   * https://issues.apache.org/jira/browse/HADOOP-11978 起票者がコメントしてくれたので対応する
   * ~~https://issues.apache.org/jira/browse/HADOOP-11988~~ resolved

----

大物をやりたい。(鯵坂)

* ~~[HADOOP-7266](https://issues.apache.org/jira/browse/HADOOP-7266): Deprecate Metrics V1~~ Deprecateは終わった。Removeはまだ。
* Auto-document Hadoop Metrics -> 軽く眺めてみたけど、厳しい感じがする。
* ~~[Wikipediaの日本語ページ](http://ja.wikipedia.org/wiki/Apache_Hadoop)を直す。~~直した

  * 初めて見ましたが、突っ込みどころが多すぎてびっくりしました。笑

---
澤田

- Gin improvement : Additional information
    - http://postgresql.nabble.com/GIN-improvements-part-1-additional-information-tt5759072.html
- XID-LSN range
    - http://postgresql.nabble.com/Freezing-without-write-I-O-tt5757449.html
- REINDEX CONCURRENTLY
    - http://postgresql.nabble.com/REINDEX-CONCURRENTLY-2-0-tt5778448.html
- Expose pg_controldata via SQL
    - http://www.postgresql.org/message-id/4B901D73.8030003@agliodbs.com
- Support N synchronous standby
    - http://postgresql.nabble.com/Support-for-N-synchronous-standby-servers-take-2-tt5849384.html
- [Redis] Add new subcommand of PUBSUB 
    - https://github.com/antirez/redis/pull/2453

---
大山

大西先生宿題

* pg_bulkload
* pg_reorg
* pg_rman

----
* 参考: 5/8に[Hadoop Bug Bash](https://www.eventbrite.com/e/apache-hadoop-global-bug-bash-tickets-16507188445)が開催。

  * Bug Bash: https://www.eventbrite.com/e/apache-hadoop-global-bug-bash-tickets-16507188445
  * ざっくり言うと、普段の仕事を一旦止めて全力でバグ改修に取り組むイベント。

    * 残念ながら参加できなかったのですが、Allen さんが BB2015-05-TBR ラベルを付けてくれたチケットって、ready to review だったら今からでも BB2015-05-RFC に付け替えた方がいいのでしょうか。（関）
    * 付け替えると、レビューしやすいです。少なくとも私は BB2015-05-RFC をしばらく見るつもりです。 (鯵坂)
    * ありがとうございます！関
