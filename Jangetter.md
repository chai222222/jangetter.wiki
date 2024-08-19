# jangetter

ここでは jangetter カスタマイズ関係についてまとめていきます。

---

カスタマイズでできることは、各サイト用の検索設定の修正です。
カスタマイズ作業は以下の順で行います。

1. 対象サイトの現在の設定を[確認](information)する。
2. 対象サイトの更新したい情報を .jangetterrc へ記述する。
3. 対象サイトの現在の設定を[確認](information)し、反映されているかを確認する。
4. jangetterを実行し、動作を検証する。

---

## カスタマイズ例

### 全体共通置き換え定義追加

.jangetterrc の replacer へオブジェクトで、キーに置き換え対象キー、値にオブジェクトの配列もしくはオブジェクトを指定します。

オブジェクトキー | 値
----|----
pattern | 配列の場合、[正規表現](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/RegExp/RegExp)コンストラクタへの引数。<br>文字列の場合、以下のように書くとエスビーと同様になる `Type(RegExp)/[sＳｓ][&＆][bＢｂ]/gi`
value | 置き換え後の文字列


.jangetterrc記述例

```json
{
  "replacer": {
    "title": [ {
      "pattern": [ "[sＳｓ][&＆][bＢｂ]", "gi" ],
      "value": "エスビー"
    }, {
      "pattern": [ "【萬】", "g" ],
      "value": "キッコーマン"
    }]
  }
}
```

確認は以下のように行う。
下記例では、タジマヤの以下の情報を表示する。

- 検索情報、固定サイト情報、商品ページ情報の定義済み情報
- 実行時置き換え定義

```
$ jangetter --info --tajima
```


<details>
  <summary>検索情報、固定サイト情報、商品ページ情報</summary>

```
**** tajima ****
{
  "name": "但馬屋",
  "prefix": "Tajima",
  "top": "http://www.tajimaya-cc.net/",
  "lastSupportedDate": "2024/07/31: 13:00:00",
  "searchPageSelectors": {
    "productsLink": "ul.prod_list a",
    "nextLink": "a.next",
    "searchText": "#search3",
    "searchButton": "#product_search2 > button"
  },
  "productPageSelectors": {
    "jan": "//dt[contains(text(), \"JANコード\")]/../dd",
    "title": {
      "selector": [
        "h1.tit_txt",
        "//th[contains(text(), \"内容量\")]/../td"
      ],
      "separator": " "
    },
    "allergy": {
      "selector": "//th[contains(text(), \"原材料\")]/../td"
    }
  },
  "nullables": {
    "allergy": "null ok"
  },
  "productPageImageSelectors": {
    "picture": "div.img_main_wrap img"
  },
  "productPageSkipSelectors": [
    "//th[contains(text(), \"カテゴリー\")]/../td/a[contains(text(), \"冷凍食品\")]"
  ],
  "replacer": {
    "title": [
      {
        "pattern": "Type(RegExp)/[０-９]+\\w+$/",
        "value": "Type(Function)s => s.replace(/[０-９]/g, REPLACER_FUNCTIONS.toFirstCharHarfWidthFunc)"
      },
      {
        "pattern": "Type(RegExp)/^エース /",
        "value": "エースコック "
      },
      {
        "pattern": "Type(RegExp)/^おやつC /",
        "value": "おやつカンパニー "
      },
      "Type(REPLACERS)toOneSpace",
      "Type(REPLACERS)trim"
    ],
    "allergy": [
      {
        "pattern": "Type(RegExp)/^(?!.*一部に.*を含む).*$/",
        "value": ""
      },
      {
        "pattern": "Type(RegExp)/^.*一部に(.*)を含む.*$/",
        "value": "$1"
      }
    ]
  }
}
```
</details>


<details open>
  <summary>実行時置き換え定義</summary>


titleの箇所に.jangetterrc の情報が追加されているのがわかる。

```
**** tajima ****
{
  "title": [
    [
      {
        "pattern": "Type(RegExp)/[０-９]+\\w+$/",
        "value": "Type(Function)s => s.replace(/[０-９]/g, REPLACER_FUNCTIONS.toFirstCharHarfWidthFunc)"
      },
      {
        "pattern": "Type(RegExp)/^エース /",
        "value": "エースコック "
      },
      {
        "pattern": "Type(RegExp)/^おやつC /",
        "value": "おやつカンパニー "
      },
      "Type(REPLACERS)toOneSpace",
      "Type(REPLACERS)trim"
    ],
    [
      {
        "pattern": "Type(RegExp)/[sＳｓ][&＆][bＢｂ]/gi",
        "value": "エスビー"
      },
      {
        "pattern": "Type(RegExp)/【萬】/g",
        "value": "キッコーマン"
      }
    ]
  ],
  "allergy": [
    [
      {
        "pattern": "Type(RegExp)/^(?!.*一部に.*を含む).*$/",
        "value": ""
      },
      {
        "pattern": "Type(RegExp)/^.*一部に(.*)を含む.*$/",
        "value": "$1"
      }
    ]
  ]
}
```

### サイト個別定義カスタマイズ

[全体共通置き換え定義追加](#全体共通置き換え定義追加)の検索情報、固定サイト情報、商品ページ情報の定義済み情報を設定できます。

以下タジマヤのプリフィックスを `TaTajima` にし、商品頁の取得データに category を追加する例。

- `site` オブジェクトの後にサイト名(--infoで表示されるsiteOpt)でオブジェクトを定義する。
- キーは、更新用キー。[lodash#set](https://lodash.com/docs/4.17.15#set)が使われ、キーがパスとなっている。[この辺](https://qiita.com/waterada/items/8c57f37d3decdbc583fe#%E6%9B%B4%E6%96%B0)を読むと理解が深まる？
- 値は更新したい値。更新したいキーによって値は変わる。

```json
{
  "site": {
    "tajima": {
      "prefix": "TaTajima",
      "productPageSelectors.category": "h2.category"
    }
  }
}
```

追加した内容を確認する。★をつけてるところがカスタマイズサれた箇所。

```
$ jangetter --info --tajima
load rc file.
**** tajima ****
{
  "name": "但馬屋",
  "prefix": "TaTajima",★
  "top": "http://www.tajimaya-cc.net/",
  "lastSupportedDate": "2024/07/31: 13:00:00",
  "searchPageSelectors": {
    "productsLink": "ul.prod_list a",
    "nextLink": "a.next",
    "searchText": "#search3",
    "searchButton": "#product_search2 > button"
  },
  "productPageSelectors": {
    "jan": "//dt[contains(text(), \"JANコード\")]/../dd",
    "title": {
      "selector": [
        "h1.tit_txt",
        "//th[contains(text(), \"内容量\")]/../td"
      ],
      "separator": " "
    },
    "allergy": {
      "selector": "//th[contains(text(), \"原材料\")]/../td"
    },
    "category": "h2.category"★
  },
```

新規に category を取ってくるようにした場合、zaicoregister 側にマッピング情報を追加し、zaico の該当キーにマッピングさせること。