# sfntkit

TrueType のフォントを読み書きして加工する Go のライブラリ。OS に依る処理はなく、Go が動く環境で使える。
使う文字のグリフだけを残すサブセット、WOFF2 の書き出し、輪郭を太らせて太字を作る処理ができる。
扱えるのは glyf の輪郭を持つフォントだけで、CFF（OpenType の PostScript の輪郭）は読めない。

## インストール

必要なもの: Go 1.27 以上。

```sh
go get github.com/pithos-day/sfntkit@latest
```

## 使い方

| パッケージ | 説明 |
| --- | --- |
| `sfnt` | フォントのテーブルとグリフの読み書き、文字で選んだグリフだけを残すサブセット、WOFF2 の書き出し |
| `embolden` | 輪郭を外側へ広げて太らせる。点の列を受け取るので、フォントの形式に依らない |

フォントを使う文字だけに絞って WOFF2 にする例:

```go
package main

import (
	"log"
	"os"

	"github.com/pithos-day/sfntkit/sfnt"
)

func main() {
	b, err := os.ReadFile("font.ttf")
	if err != nil {
		log.Fatal(err)
	}
	font, err := sfnt.Parse(b)
	if err != nil {
		log.Fatal(err)
	}
	// 使う文字のグリフだけを残して、WOFF2 にする
	subsetter, err := sfnt.NewSubsetter(font)
	if err != nil {
		log.Fatal(err)
	}
	subset, err := subsetter.Subset([]rune("こんにちは"))
	if err != nil {
		log.Fatal(err)
	}
	woff2, err := subset.WOFF2()
	if err != nil {
		log.Fatal(err)
	}
	if err := os.WriteFile("font.woff2", woff2, 0o644); err != nil {
		log.Fatal(err)
	}
}
```

- 太字は、`Font.Glyphs` で取り出した輪郭を `embolden.Embolden` で太らせ、`Font.SetGlyphs` で書き戻して作る
- `Subsetter.Covered` は、渡した文字のうちフォントにあるものだけを返す

## 開発

```sh
go test ./...
```

## ライセンス

MIT
