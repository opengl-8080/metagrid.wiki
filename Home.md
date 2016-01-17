- メリット
    - テーブルのメンテナンスについて、いろいろな追加機能をデフォルトで提供してくれる。
        - 柔軟な検索条件
        - 同時更新チェックなどの排他制御
    - 柔軟なアクセスコントロールを設定できる
        - テーブル単位
        - 行単位
        - 項目単位
        - ユーザー・権限管理
- Java 7 以上
    - 8 専用の API も用意したい。
- Servlet 3.1 以上
- JAX-RS 2.x に依存
    - Java EE サーバならそのまま利用可能。
    - Tomcat などのサーブレットコンテナなら、別途 Jersey などを入れる必要あり。
- RESTful API を提供する。
    - `@ApplicationPath()` の設定は、利用するアプリに任せる（任意のパスにできる）。
- jar を含めてデプロイすると使えるようになる。
- クラスパス直下に設定ファイルを置く（`metagrid.xml`）。
    - Java コンフィグは後々。
- テーブル一覧の取得
- テーブルデータの検索
    - ページング
    - 検索条件
        - AND, OR, LIKE, NOT, BETWEEN etc...
- データの更新
    - INSERT, UPDATE, DELETE
    - 同時更新チェック
        - バージョン番号
        - 最終更新日付
    - 入力値のチェック
        - データベース定義から自動取得。
            - 必須
        - 文字種やサイズなどをメタデータで定義。
        - FK 項目の存在チェック
    - 柔軟な検証の拡張ポイント
        - アノテーションプロセッサなどでタイプセーフな API を自動生成？
- 様々な RDB に対応
    - Oracle (must)
    - MySQL (must)
    - PostgreSQL (must)
    - Derby
    - HSQLDB
    - H2


**metagrid.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<metagrid>
  <datasource jndi="java:app/datasource" />
  <!--
  <datasource>
    <url></url>
    <user></user>
    <pass></pass>
  </datasource>
  -->
</metagrid>
```
