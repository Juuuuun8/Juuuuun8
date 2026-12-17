<img align="right" src="https://me.katasuke-web.com/assets/desk.webp" width="215" alt="パソコンに向かうかたすけと白猫のドット絵">

## かたすけ / Katasuke

情報系の大学生で、塾で高校生に教えています。

「大学名はまだ決まっていないけど、数学Ⅲは使わない」

そんなとき、科目から大学を探せたら。そう考えて作ったのがカモクパスです。進路相談やレポートを書くときに、自分が欲しかった道具を作っています。

[ポートフォリオ](https://me.katasuke-web.com/)　·　[開発プロフィール（A4）](https://me.katasuke-web.com/profile)　·　[お問い合わせ](https://katasuke-web.com/form/)

<br clear="right">

### 作ってから気づいたこと

| 作品 | 気づきと、変えたこと |
| --- | --- |
| [カモクパス](https://kamokupass.com/) | 結果が同じ選択肢をまとめ、操作の順番を整理。PC幅（1366px）の検証で「数学Ⅲを使わない」までのTab操作が [38回から20回](https://me.katasuke-web.com/#lab-kamoku) になりました。 |
| [MaskSheet](https://masksheet.katasuke-web.com/) | 初回の転送量の約9割がフォントでした。使う文字を絞り、全体の転送量を [4.31 MBから0.69 MB](https://me.katasuke-web.com/#lab-mask) に減らしました。 |
| [サクッと参考文献](https://ref.katasuke-web.com/) | 題名が同じでも版が違うことがあります。ISBNの桁数をそろえて照合し、似た題名だけで候補を消さないようにしました。 |

### どう作っているか

使う場面から仕様を決め、画面を設計し、公開後の改善まで個人で行っています。実装やテストには生成AIも使います。自分で操作して見つけた不具合は、次の変更で再発しないようにテストに残します。

画面は **TypeScript / React / Next.js**、データ整備は **Python**、検証は **Playwright / Vitest** を使っています。

<details>
<summary>テストの一例　「1.9枚」を「19枚」にしない</summary>

[Money Counter](https://money.katasuke-web.com/) で硬貨の枚数を入力するとき、数字以外を一律に消すと「1.9」が「19」に変わります。そこで、受け付ける表記と、合計を出す前に入力を直してもらう表記を分けました。

| 入力 | 期待する動き |
| --- | --- |
| 空欄 | 0枚として計算 |
| `１，０００` | 全角数字と正しい桁区切りを読み取り、1,000枚として計算 |
| `1.9`、`-2`、`1,23` | 合計の表示と共有を止め、入力の修正を促す |

</details>

最近は、選択肢を見比べて自分で決める過程を、AIがどう手伝えるかに関心があります。
