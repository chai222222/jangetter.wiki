# 情報表示

カスタマイズに必要な情報の表示方法、およびそれらの内容について記述します。

## 全体情報

`jangetter --info` と実行することで、以下の情報を表示します。

- 全サイト情報csv(名前、オプション、サイトURL)
- 定義済み文字列置き換え情報

### 全サイト情報csv

```
name,siteOpt,top
イトーヨーカドー,iyec,https://www.iy-net.jp/
イオン,aeon,https://shop.aeon.com/netsuper/
但馬屋,tajima,http://www.tajimaya-cc.net/
ロハコ,lohaco,https://lohaco.jp/
コープ,coop,https://mdinfo.jccu.coop/bb/
問屋国分ネット卸,kokubu,http://netton.kokubu.jp/shop/default.aspx
もぐナビ,mogunavi,https://mognavi.jp/
クリエイトSD,createsd,http://netshop.create-sd.co.jp/shop/default.aspx
森永,morinaga,https://www.morinaga.co.jp/products/
SUNYO,sunyo,http://www.sunyo-do.co.jp/cgi-bin/ksearch/ksearch.cgi
ハウス,house,https://housefoods.jp/products/index.html
業務スーパー,gyoumusuper,https://www.gyomusuper.jp/item/search.php
NISSUI,nissui,http://www.nissui.co.jp/product/index.html
ポッカ,pokka,https://www.pokkasapporo-fb.jp/products/
明星食品,myojo,https://www.myojofoods.co.jp/search/
```

### 定義済み文字列置き換え情報

```
**** REPLACERS ****
toHarfWidth {
  pattern: 'Type(RegExp)/[！-～]/g',
  value: 'Type(Function)s => String.fromCharCode(s.charCodeAt(0) - 0xFEE0)'
}
toHarfWidthAlnum {
  pattern: 'Type(RegExp)/[Ａ-Ｚａ-ｚ０-９]/g',
  value: 'Type(Function)s => String.fromCharCode(s.charCodeAt(0) - 0xFEE0)'
}
toHarfWidthSpace { pattern: 'Type(RegExp)/　+/g', value: ' ' }
trim [
  { pattern: 'Type(RegExp)/^\\s+/', value: '' },
  { pattern: 'Type(RegExp)/\\s+$/', value: '' }
]
toOneSpace { pattern: 'Type(RegExp)/\\s\\s+/g', value: ' ' }
toNoSpace { pattern: 'Type(RegExp)/\\s/g', value: '' }
toOneLine { pattern: 'Type(RegExp)/\\r?\\n/g', value: ' ' }
lastWideParenthesesToHarfWidth {
  pattern: 'Type(RegExp)/（[０-９]+[Ａ-Ｚａ-ｚ]+）$/',
  value: "Type(Function)s => [...s].map(REPLACER_FUNCTIONS.toFirstCharHarfWidthFunc).join('')"
}
```

例えば `toHarfWidth` は全角文字（記号・数値・アルファベット）を半角文字へ変換する定義です。
この値をサイトカスタマイズするときの `Type
正規表現については https://developer.mozilla.org/ja/docs/Web/JavaScript/Guide/Regular_Expressions を参照。


## サイト情報


`jangetter --info --tajima` のようにサイトオプションを付けて実行することで、以下の情報を表示します。

- 検索設定 
  - [[固定サイト情報]] (name, prefix, top, lastSupportedDate)
  - [[検索情報]] (searchPageSelectors)
  - [[商品ページ情報]] (productPageSelectors, nullables, productPageImageSelectors, productPageSkipSelectors)
  - このサイトの置き換え情報(replacer)。サイトカスタマイズで設定がある場合、マージされた結果になります。
- 置き換え定義。この値は定義されている検索設定に .jangetterrc の全体置き換え定義がマージされたものになり、この値が各値の置き換えとして使われます。


各サイトから情報を取得するときの主な流れは以下のようになります。

1. 固定サイト情報から検索できる検索画面へ移動
1. 検索情報を元に、検索画面へ検索キーワードへ入れ、検索ボタンにて検索結果画面へ遷移。検索結果画面から商品情報URLを取得。検索結果が最後ではない場合に最後まで移動し全商品情報URLを取得する。
1. 取得できた全商品情報URLから、各画面へ遷移し、取得対象情報を取得する（イメージオプションがある場合には画像のダウンロードを行う）。
1. csvファイルを出力（イメージオプションがある場合には ディレクトリ作成、data.json、index.htmlも作成する）する。

```
load rc file.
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