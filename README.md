# ワンダンス応援ガイド

映画『ワンダンス』を応援するための、ファンが個人で作った非公式ガイドです。作品の公式・配給・劇場とは関係ありません。

## ファイル

- `index.html` … ガイド本体のページ。同じフォルダにある `theaters.json` と `status.json` を読み込んで劇場一覧を表示します。
- `theaters.json` … 全国の劇場マスターリスト（連絡先）。劇場の連絡先を更新するときは、このファイルを書き換えてください。
- `status.json` … 各劇場の上映状況（上映中／非上映）。上映状況を確認し直したときは、このファイルを上書きしてください。
- `ouen.html` … 応援上映（拍手・声出しOK回）を劇場にお願いするための別ページ（`/ouen` で開けます）。
- `ogp.png` … Xなどで共有したときに出る画像（1200×630）。

## theaters.json の形

```json
{
  "title": "リストの題名",
  "checked": "確認日（YYYY-MM-DD）",
  "about": ["リストについての注記"],
  "chains": {
    "チェーン名": { "x": ["XのURL"], "contact": ["問い合わせ先のURL"], "note": ["注記"] }
  },
  "theaters": [
    {
      "name": "劇場名",
      "region": "地方",
      "prefecture": "都道府県",
      "chain": "チェーン名 または null",
      "site": "劇場の公式サイトのURL または null",
      "x": ["劇場個別のXのURL"],
      "contact": ["劇場個別の問い合わせ先のURL"],
      "contact_note": "連絡先の補足（任意）",
      "note": "備考（任意）"
    }
  ]
}
```

- `chain` が null でない劇場は、`chains[chain]` にあるチェーン共通の窓口も使えます。送るときは本文に劇場名を書いてください。
- 劇場の `x` と `contact` は、その劇場個別の窓口だけを入れます。チェーン共通の窓口は `chains` 側に書きます。
- 電話番号は載せていません。

## status.json の形

```json
{
  "checked": "確認日（YYYY-MM-DD）",
  "source": "上映状況の出典URL",
  "about": "注記",
  "showing": { "劇場名": true }
}
```

`showing` のキーは `theaters.json` の `name` と一致します。上映中なら `true`、上映していなければ `false` です。
