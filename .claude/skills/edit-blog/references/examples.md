# edit-blog の通しの例

SKILL.md の手順 3 と 4 を、約 3,000 字の原稿 1 本に当てた例。原稿は架空の記事として作ったもので、著者のブログ原稿の文はそのまま使っていない。直し方は、著者が 2026 年 12 月にブログ原稿へ入れた手直しにそろえた。

この例で、直し方を次の 3 つに分ける。

- 規則で直す箇所: 手順 3 で skill が直す
- 候補に出す箇所: 手順 4 で skill が一覧にし、著者が選ぶ
- 著者が自分で直す箇所: skill は直さず、候補にも出さない

## 出どころ

規則と傾向は、Claude の原稿と著者の手直しの組 3 つから取り出した。どの組も、直す前は yomiyasu を通した Claude の原稿。

- 組 1: 最初の版。2026-12-09 の Claude の原稿と、2026-12-10 の著者の手直し
- 組 2: 再現に使う環境を替えた版。2026-12-10 の Claude の原稿と、同じ日の著者の手直し。読点、和語の漢語化、小見出しに語を足す直しが多い
- 組 3: 組 2 の仕上げ。2026-12-10 の Claude の原稿と、2026-12-11 の最終稿。名乗り、切り分けの手順、参考資料のリンクを直した

原稿の写しは skill に入れず、手元に置く。

## 1. Claude の原稿

yomiyasu を通したあとの原稿。

````markdown
# デプロイメントは Available、Pod は CrashLoopBackOff。再起動の理由をログで追う

インフラのチームでエンジニアをしています。

この記事は、研修でつまずいた問題を、手元の kind のクラスターでたどり直すものです。

## はじめに

研修では Helm で社内の API サーバーの chart を更新しました。ところが、Deployment は `Available` のままなのに、新しい Pod は `CrashLoopBackOff` を繰り返しました。

原因は 2 つ重なっていました。

- 新しい Pod が読む Secret のキー名が、chart の想定と違っていた
- liveness probe の待ち時間（起動の猶予）が、アプリの起動時間より短かった

実物の EKS で何度も試すと時間がかかります。kind なら手元で何度でも試せるので、この記事では kind を使います。なお、研修の Secret は AWS Secrets Manager から同期していたので、この同期は kind では起こせません。

## 用語

- Deployment
  - Pod の数と更新の手順を管理するリソースです。新しい Pod の準備ができるまで、古い Pod を残します。
- liveness probe
  - コンテナが動いているかを kubelet が定期的に確かめる仕組みです。失敗が続くとコンテナを再起動します。

## 再現の準備

手元に Docker、kind、Helm、make を入れておきます。キャッシュには Bitnami の Redis の Helm chart を使います。

以下の手順は、すべて作業用リポジトリの直下で進めます。`helm upgrade` は Pod の入れ替えを待たずに戻るので、30 秒ほど待ってから次のコマンドを実行します。

```console
make up
helm upgrade api ./chart -f values.yaml
```

## 原因 1 ：なぜ Secret のキーが見つからないのか

### 研修で見えたコンテナのログ

直前のログには、次のエラーが出ていました。

```console
KeyError: 'password'
```

chart は Secret の `password` キーを環境変数として読みます。values でも `secretKey: password` を指定していて、設定の誤りは見当たりませんでした。それなのにシークレットには `redis-password` キーしかありませんでした。
キーが見つからないので、コンテナは起動直後に終了します。

では、`redis-password` のキーを持つこの Secret は、どこから来たのでしょうか。研修の Helm の Release には Secret が含まれていません。Secret は別のチームの仕組みで作られていました。

研修の環境は検証用だったので、Pod が何度再起動しても困りませんでした。本番では、再起動のたびに処理中のリクエストが失われます。

## 原因 2 ：なぜ起動の途中で再起動されるのか

### 研修で見えた再起動の回数

再起動の回数は RESTARTS の列で見られます。

```console
NAME                  READY   STATUS             RESTARTS      AGE
api-7d9f6c8b5-x2kqp   0/1     CrashLoopBackOff   4 (30s ago)   3m
api-5b8c7d9f4-m8wzn   1/1     Running            0             2d
```

キーを直しても、Pod はまだ再起動を繰り返しました。アプリの起動には 40 秒かかります。liveness probe は 10 秒後から失敗と判定していました。しかし、Deployment は古い Pod が動いているので `Available` のままでした。Deployment の `Available` は、古い Pod が動いていることを示していただけでした。

chart の今の版は、probe の値をデフォルトに頼っています。公式ドキュメントは、起動に時間がかかるアプリには startup probe を使うよう求めています。

再起動が続いていることに気づきにくかった理由は 2 つです。

- liveness probe は、アプリの起動を待たずに失敗と判定する
  起動に 40 秒かかると、その前にコンテナが再起動される。
- Deployment は、新しい Pod の準備ができるまで古い Pod を残す
  古い Pod が応答しているあいだは、画面からは正常に見える。

なお、記事を書くにあたって 2026 年 12 月に試すと、`initialDelaySeconds` を 60 にした Pod は `READY` が `1/1` になりました。手元の kind でも同じ結果を確かめました。研修では kind を使っていません。

なお、startup probe を足す方法もあります。足すなら、values に `startupProbe` を書きます。startup probe が成功するまで、liveness probe は判定を始めません。

## 切り分け

切り分けの手順を、確かめる順に並べます。`<…>` の部分は、手元の環境の名前に読み替えます。

1. `kubectl get pods -n <Namespace の名前>` で Pod の状態を確認する
2. `kubectl logs <Pod の名前> --previous` で直前のログを確認し `KeyError` が出ていれば原因 1
3. `kubectl describe pod <Pod の名前>` の Events を確認し、`Liveness probe failed` が出ていれば原因 2

## まとめ

| 原因 | 研修で取った対策 |
| --- | --- |
| Secret のキー名が違う | values でキー名を指定した |
| liveness probe の待ち時間が短い | `initialDelaySeconds` を延ばした |

## 参考資料

- Kubernetes
  - [Liveness, Readiness, and Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- Helm
  - [helm upgrade](https://helm.sh/docs/helm/helm_upgrade/)
````

## 2. 手順 3 のあと

規則だけを当てた原稿。手順 4 の行番号は、この原稿で数える。

````markdown
# Deployment は Available, Pod は CrashLoopBackOff. 再起動の理由をログで追う

<所属>の<名字> ([@<X の ID>](https://x.com/<X の ID>)) です。

この記事は、研修でつまずいた問題を手元の kind のクラスターでたどり直すものです。

## はじめに

研修では Helm で社内の API サーバーの chart を更新しました。ところが、Deployment は `Available` のままなのに、新しい Pod は `CrashLoopBackOff` を繰り返しました。

原因は 2 つ重なっていました。

- 新しい Pod が読む Secret のキー名が、chart の想定と違っていた
- liveness probe の待ち時間（起動の猶予）が、アプリの起動時間より短かった

実際の EKS で何度も試すと時間がかかります。kind なら手元で何度でも試せるため、この記事では kind を使います。なお、研修の Secret は AWS Secrets Manager から同期していたため、この同期は kind では再現できません。

## 用語

- **Deployment**  
  Pod の数と更新の手順を管理するリソースです。新しい Pod の準備ができるまで、古い Pod を残します。
- **liveness probe**  
  コンテナが動いているかを kubelet が定期的に確かめる仕組みです。失敗が続くとコンテナを再起動します。

## 再現の準備

手元に Docker、kind、Helm、make を入れておきます。キャッシュには Bitnami の Redis の Helm chart を使います。

以降の手順は、すべて作業用リポジトリの直下で進めます。`helm upgrade` は Pod の入れ替えを待たずに完了するため、30 秒ほど待ってから次のコマンドを実行します。

```bash
make up
helm upgrade api ./chart -f values.yaml
```

## 原因 1 「なぜ Secret のキーが見つからないのか？」

### コンテナのログ

直前のログには、次のエラーが出ていました。

```bash
KeyError: 'password'
```

chart は Secret の `password` キーを環境変数として読みます。values でも `secretKey: password` を指定していて、設定の誤りは見当たりませんでした。それにもかかわらず Secret には `redis-password` キーしかありませんでした。キーが見つからないため、コンテナは起動直後に終了します。

では、`redis-password` のキーを持つこの Secret は、どこから来たのでしょうか？ 研修の Helm の release には Secret が含まれていません。Secret は別のチームの仕組みで作られていました。

研修の環境は検証用だったので、Pod が何度再起動しても困りませんでした。本番では、再起動のたびに処理中のリクエストが失われます。

## 原因 2 「なぜ起動の途中で再起動されるのか？」

### 再起動の回数

再起動の回数は RESTARTS の列で見られます。

```bash
NAME                  READY   STATUS             RESTARTS      AGE
api-7d9f6c8b5-x2kqp   0/1     CrashLoopBackOff   4 (30s ago)   3m
api-5b8c7d9f4-m8wzn   1/1     Running            0             2d
```

キーを直しても、Pod はまだ再起動を繰り返しました。アプリの起動には 40 秒かかります。liveness probe は 10 秒後から失敗と判定していました。しかし、Deployment は古い Pod が動いているため `Available` のままでした。Deployment の `Available` は、古い Pod が動いていることを示していただけでした。

chart の現在のバージョンは、probe の値をデフォルトに依存しています。公式ドキュメントでは、起動に時間がかかるアプリには startup probe を使うことが推奨されています。

再起動が続いていることに気づきにくかった理由は 2 つです。

- **liveness probe は、アプリの起動を待たずに失敗と判定します**  
  起動に 40 秒かかると、その前にコンテナが再起動されます。
- **Deployment は、新しい Pod の準備ができるまで古い Pod を残します**  
  古い Pod が応答しているあいだは、画面からは正常に見えます。

記事を書くにあたって 2026 年 12 月に試すと、`initialDelaySeconds` を 60 にした Pod は `READY` が `1/1` になりました。手元の kind でも同じ結果を確かめました。研修では kind を使っていません。

なお、startup probe を足す方法もあります。足すなら、values に `startupProbe` を書きます。startup probe が成功するまで、liveness probe は判定を始めません。

## 切り分け

切り分けの手順を確かめる順に並べます。`<XXX_NAME>` は自分の環境で使っている名前に置き換えてください。

1. `kubectl get pods -n <NAMESPACE>` で Pod の状態を確認する
2. `kubectl logs <POD_NAME> --previous` で直前のログを確認する
   - `KeyError` が出ていれば原因 1
3. `kubectl describe pod <POD_NAME>` の Events を確認する
   - `Liveness probe failed` が出ていれば原因 2

## まとめ

| No. | 原因 | 対処方法 |
| --- | --- | --- |
| 1 | Secret のキー名が違う | values でキー名を指定した |
| 2 | liveness probe の待ち時間が短い | `initialDelaySeconds` を延ばした |

## 参考資料

- [Kubernetes](https://kubernetes.io/ja/)
  - [Liveness, Readiness, and Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [Helm](https://helm.sh/ja/)
  - [helm upgrade](https://helm.sh/docs/helm/helm_upgrade/)
````

直した箇所と規則:

- 1 行目: タイトル（kind を英語に、句の区切りを「, 」「. 」に）
- 3 行目: 名乗り
- 5 行目: 「問題を、」の読点
- 16 行目: 「実物の」→「実際の」、「ので」→「ため」2 か所、「起こせません」→「再現できません」
- 20〜23 行目: 用語の説明
- 29 行目: 「以下の」→「以降の」、「戻るので」→「完了するため」
- 31、42、58 行目: フェンスの言語。ブロックの中は変えていない
- 36、52 行目: 原因を問う見出し
- 38、54 行目: 小見出しの頭の「研修で見えた」
- 46 行目: 「それなのに」→「それにもかかわらず」、「シークレット」→「Secret」、「ので」→「ため」、2 行の段落を 1 行に
- 48 行目: 疑問文の「？ 」、「Release」→「release」
- 64 行目: 「ので」→「ため」
- 66 行目: 「今の」→「現在の」、「版」→「バージョン」、「頼って」→「依存して」、「よう求めています」→「ことが推奨されています」
- 70〜73 行目: 理由を並べる箇条
- 75 行目: 続く 2 段落のうち、前の段落の「なお、」
- 81 行目: プレースホルダーの文と、「を、」の読点
- 83〜87 行目: プレースホルダーと、切り分けの手順の判定
- 91〜94 行目: まとめの表
- 98、100 行目: 参考資料の親の項目のリンク

規則に当たらず、元のまま残した箇所:

- 50 行目「検証用だったので」: 「だったので」は残す
- 9 行目「ところが、」、64 行目「キーを直しても、」などの読点: 「を、」のほかの読点は元のまま
- 77 行目「書きます」、75 行目「確かめました」: 和語の動詞は元のまま

## 3. 手順 4 の候補と著者の採否

行番号は 2 の原稿で数える。（採用）（不採用）は著者が選んだ結果で、skill の報告には書かない。

```markdown
- 和語の動詞を漢語に替える
  - 56 行目: 「RESTARTS の列で見られます」→「RESTARTS の列で確認できます」（採用）
- 「〜なら」を「〜場合」にする
  - 77 行目: 「足すなら、」→「足したい場合は、」（採用）
- 読者への操作を「〜してください」にする
  - 29 行目: 「次のコマンドを実行します」→「次のコマンドを実行してください」（採用）
- 「に、」「が、」「で、」「ても、」の読点を外す
  - 64 行目: 「キーを直しても、Pod は」→「キーを直しても Pod は」（採用）
- 前の文を打ち消す 2 文を「〜が、」で 1 文にする
  - 64 行目: 「判定していました。しかし、Deployment は」→「判定していましたが、Deployment は」（採用）
- 調べた結果を、調べた行為から書き出す
  - 11 行目: 「原因は 2 つ重なっていました」→「調べてみると、原因が 2 つ重なっていました」（採用）
- 研修（過去）と記事（今）を書き分ける
  - 16 行目: 「研修の Secret は…同期していたため」→「研修当時は Secret を…同期していたため」（採用）
- 何が、何を、を足す
  - 73 行目: 「画面からは正常に見えます」→「画面からはサービスが正常に見えます」（採用）
- 用語の説明より前に出てくる括弧の言い換えを外す
  - 14 行目: 「待ち時間（起動の猶予）」→「待ち時間」（採用）
- 名前が初めて出るところに公式ページへのリンクを付ける
  - 27 行目: 「Bitnami の Redis の Helm chart」→「[bitnami/charts redis](https://github.com/bitnami/charts/tree/main/bitnami/redis)」（採用）
- 「研修で見えた」を外した小見出しに語を足す
  - 38 行目: 「### コンテナのログ」→「### 再起動の直前に出ていたログ」（採用）
  - 54 行目: 「### 再起動の回数」→「### Pod とコンテナの再起動の回数」（採用）
- 段落を分けたりつなげたりする
  - 64 行目: 「Deployment の `Available` は、」から後ろを別の段落に分ける（不採用）
```

候補に出さなかった箇所:

- 16 行目「kind なら」: 「〜なら」の残す例「この設定なら」と同じ、名詞のあとの「なら」
- 29 行目「すべて作業用リポジトリの直下で進めます」: 「します」で書いた手順
- 77 行目「values に `startupProbe` を書きます」: 和語の動詞の残す例「values に `replicaCount: 2` を書くと」と同じ使い方
- 48 行目「作られていました」: 「作る」は和語の動詞の例に無い。著者は自分で直した（4 を参照）
- 9 行目「研修では Helm で」、16 行目「試すと時間が」: 候補に出さない傾向。著者は自分で読点を打った
- 50 行目「研修の環境は検証用だったので、」の頭: 「なお、」を足す直しは候補に出さない傾向
- 9 行目の Helm、16 行目の EKS と AWS Secrets Manager と kind: リンクの残す例と同じ、よく使う道具やサービスの名前

## 4. 著者の仕上げ

3 で採用した候補に加えて、著者が自分で直した原稿。

````markdown
# Deployment は Available, Pod は CrashLoopBackOff. 再起動の理由をログで追う

<所属>の<名字> ([@<X の ID>](https://x.com/<X の ID>)) です。

この記事は、研修でつまずいた問題を手元の kind のクラスターでたどり直すものです。

## はじめに

研修では、Helm で社内の API サーバーの chart を更新しました。ところが、Deployment は `Available` のままなのに、新しい Pod は `CrashLoopBackOff` を繰り返しました。

調べてみると、原因が 2 つ重なっていました。

- 新しい Pod が読む Secret のキー名が、chart の想定と違っていた
- liveness probe の待ち時間が、アプリの起動時間より短かった

実際の EKS で何度も試すと、時間がかかります。kind なら手元で何度でも試せるため、この記事では kind を使います。なお、研修当時は Secret を AWS Secrets Manager から同期していたため、この同期は kind では再現できません。

## 用語

- **Deployment**  
  Pod の数と更新の手順を管理するリソースです。新しい Pod の準備ができるまで、古い Pod を残します。
- **liveness probe**  
  コンテナが動いているかを kubelet が定期的に確かめる仕組みです。失敗が続くとコンテナを再起動します。

## 再現の準備

手元に Docker、kind、Helm、make を入れておきます。キャッシュには [bitnami/charts redis](https://github.com/bitnami/charts/tree/main/bitnami/redis) を使います。

以降の手順は、すべて作業用リポジトリのルートで進めます。`helm upgrade` は Pod の入れ替えを待たずに完了するため、30 秒ほど待ってから次のコマンドを実行してください。

```bash
make up
helm upgrade api ./chart -f values.yaml
```

## 原因 1 「なぜ Secret のキーが見つからないのか？」

### 再起動の直前に出ていたログ

直前のログには、次のエラーが出ていました。

```bash
KeyError: 'password'
```

chart は Secret の `password` キーを環境変数として読みます。values でも `secretKey: password` を指定しており、設定の誤りは見当たりませんでした。それにもかかわらず、Secret には `redis-password` キーしかありませんでした。キーが見つからないため、コンテナは起動直後に終了します。

では、`redis-password` のキーを持つこの Secret は、どこから来たのでしょうか？ Helm の release には Secret が含まれていません。Secret は別のチームの仕組みで作成されていました。

研修の環境は検証用だったので、Pod が何度再起動しても困りませんでした。本番環境では、再起動のたびに処理中のリクエストが失われます。

## 原因 2 「なぜ起動の途中で再起動されるのか？」

### Pod とコンテナの再起動の回数

再起動の回数は RESTARTS の列で確認できます。

```bash
NAME                  READY   STATUS             RESTARTS      AGE
api-7d9f6c8b5-x2kqp   0/1     CrashLoopBackOff   4 (30s ago)   3m
api-5b8c7d9f4-m8wzn   1/1     Running            0             2d
```

キーを直しても Pod はまだ再起動を繰り返しました。アプリの起動には 40 秒かかります。liveness probe は 10 秒後から失敗と判定していましたが、Deployment は古い Pod が動いているため `Available` のままでした。つまり、Deployment の `Available` は、古い Pod が動いていることを示していただけでした。

chart の現在のバージョンは、probe の値をデフォルトに依存しています。公式ドキュメントでは、起動に時間がかかるアプリには startup probe を使うことが推奨されています。

再起動が続いていることに気づきにくかった理由は 2 つです。

- **liveness probe は、アプリの起動を待たずに失敗と判定します**  
  起動に 40 秒かかると、その前にコンテナが再起動されます。
- **Deployment は、新しい Pod の準備ができるまで古い Pod を残します**  
  古い Pod が応答しているあいだは、画面からはサービスが正常に見えます。

記事を書くにあたって 2026 年 12 月に試すと、`initialDelaySeconds` を 60 にした Pod は `READY` が `1/1` になりました。手元の kind でも同じ結果を確かめました（研修では kind を使っていません）。

なお、startup probe を足す方法もあります。足したい場合は、values に `startupProbe` を書きます。startup probe が成功するまで、liveness probe は判定を始めません。

## 切り分け

切り分けの手順を確かめる順に並べます。`<XXX_NAME>` は自分の環境で使っている名前に置き換えてください。

1. `kubectl get pods -n <NAMESPACE>` で Pod の状態を確認する
2. `kubectl logs <POD_NAME> --previous` で直前のログを確認する
   - `KeyError` が出ていれば原因 1
3. `kubectl describe pod <POD_NAME>` の Events を確認する
   - `Liveness probe failed` が出ていれば原因 2

## まとめ

| No. | 原因 | 対処方法 |
| --- | --- | --- |
| 1 | Secret のキー名が違う | values でキー名を指定した |
| 2 | liveness probe の待ち時間が短い | `initialDelaySeconds` を延ばした |

## 参考資料

- [Kubernetes](https://kubernetes.io/ja/)
  - [Liveness, Readiness, and Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [Helm](https://helm.sh/ja/)
  - [helm upgrade](https://helm.sh/docs/helm/helm_upgrade/)
````

著者が自分で直した箇所。skill は直さず、候補にも出さない。行番号は 2 の原稿で数える。

- 主題や場面のあとに読点を打つ: 9 行目「研修では、」、16 行目「試すと、」、46 行目「それにもかかわらず、」
- 名詞を補う: 50 行目「本番」→「本番環境」
- つなぎの語を足す: 64 行目「つまり、Deployment の」
- 「〜ていて、」を「〜ており、」にする: 46 行目「指定していて、」→「指定しており、」
- 「研修の」を削る: 48 行目「研修の Helm の release」→「Helm の release」
- 和語や易しい語を硬い語に替える: 48 行目「作られて」→「作成されて」、29 行目「直下」→「ルート」
- 補足の文を括弧に入れる: 75 行目「確かめました。研修では kind を使っていません。」→「確かめました（研修では kind を使っていません）。」

## 名乗りと公式サイトの URL

規則で入れる文と URL。

- 名乗り
  - 「`<所属>の<名字> ([@<X の ID>](https://x.com/<X の ID>)) です。`」の形にする
  - `<所属>`、`<名字>`、`<X の ID>` は、著者の過去の原稿か著者に確かめる
- 参考資料の親の項目に付ける公式サイト

```markdown
- [Kubernetes](https://kubernetes.io/ja/)
- [AWS](https://aws.amazon.com/jp/)
- [Helm](https://helm.sh/ja/)
- [Floci](https://floci.io/)
```
