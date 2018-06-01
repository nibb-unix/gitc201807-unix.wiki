## UNIX 基礎
#### 印刷教材 p22 「実習15」
 - 誤： copyfile
 - 正： newfile

#### 印刷教材 p28 「リダイレクションの例・出力」
 - 誤： $ grep GO * 1433?_HUMAN.sprot >> GO.counts
 - 正： $ grep GO 1433?_HUMAN.sprot >> GO.counts

#### 印刷教材 p31 「実習22」
- 誤：  $ cp ~/data/1_unix/sprot/testpg .
- 正：  $ cp ~/data/1_unix/**bin**/testpg .

#### 印刷教材 p42 「実習28」
- 誤：  $ ./configure --without-lzma --prefix=/Users/cproom
- 正：  $ ./configure --without-lzma --prefix=/Users/nibb

## エディタとスクリプト
#### 印刷教材　p47 「実習」
- 誤： $ emacs test.txt
- 正： $ emacs **text**.txt

#### 印刷教材　p55 「スクリプトの実行権」
- 誤： $ ./exapmle3.sh
- 正： $ ./example3.sh （２箇所）

## R入門
#### 印刷教材 P67 「（参考）plotのオプション」 下から3行目
- 誤： plot(par)
- 正： help(par)
#### 印刷教材 P73 データフレームの読込み(2) 下から3行目
- 誤： デフォルトでセパレータまたは空白文字、
- 正： デフォルトでセパレータがタブまたは空白文字

## クオリティコントロールとNGS基本ツール
#### 印刷教材 p114「Seqkitコマンド例」
- 誤： fastqファイルからfastqファイルに変換する
- 正： fastqファイルからfastaファイルに変換する

- 誤： fastq/fastqファイルを複数のファイルに分割する
- 正： fastq/fastaファイルを複数のファイルに分割する

- 誤： fastq/fastqファイルから一部のsamplingする
- 正： fastq/fastaファイルから一部のsamplingする

## Unixによるテキストファイル処理
#### 印刷教材 p134およびp135「FASTA形式ファイルの処理例」
コマンドの(2) 部分

- 誤： sed 's/^>//'
- 正： sed 's/^> //' （大なり記号の横にスペースが必要）

同ページ内 (3) 部分

- タブ記号(¥t) を入力するには、Command+v を押した後、タブキーを押すことで入力できる。

#### 印刷教材 p139「算術計算(awk)」

- 誤： 􏰟􏰁􏰕􏰖(前の値11􏰑）+117=134
- 正： (前の値11􏰑）+117=128

- 誤： 􏰟􏰁􏰕􏰖(前の値134􏰑）+33=167
- 正： (前の値128􏰑）+33=161

## 演習
#### 復習問題5「クォリティコントロールとNGS基本ツール」

1. のパラメータについて
- 誤： -qv 30
- 正： -q 30

- 誤： -mincut 50
- 正： -m 50
