<img align="right" src="https://me.katasuke-web.com/assets/desk.webp" width="180" alt="パソコンに向かうかたすけと白猫のドット絵">

## かたすけ / Katasuke

塾での進路相談をきっかけに、受験で使わない科目から大学を探せる「カモクパス」を作りました。

画面には React と TypeScript を、入試データの整備には Python を使いました。検索条件や結果の見せ方は自分で決め、実装とテストには主に生成AIを使っています。

[ポートフォリオ](https://me.katasuke-web.com/)　·　[プロフィール（A4）](https://me.katasuke-web.com/profile)　·　[連絡先](https://me.katasuke-web.com/#contact)

<br clear="right">

## 公開アプリで試せること

### カモクパスで「物理を使わない」とき

[二次試験で物理を使わない条件で検索する](https://kamokupass.com/?q=eyJzY2hlbWFWZXJzaW9uIjoxLCJpbmNsdWRlT3JnVW5pdElkcyI6bnVsbCwiaGFyZEF2b2lkIjpbImluZGl2aWR1YWw6cGh5c2ljcyJdfQ#results)

検索結果には、科目欄に「物理」と書かれた入試方式も残ります。たとえば「物理・化学から1科目」なら、化学を選んで受験できるからです。

物理が必須の方式は候補から外れます。資料だけでは判断できない方式は「要確認」として別に表示します。

### Money Counter に小数を入力したとき

[Money Counter](https://money.katasuke-web.com/) で、ほかの金種をすべて0枚にして、100円玉の枚数を次の順に書き換えてみてください。

| 100円玉の枚数 | 画面の表示 | 共有 |
| --- | --- | --- |
| １，０００（全角） | ¥100,000 | できる |
| 1.9 | 枚数を確認してください | できない |
| 3 | ¥300 | できる |

数字以外をすべて取り除くと、「1.9」が19枚になってしまいます。桁区切りのカンマは受け付け、小数点が入ったときは入力の修正を求めます。
