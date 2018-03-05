# Any Rules / 各種ルール

## Naming Rules ／ 命名規則

### 出典
- [Style Guide](https://angular.io/guide/styleguide)
- [angular.io: Style Guide](https://qiita.com/mixplace/items/1553700b89846947ce57)

### ファイル名
- 全て小文字
- 名刺をハイフォン`-`で、つなぐ
  - 最大３つ以内にする。
```
例：検索結果画面
search-result
```

### クラスとモジュールの命名規則
- アッパーキャメルケース

### 定数の命名規則
- 大文字スネークケース

### プロパティとメソッド
- ロワーキャメルケースを使用

### コンポーネント名
- @angular/cliのコマンドで生成されたルールに従う
```
例：検索結果画面
➜  app git:(master) ng g component search-result
  create src/app/search-result/search-result.component.html (32 bytes)
  create src/app/search-result/search-result.component.spec.ts (671 bytes)
  create src/app/search-result/search-result.component.ts (296 bytes)
  update src/app/app.module.ts (688 bytes)
➜  app git:(master) ✗

search-result.component.ts内
export class SearchResultComponent implements OnInit {
　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　⇡
　　　　　　　　　　　　　　　　　　　　　　　　　　　@angular/cliの生成ルールに従う
```

### サービス名
- サービス名は、下記の通り
  - コンポーネント.service.ts
- モックサービス名は、下記の通り
  - コンポーネント.service.`mock`.ts
```
➜  app git:(master) ✗ cd search-result
➜  search-result git:(master) ✗ ng g service search-result
  create src/app/search-result/search-result.service.spec.ts (411 bytes)
  create src/app/search-result/search-result.service.ts (118 bytes)
➜  search-result git:(master) ✗
```

### scss / css（OOCSS/MCSS）
- Googleのガイドラインに準拠する
  - [Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html#CSS)
- インデント
  - 半角スペース2
- セレクタ名
  - 基本は省略しない
  - 省略するならMCSSの思想に基づく事
  - 全て小文字
  - ハイフォン`-`で、名詞をつなぐ
    - 最大３つ以内にする。
- id
  - idは、基本的には使用しない
- 要素名をつけない
  ```
  NG: div.xxx {...}
  OK: .xxx {...}
  ```
- CSSのネストは孫までにする
  ```
  NG: div.header dl dd .search-box input {...}
  OK: .search-box-input {...}
  ```

## フォルダ構成
- commonフォルダ
  - 直接オブジェクト呼び出しが出来る共通処理。※1
    - TypeScript関数で構成されたモジュール
- componentsフォルダ
  - SPAを構成するコンポーネントを`src/app/components`配下に配置します。※2
  - 固有のコンポーネントを構成するコンポーネントは、同じフォルダ配下に配置します。※3
    ```
    components
     └── A-component
          ├── A-a-component
          ├── A-b-component
          ├──  :
          └── A-x-component
    ```    
  - 固有のコンポーネント用のI/F(View Model)用モデルは、同じフォルダに作成します。※4
  - 固有のコンポーネント用のサービスは、同じフォルダに生成します。※5
- sharedフォルダ
  - `shared/components/` ※6
    - 汎用的に再利用出来るコンポーネントを配置します。
  - パイプは、`shared/pipe/`配下に作成します。※7
    - カスタム日付・文字列等の変換モジュール等
  - サービスは、`shared/services/`配下に生成します。※8
    - 継承出来る基本サービス等（例：http POST/GET）

### フォルダ構成例：全体
```
.
├── src
│   ├── app
│   │   ├── app-routing.module.ts
│   │   ├── app.component.html
│   │   ├── app.component.scss
│   │   ├── app.component.spec.ts
│   │   ├── app.component.ts
│   │   ├── app.module.ts
│   │   ├── common  <== ※1
│   │   ├── components
│   │   │   ├── page-not-found
│   │   │   ├── product-detail
│   │   │   ├── search-result
│   │   │   ├── side-bar-left
│   │   │   ├── top-header
│   │   │   └── top-page  <== ※2
│   │   │       ├── campaign  <== ※3
│   │   │       ├── notice
│   │   │       ├── product-gallery
│   │   │       ├── top-page.component.html
│   │   │       ├── top-page.component.scss
│   │   │       ├── top-page.component.spec.ts
│   │   │       ├── top-page.component.ts
│   │   │       ├── top-page.model.ts  <== ※4
│   │   │       ├── top-page.service.spec.ts  <== ※5
│   │   │       ├── top-page.service.mock.ts  <== ※5
│   │   │       └── top-page.service.ts  <== ※5
│   │   └── shared
│   │       ├── components  <== ※6
│   │       │   └── bread-crumb
│   │       │       ├── bread-crumb.component.html
│   │       │       ├── bread-crumb.component.scss
│   │       │       ├── bread-crumb.component.spec.ts
│   │       │       └── bread-crumb.component.ts
│   │       ├── pipe  <== ※7
│   │       ├── services  <== ※8
│   │       └── shared.module.ts
```

