# 開発者の手引き
English version: [[DeveloperHowto]]

## bug report

* [Redmine](http://redmine.ruby-lang.org)
  * project:ruby-master
  * project:ruby-18
* [Rubyforge の Ruby プロジェクト](http://rubyforge.org/projects/ruby/) の Bug Tracking System
* [Debian](http://bugs.debian.org/cgi-bin/pkgreport.cgi?src=ruby-defaults)
* [FreeBSD](http://www.freebsd.org/cgi/query-pr-summary.cgi?category=&severity=&priority=&class=&state=&sort=none&text=ruby&responsible=&multitext=&originator=&release=)
* [NetBSD](http://www.NetBSD.org/cgi-bin/query-pr-list.pl?numbers=&originator=&responsible=&state=open&state=analyzed&state=feedback&state=suspended&arrival_start=&arrival_end=&closed_start=&closed_end=&last_modified_start=&last_modified_end=&text=ruby)
* [Fedora](https://bugzilla.redhat.com/bugzilla/buglist.cgi?bug_status=NEW&bug_status=ASSIGNED&bug_status=REOPENED&bug_status=MODIFIED&short_desc_type=allwordssubstr&short_desc=ruby&long_desc_type=allwordssubstr&long_desc=)
* [MacPorts](http://trac.macports.org/query?status=assigned&status=new&status=reopened&order=priority&port=~ruby&col=id&col=summary&col=port&col=status&col=owner&col=type&col=priority&col=milestone)

## coding style

* indent
  * C は 4
  * Ruby は 2
* tab/space
  * Ruby コードは TABなし [ruby-dev:19388]
  * CコードでもTABを使わずspaceだけを使う [Bug #14246]
* 改行コード
* 関数の宣言のスタイル
  * 1.8はK&amp;R1e、1.9 からは ANSI C style
    * VC のバグを回避するために、ポインタを利用する無引数関数は関数定義以外にプロトタイプ宣言をすること
* 標準
  * C99
     * Travis/AppVeyor/RubyCI で動作するものに限る。詳細は [[ruby-master:C99]] を参照
  * [[ruby-master:Assumptions]] も参照
* Ruby コードの coding style [[ruby-dev:19388]]
  * TABなし、2スペースインデント
  * 最終的にはRDoc付加(本人かボランティアかは不問)
  * 変数とメソッドのcamelCaseは非推奨
  * クラス名・モジュール名はCamelCase
  * その他の定数は大文字で_で区切る
* naming rule [[ruby-list:12517]]
  * 単語の先頭の文字は必ず大文字
  * 略語は全部大文字

### Emacs の場合

misc/ruby-style.el や misc/ruby-mode.el を使う。

### Vim の場合

.vimrc に例えば以下のように書く

```
au FileType c setl ts=8 sw=4 noexpandtab
au FileType ruby setl nowrap tabstop=8 tw=0 sw=2 expandtab
let g:changelog_timeformat = "%c"
let g:changelog_username = "FOO, Bar  <foobar@ruby-lang.org>"
```

または、[mrkn/vim-cruby](https://github.com/mrkn/vim-cruby) を使うと良い。

## 移植性確保

* GNU/Linux 依存にしない
* Windows を忘れない
* BSD make はデフォルトで set -e しているので、戻り値が 0 以外になってはいけない

## ビルド方法

### 必要なもの

* Cコンパイラ :)
* autoconf (2.60 以降、VC++ 利用時を除く)
* bison (2.2 以降)
* (gperf (lex.c を自分で作る時、3.0以降))
* コードサイニング証明書 (Macのみ。[OS XでGDBを使う（ためにコード署名をする）](http://qiita.com/takahashim/items/204ffa698afe09bd4e28)参照し、証明書名を環境変数RUBY_CODESIGNに設定する)
* ruby
  * ruby 1.9 を作る時は別に ruby が必要 (これは 1.8 でもよい)
  * クロスビルドをする場合は、作ろうとしているのと同じバージョンのホスト環境ネイティブの ruby が必要

Debianなら以下のコマンド一発で必要なものは入る

```
aptitude build-dep ruby1.9.1
```

さもなくば以下のものを入れる:

* Tcl/Tk
* NDBM/QDBM
* GDBM
* Ncurses (あるいは類似の何か)
* OpenSSL
* readline/editline(libedit)
* zlib
* libffi
* libyaml
* libexecinfo (FreeBSD)

## 特殊なビルドプラットフォーム

<dl>
<dt>[Linux on pa-risc](http://www.parisc-linux.org/cluster.html)</dt>
<dd>see [ruby-dev#36732](http://blade.nagaokaut.ac.jp/cgi-bin/scat.rb/ruby/ruby-dev/36732)</dd></dl>

* x86 以外で、個人では用意が難しい環境の場合、上記の様にサポートしてくれる団体などに助力を頼みましょう。
* 各アーキテクチャで動作させたい場合は、動かせるマシンを借りられないかどうかを Debian Project に相談してみてください。

### UNIX系の場合

```
$ git clone https://git.ruby-lang.org/ruby.git /path/to/source/directory
$ cd /path/to/source/directory
$ autoconf
$ cd /path/to/build/directory
$ /path/to/source/directory/configure
$ make
```

### mswin系の場合

```
> git clone https://git.ruby-lang.org/ruby.git drv:\path\to\source\directory
> cd drv:\path\to\build\directory
> drv:\path\to\source\directory\win32\configure
> nmake
```

### build directory

もちろん相対パスでの指定も可

## configure

### --enable-shared

共有ライブラリにする。

### --enable-pthread

1.9 では obsolete。

### --disable-install-doc

rdoc を生成、インストールしない

### --with-opt-dir

ヘッダやライブラリのサーチパスを追加する

### optflags

コンパイラに与える最適化フラグ。gdb でステップ実行する時は -O0 を指定していないとあらぬところへ飛んだりする。

### debugflags

コンパイラに与えるデバッグフラグ。-ggdb3 を指定するとマクロを gdb でいじれるようになるので便利。

### warnflags

コンパイラに与える警告フラグ。-Wall -pedantic -Wno-long-long とか指定したりする。

### --with-exts

ビルドする拡張ライブラリの指定。ext/foo をビルドしたくない場合、--without-foo と指定しても可能。

### --prefix

インストール先の指定。

### 設定例

* https://gist.github.com/459523

## Makeターゲット

### RUBY処理系

各ターゲットごとに、幾つかの種類のRuby処理系を利用する

<dl>
<dt><kbd>BASERUBY</kbd></dt>
<dd>現在システムにインストールされている<kbd>ruby</kbd>コマンドを利用する。ビルド対象のRubyとはバージョンが異なることもよくある。

* 例: BASERUBYは1.8.7, 構築対象は1.9</dd>
<dt><kbd>MINIRUBY</kbd></dt>
<dd>* <kbd>miniruby</kbd>を利用する
  * <kbd>miniruby</kbd>はビルド途中で構築される、拡張ライブラリなどを含まない最小構成のRuby。これを利用して完全なRubyを構築する
* <kbd>make</kbd>に変数<code>MINIRUBYOPT</code>を指定すれば<kbd>miniruby</kbd>に引数を渡せる。
  <pre>% make loadpath
  ./miniruby -I../../lib -I.ext/common -I./- -r../../ext/purelib.rb -e 'p $:'
  ["/Users/yugui/src/ruby/mri/lib", "/Users/yugui/src/ruby/mri/tmp/array/.ext/common", "."]
  % make loadpath MINIRUBYOPT=-v
  ./miniruby -I../../lib -I.ext/common -I./- -r../../ext/purelib.rb -v -e 'p $:'
  ruby 1.9.0 (2008-10-09 revision 0) [i386-darwin9.5.0]
  ["/Users/yugui/src/ruby/mri/lib", "/Users/yugui/src/ruby/mri/tmp/array/.ext/common", "."]</pre></dd>
<dt><kbd>RUNRUBY</kbd></dt>
<dd>* ビルドされたバージョンのRubyを利用する。主にテストやベンチマークのターゲットで利用される。
* スクリプト<kbd>$(srcdir)/runruby.rb</kbd>を経由する
  * <kbd>make</kbd>に変数<code>RUNRUBYOPT</code>を指定すれば<kbd>runruby.rb</kbd>に引数を渡せる。
  <pre>% make test-all RUNRUBYOPT=--debugger</pre>
  で、gdb制御化のRubyでtest-allを実行する。</dd></dl>

### 構築

処理系の構築

<dl>
<dt>all</dt>
<dd>(デフォルト) rubyをビルドする</dd>
<dt>golf</dt>
<dd>gorubyをビルドする</dd>
<dt>miniruby</dt>
<dd>添付拡張ライブラリやエンコーディングを含まない最小構成のインタプリタ(miniruby)をビルドする</dd>
<dt>ruby</dt>
<dd>拡張ライブラリをビルドせずにrubyインタプリタをビルドする</dd>
<dt>main</dt>
<dd>rubyインタプリタおよび拡張ライブラリをビルドするが、rdocを処理しない</dd></dl>

個々のコンポーネント

<dl>
<dt>prereq</dt>
<dd>srcsとincsとpreludesを実行する</dd>
<dt>srcs</dt>
<dd>定義ファイルから幾つかのCソースコードを生成する</dd>
<dt>preludes</dt>
<dd><kbd>*prelude.rb</kbd>から、そのRubyコードを実行する処理をC言語ソースとして生成する</dd>
<dt>incs</dt>
<dd>定義ファイルから幾つかのCソースコード片やヘッダ(要するに<code>#include</code>されるもの)を生成する。主にYARVとtranscode

<dl>
<dt>incs-enc</dt>
<dd>コードポイント対応表から変換処理を生成する</dd></dl></dd>
<dt>encs</dt>
<dd>エンコーディングクラス群をビルドする</dd>
<dt>exts</dt>
<dd>拡張ライブラリ群をビルドする</dd></dl>

ドキュメント

<dl>
<dt>rdoc</dt>
<dd>rdocを処理してドキュメントを生成する</dd></dl>

### インストール

<dl>
<dt>install</dt>
<dd>構築されたRubyをインストールする</dd>
<dt>install-nodoc</dt>
<dd>同上。ただし、ドキュメントはインストールしない。</dd>
<dt>install-ext</dt>
<dd>拡張ライブラリだけインストールする</dd>
<dt>install-lib</dt>
<dd>ライブラリだけインストールする</dd>
<dt>install-doc</dt>
<dd>ドキュメントだけインストールする</dd>
<dt>install-man</dt>
<dd>マニュアルページだけインストールする</dd></dl>

### 消去

<dl>
<dt>clean</dt>
<dd>オブジェクトファイルを中心に生成物を削除する。自動生成されたソースコードは残る。

<dl>
<dt>clean-local</dt>
<dd>処理系本体とminirubyだけcleanする</dd>
<dt>clean-ext</dt>
<dd>拡張ライブラリだけcleanする</dd>
<dt>clean-enc</dt>
<dd>エンコーディングとtranscode関係だけcleanする</dd>
<dt>clean-doc</dt>
<dd>生成したドキュメントをcleanする(1.9.3 feature)</dd>
<dt>clean-golf</dt>
<dd>goruby関係だけcleanする</dd></dl></dd>
<dt>distclean</dt>
<dd>cleanに加えてconfigureスクリプトの出力やそれに影響される自動生成ソースコード、Makefileを削除する。

<dl>
<dt>distclean-local</dt>
<dt>distclean-ext</dt>
<dt>distclean-enc</dt>
<dt>distclean-doc</dt>
<dt>distclean-golf</dt></dl></dd>
<dt>realclean</dt>
<dd>distcleanに加えてconfigureスクリプトに影響されない自動生成ソースコードも削除する。

<dl>
<dt>realclean-local</dt>
<dt>realclean-ext</dt>
<dt>realclean-enc</dt>
<dt>realclean-doc</dt>
<dt>realclean-golf</dt></dl></dd></dl>

### テスト

<dl>
<dt>test</dt>
<dd>簡単なテストを実行する

<dl>
<dt>btest-ruby</dt>
<dd>後述</dd>
<dt>test-sample</dt>
<dd><kbd>MINIRUBY</kbd>で<kbd>sample/*.rb</kbd>の実行を確認する</dd>
<dt>test-knownbug</dt>
<dd><kbd>MINIRUBY</kbd>で<kbd>KNOWNBUGS.rb</kbd>をknown bugs再現コードを実行する。<kbd>KNOWNBUGS.rb</kbd>の記入基準は、<kbd>bootstraptest/test_*.rb</kbd>に含めるべきだが含めるとbtestに失敗するテストである。</dd></dl></dd>
<dt>test-all</dt>
<dd><kbd>RUNRUBY</kbd>で詳細なテストを実行する。

* <kbd>make install</kbd>しなくても動くべき
  * でも実際には<kbd>make install</kbd>しておかないと動かないテストもある。
* <code>TESTS</code>変数が<kbd>test/runner.rb</kbd>に引数として渡される。途中経過を詳細に表示するには、
  <pre>make test-all TESTS=-v</pre>
  特定のテストファイル<kbd>test/hoge/test_foo.rb</kbd>だけを実行するには
  <pre>make test-all TESTS=hoge/test_foo.rb</pre>
  特定のディレクトリ内のテストファイル<kbd>test/hoge/test_*.rb</kbd>をまとめて実行するには
  <pre>make test-all TESTS=hoge</pre>
  特定のテストケース<kbd>test_foo</kbd>を除外するには
  <pre>make test-all TESTS="-n '/^(?!test_foo)$/'"</pre></dd>
<dt>check</dt>
<dd>testとtest-allを両方実行する</dd>
<dt>btest</dt>
<dd>unittestライブラリが動かない場合用のテストを<kbd>miniruby</kbd>で実行する

変数<code>OPTS</code>経由で<kbd>bootstraptest/runner.rb</kbd>に引数を渡せる。</dd>
<dt>btest-ruby</dt>
<dd>btestを<kbd>ruby</kbd>を使って実行する</dd></dl>

### 解析と試行錯誤

<dl>
<dt>run</dt>
<dd><kbd>miniruby</kbd>で<kbd>$(srcdir)/test.rb</kbd>というファイルを実行する。</dd>
<dt>runruby</dt>
<dd>ビルドした<kbd>ruby</kbd>で<kbd>$(srcdir)/test.rb</kbd>というファイルを実行する。<kbd>-I</kbd>も適切に設定されるので便利。</dd>
<dt>gdb</dt>
<dd>gdb制御下の<kbd>miniruby</kbd>で<kbd>$(srcdir)/test.rb</kbd>というファイルを実行する。

<kbd>$(srcdir)/breakpoints.gdb</kbd>にブレークポイントを指定しておける。</dd>
<dt>gdb-ruby</dt>
<dd>gdb制御下の<kbd>ruby</kbd>で<kbd>$(srcdir)/test.rb</kbd>というファイルを実行する。</dd>
<dt>parse</dt>
<dd><kbd>miniruby</kbd>で<kbd>$(srcdir)/test.rb</kbd>というファイルを解析してYARV機械語を逆アセンブルしてダンプする</dd>
<dt>benchmark</dt>
<dd>ベンチマークを実行する。変数OPTSを経由して<kbd>benchmark/driver.rb</kbd>に引数を渡せる。

後述のベンチマークの項も参照。</dd></dl>

### [RubySpec](http://www.rubyspec.org)連携

<dl>
<dt>update-rubyspec</dt>
<dd>RubySpecの作っているspecを更新する</dd>
<dt>test-rubyspec</dt>
<dd>specへの適合を検証する

<pre>make test-rubyspec MSPECOPT='-V -j -f s /library/date/civil_spec.rb'</pre></dd></dl>

### その他

<dl>
<dt>up</dt>
<dd>ワーキングコピーの内容をリポジトリの最新に更新する</dd>
<dt>love</dt>
<dd>up, all, test, install, test-all を実行する。とりあえずビルド&amp;テストというときはこれを実行</dd>
<dt>dist</dt>
<dd>リポジトリからスナップショットを取得してtarballを作成する</dd>
<dt>help</dt>
<dd>簡単なターゲットの一覧を表示</dd></dl>

﻿

## デバッグ

gdb の場合、rp foo などの便利なコマンドを使える。詳細は .gdbinit 参照。

## ベンチマークの作り方

1. <kbd>($srcdir)/benchmark</kbd>に実行対象ファイルを作成する
2. benchmark_driver.gemで実行

詳細は https://github.com/ruby/ruby/blob/trunk/benchmark/README.md

### Windows上の諸環境の見分け方

<dl>
<dt>mingw32</dt>
<dd>`__MINGW32__`, `_WIN32`</dd>
<dt>mingw64</dt>
<dd>`__MINGW32__`, `_WIN32`, `__MINGW64__`, `_WIN64`</dd>
<dt>VC(32bit)</dt>
<dd>`_MSC_VER`, `_WIN32`</dd>
<dt>VC(64bit)</dt>
<dd>`_MSC_VER`, `_WIN32`, `_WIN64`</dd>
<dt>cygwin</dt>
<dd>`__CYGWIN__`</dd>
<dt>BorlandC</dt>
<dd>`__BORLANDC__`</dd>
</dl>

`__MINGW32__` と `_WIN32` は名前に反して64bitでも定義されるようです。たいへんややこしいですね

## コミュニケーション

* [メーリングリスト](http://www.ruby-lang.org/ja/community/mailing-lists/)を購読することが望ましい(ruby-dev, ruby-core, ruby-cvs)
* 時おり、主に日本で開発会議が開かれる。

#### 自動リンク

* URLっぽいものを書くとbotが読みに行ってtitleを取得する
* [ruby-core:12345], [ruby-dev:12345] と書くとbotが対応するメーリングリストアーカイブへのリンクを表示する
* r12345 と書くとbotがViewVCの対応するリビジョンへのリンクを表示する
* [Bug ＃1234] などと書くとbotがredmineの対応するチケットへのリンクを表示する(#は半角)

#### 謎コマンド

<pre>command> arguments</pre>

と書き込むとbotがコマンドを処理する

<dl>
<dt>google&gt; search phrase</dt>
<dd>google検索</dd>
<dt>dice&gt; english</dt>
<dd>英和</dd>
<dt>dicw&gt; 日本語</dt>
<dd>和英</dd>
<dt>dicj&gt; 日本語</dt>
<dd>国語辞典</dd>
<dt>trans&gt; 文章</dt>
<dd>Google翻訳。言語を自動認識した結果が日本語なら英語に、日本語以外なら日本語に翻訳する。</dd>
<dt>wp&gt; topic</dt>
<dd>Wikipedia日本語版検索</dd>
<dt>google code&gt; phrase lang:ruby</dt>
<dd>google code検索</dd>
<dt>paste&gt;</dt>
<dd>コードなどを一時的に貼り付けておくためのURLを新規に生成する。あくまで一時的なので知らない間に消えちゃっても困らないデータにだけ使うこと。</dd>
<dt>fpaste&gt;</dt>
<dd>画像などのファイルを一時的に貼り付けておくためのURLを新規に生成する。あくまで一時的なので知らない間に消えちゃっても困らないデータにだけ使うこと。</dd></dl>

## 資料

<dl>
<dt>[Ｓ・Ｐ・ハービソン３世とＧ・Ｌ・スティール・ジュニアのCリファレンスマニュアル](http://www.amazon.co.jp/dp/4434124234)</dt>
<dd>C言語の仕様について網羅的に書かれた良書。CRubyコミッタはとりあえず読んでおくべき。</dd>
<dt>[The Open Group Base Specifications Issue 7](http://pubs.opengroup.org/onlinepubs/9699919799/toc.htm)</dt>
<dd>POSIXの仕様を確認したい時に見る</dd>
<dt>[インテル® 64 および IA-32 アーキテクチャー・ソフトウェア・デベロッパーズ・マニュアル](http://www.intel.co.jp/content/www/jp/ja/processors/architectures-software-developer-manuals.html)<dt>
<dd>『最適化リファレンス・マニュアル』はCプログラマでも参考になります。</dd>
<dt>[Rubyソースコード完全解説](http://i.loveruby.net/ja/rhg/)</dt>
<dd>Ruby 1.7ベースのソースコード解説。古いが参考になる。</dd>
<dt>[RHG strikes back](http://qwik.jp/rhg-strikes-back/)</dt>
<dd>Ruby 1.9の実装を読む集い</dd></dl>

## プラットフォーム

* Darwin version and OSX version: OSX 10.x.y == Darwin (x+4).y.0

## 歴史的

* [昔のバージョン](http://pub.cozmixng.org/%7ethe-rwiki/rw-cgi.rb?cmd=view;name=DevelopperHowto)
