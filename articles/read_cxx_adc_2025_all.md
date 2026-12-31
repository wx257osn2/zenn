---
title: "C++ Advent Calendar 2025 感想文"
emoji: "🎄"
type: "tech"
topics: ["cpp"]
published: true
---


:::message
この記事は[C++ Advent Calendar 2025](https://qiita.com/advent-calendar/2025/cxx)の25日目が空いているので1年後に枠に埋めたものです(本来のAdC記事ではない)．
一応書いておくと24日目は[@tomolatoon](https://twitter.com/tomolatoon_tw)さんの「[C++20のコルーチンを理解したい](https://qiita.com/tomolatoon/items/eb55f2d534d4869bb63e)」でした．
:::

2026年も年の瀬ですが皆様如何お過ごしでしょうか．
PCパーツがありえん高騰する昨今，なんと私のPCくんはストレージが不調でちょくちょくBSoDで死ぬんですが，2月くらいにRAMディスク上にzennのリポジトリを置いた状態で5日目後半～12日目くらいまで書いていたところでBSoDでPCが死んだ結果書いたものとやる気が吹き飛んでしまい1年くらい放置して今に至ります．
そういうわけで，なんか書き出しは2026年冒頭なのですが(実際5日目までは2026年頭に公開してましたしね)，記事の大半は2026年末に書かれたものとなります^[各位遅くなって本当にすいません…]．
それではどうぞ:

---

2026年が始まってしまいました．今年も皆様よろしくお願いします．
さて，昨年も[C++ Advent Calendar 2025](https://qiita.com/advent-calendar/2025/cxx)にはたくさんの方にご参加いただきありがとうございました．
なんだかんだとバタバタしていて12月中には読めていなかったので，年を跨いでしまいましたが感想文を書こうと思います．

# C++ Advent Calendar 2025 感想文

## Day1 『[【C++AdC】std::source_locationで呼び出し元を検知する](https://zenn.dev/plasma_e/articles/35d8527669eca1)』

1日目， `std::source_location` をいい感じに埋め込みたい話．
この手の話だと私は記事とは異なりスタックトレースを使ってしまいがちで，過去には

- [Windows APIのラッパーライブラリ](https://github.com/wx257osn2/will)でネイティブのスタックトレース機構をexpectedや例外に載せることでWin APIの失敗事由をcall stack付きで表示できるようにしたり，
- MSVCに `std::stack_trace` が実装された頃に `std::expected` と `std::bad_expected_access` に無理やり `std::stack_trace` を載せる実験をしたり(非公開)

したことがあります．
ちなみにこれらはいずれも「 `std::expected` でエラーを得た箇所と，それを `std::bad_expected_access` で発火した箇所は異なるので両方のスタックトレースが必要だよね」みたいなのが根底のモチベーションなのですが，まぁ本筋とは関係ないので一旦置いておきます．

さて，記事中では `std::source_location::current()` を呼び出し元からどのようにして受け取るか，という問題で苦心していました．
これは `std::stack_trace::current()` でもある程度同じ問題を抱えているため，わかるな～という気持ちがあります．
可変長引数とデフォルト引数が相性悪いんですよねぇ．
また， `std::expected` などと組み合わせた際は `current()` を取る位置が `expected` の移譲されたコンストラクタだったり `std::expected::value()` 内だったりすることがあり，見栄えが良くないことも多かったです．
一方で，スタックトレースは呼び出し箇所ピンポイントのみならずそこまでの過程も拾えるので，極端な話見栄えを気にしなければ一応使えないこともないです．
`source_location` はその辺りがかなりシビアなので，デフォルト引数をどのように受けるか，という問題はより深刻と言えます．
まぁだからといって引数全部に「デバッグ情報を追加」と明記するのも大変そうなので，なんかもっとこう…アスペクト指向的なアプローチとか，DSLっぽい方策を持ってきたほうが方向性としては良さそうな気がします(具体的になにかアイデアがあるわけではないですが)．

ちなみにIさんはデバッグといえば由緒正しきprintfデバッグです．
ようわからんフレームワークとか使ってるとプロセスが複数いたりスレッドが勝手に生えたりしてようわからんので，なんだかんだいって結局これに限る．

## Day2 『[C++で正規表現](https://qiita.com/K10K10/items/3f2e5cb3c964de45a80e)』

2日目， `std::regex` の話．
正規表現を使う際は `)"` が出てきうるので，私は大抵生文字列リテラルにはprefix/suffix(_d-char-sequence_)を指定しますね．
例えば次のように: `R"re(U"([a-z]*|42)")re"` (これは `U"abc"` や `U"42"` にマッチする正規表現)
prefix/suffixは大抵 `re` を使いますが，これで都合が悪ければ適当に変えます．

> markdown の*強調*(*)をHTMLの\<em>\</em>へ置換する

ちょっとしたサンプルコードなのであんまり言っても仕方のないことですが，これは実用上あんまり上手く行かないですね．
とりあえず提示されたコードは

- 文字列として空白を入力できないので `std::cin >> input;` を `std::getline(std::cin, input);` に変える
- 全体マッチしないと置換してくれないので `regex_match` を `regex_search` に変える

として，例えば `* abc*` というmarkdownを考えてみましょう．
これは記事のコードで処理すると `<em> abc</em>` となりますが，実際にそのままmarkdownとしてレンダリングすると以下のようになります:

* abc*

そう，本来は `<li> abc*</li>` に落ちるべきなのです．
他にも `*abc *` もまた *abc * と一般的なMarkdown処理系では強調されません．
これは[CommonMark SpecのEmphasis and strong emphasisの節](https://spec.commonmark.org/0.31.2/#emphasis-and-strong-emphasis)辺りにも書いてありますが，空白文字が周囲にある場合delimiter runとして扱われなくなりうるからですね．
他にも `*abc* d*` が `<em>abc</em> d*` ではなく `<em>abc* d</em>` とされてしまう問題もありますから，
少なくともこれらについてケアしてみると `R"(\*(\S|\S.*?\S)\*)"` ぐらいの複雑さにはなるでしょうか．
それでも `*abc\*` なども `<em>abc\</em>` として処理されてしまう問題がありますから，ちゃんとした実装にするにはまだまだ遠い道のりです．
[あなたと犬小屋，今すぐ動作確認](https://wandbox.org/permlink/iDZcfdRhR3v5T84f)

ところで上記の `*abc* d*` のために最左最短マッチ(`.*?`)を導入しましたが，これを入れると今度は `*a **bc** d*` などが `<em>a *</em>bc<em>* d</em>` となり壊れます(最長マッチであれば `<em>a **bc** d</em>`)．
Markdownは他にも複雑な仕様をいくつも持っており，こうした仕様を正しく処理するには正規表現ではなく構文解析が必要^[一般に入れ子を正しく扱うには構文解析が必要なことが広く知られています]です．
`std::regex` は入りましたが，皆さんも必要に応じてときには横着せずちゃんと構文解析をしましょう^[Iさんのヒミツ: 実は構文解析が専門だったらしい]．

## Day3 『[RESTful malloc Server × std::mdspan AccessorPolicy](https://qiita.com/yohhoy/items/88b40a4d17d087fdcf6f)』

3日目， `std::mdspan` のアクセスポリシーの抽象化能力がすごいの話．
本来 `std::mdspan` のアクセスポリシーは「オフセットが与えられたときそれを用いてメモリ空間にどのようにアクセスするのか」を扱うクラスです．
例えばアラインされたメモリ空間に対してストライドアクセスしたり，あるいは与えられた多次元配列がその周辺座標にまでタイル状に拡張されてると見做したり(2次元配列が無限に繰り返される空間であれば剰余によって元の領域にマップするアクセッサを考えられる)，といった形です．
しかし，アクセスポリシーがアクセス時に返す要素への参照型 `reference` は必ずしもアクセス先の要素型 `element_type` に対する参照 `element_type&` である必要は無く，そこにプロキシ型を挟むことでメモリ空間へのアクセスのみならず「多次元配列」のように見做せる任意の読み書き操作を扱うことが可能です^[この説明からもわかる通り，そして記事にも記載の通り， `reference` は原則として `element_type&` であることが想定されているはずで，これはライブラリ機能の濫用であるという認識は持っておいたほうが良いでしょう．それはそれとしてできるので…]．
というわけで，メモリ空間の確保・解放・アクセスをHTTP経由で行えるサーバー・クライアントを実装して隠蔽してみた，というのが記事の内容．

元ネタは記事末尾に記載の通りいくつかあって，技術的な部分(`std::mdspan` のアクセスポリシーを濫用する話)はCppCon 2023のLT "Spanny: Abusing C++ mdspan is Within Arms's Reach" (拙訳: Spanny: mdspanの濫用は手の届くところに^[ロボットアームの手が届く範囲にアクセスできる，という話とかけているオシャレタイトル…のはず])です．
このLTではロボットアームに備え付けられたセンサからビール箱の中身を確認し，箱の各スロット内にビールが入ってるかどうかを確認する，というコードを `mdspan` を2重for文で回すようなコードで実現するためにアクセスポリシーを自作する話でした．
そしてもう一方のRESTful malloc serverについては主に私と親しい人々の身内ネタなのですが，これの出自については長くなるため[別記事にまとめました](https://gist.github.com/wx257osn2/4942ce3b8e8f57f037f24d1316b38335)．「低級言語」って何の話？といった疑問をお持ちであれば是非．

## Day4 『[Expression templatesのダングリング対策について](https://sukeya.github.io/articles/expression_templates/)』

4日目，expression templateの中間クラスでメンバにconst lvalue-refを持たせるとdangling referenceが発生しうるのをどう回避するかという話．
私はよくETを用いたライブラリを作っているのですが，後述する理由でETの各ノードのメンバは全部値型で持たせてきました．
値型であれば寿命はオブジェクトと同期するので何も心配しなくてよいわけですね．
しかしETで生成される式なんてどうせ一時オブジェクトしか含まれないやろ，ぐらいの雑な気持ちでいると，たしかに記事のように名前束縛したものを使うことは十分考えられますし，寿命がETの式より長いことがわかっているなら参照で取り回したほうがコピーコストが削減できて嬉しいみたいなことはありうるのですよね．
実際，試しに `BinaryExpr` のメンバを値型で取り回すように書き換えてみると `main` 冒頭で `std::function` のコピーコンストラクタが呼ばれるようになる(`f + g` でコピーを回避できていない)ことがわかります．

さて，実はこの問題標準ライブラリ上で既にアプローチがなされています．
そう， `std::reference_wrapper` です．
意外と知られていないことですが `std::reference_wrapper` は `operator()()` を持っていますので，関数オブジェクトの参照を取り回す際に透過的に使用することができます^[`std::reference_wrapper` の定義ヘッダは `<functional>` であることを思い出しましょう．STLアルゴリズムのcallbackで使うことなどを念頭に設計された部分があることがわかりますね]．
つまり，値セマンティクスとして通常通りコピーしてほしければ `f` ，ムーヴして渡したければ `std::move(f)` ，そして参照として持ち回してほしいのであれば `std::cref(f)` とすればよいわけです．

プログラマが適切に呼び出すことを念頭に置けば^[C++を使うユーザーにはこれを期待してよいでしょう]，やはりETの各ノードのメンバは値型で持たせて良さそうです．
そういうわけで，私は値型で持たせています，という話でした．

## Day5 『[C++コンパイル時コード生成で（Rustみたいに）先を見通す型推論　〜コンパイルは2回〜](https://qiita.com/Raclamusi/items/6a0fe8134e2bba6dbf59)』

5日目，C++にtype inferenceを導入したい！の話．
実現手段として，コンパイルを2回します． _おまえは何を言っているんだ_ (画像略)

実は日本語で「型推論」と呼ばれるものは2種類あります: type deductionとtype inferenceです．
いずれも型の記述を省略できる機能ですが，その内実は少々異なります．
Type deductionは主にC++の用語で， `auto` キーワードや `template` 関数の `template` パラメータなど，直接渡された式からその型を導出する仕組みです:

```cpp:type deductionの例
template <typename T>
auto f(T x) {  // 引数に渡された式からTを導出する
  return x;    // return文に渡した式から戻り値型を導出する
}

auto a = 3.14f;  // 初期化式から変数の型を導出する
```

これらはいずれも右辺から左辺，式で変数や戻り値といったものを初期化^[C++ワードとしては厳密ではない]する際に式の型をそのまま充てるといったものです．
一方type inferenceの対象はより広く，例えば以下のように「使われ方」から型情報を推論することができます:

```cpp:type inferenceの例(実際にはできないが)
void f(double& x);

auto x;
f(x);  // double型の引数として使われているのでxはdouble型
       // (実際にはxの定義時点で型が定まらないのでこのC++コードはコンパイルエラー)

int g(auto x) {
  return x;  // xがint型の戻り値として返されるので引数xはint型
}            // (実際には呼び出し毎に異なるgがインスタンス化され，intに暗黙変換可能な場合のみコンパイルが通る)
```

C++はtype deductionはできますがtype inferenceはできません．
これはC++の型システムがボトムアップに型を同定していくからです: primary expressionが型を持ち，compound expressionはその要素のprimary expressionから型が決定されます．
primary expressionの型が不明なとき，そのプログラムはill-formedです．
そしてボトムアップに型を持ち上げる際に記述を省略可能なのがtype deductionです．
一方，Hindley-Milnerベースの型システムでは型の制約を連立方程式のように列挙して各変数の解を求めるように単一化していきます．
これは方向とか無い操作なので，型検査時点で型が明示されていない変数もその全ての利用箇所から総合して型が決定されます．
言うなればHMベースの型システムにおいてtype inferenceとは型検査の帰結として当然起こる事象なのです^[この説明では多相に関しては説明を省いているので，詳しく知りたい方は頑張って型システムについて勉強しましょう]．

前置きが長くなりましたが，6日目の記事はコンパイルを2回行うことでC++上にtype inferenceもどきを実装する記事です．
TeXとちゃうねんぞ！って思ったら記事内でも言及があって笑いました．
項書換え系を複数回回すのと一般的なプログラミング言語を複数回コンパイルするのは話がちょっと違うのでは…という気も一瞬しましたが， `HPA_IGNORE(` を `typefile.inc` 冒頭に置いて問題なく処理されるのは2回目のコンパイルでCPPとかいう項書換え系が走り直すからなので，TeXから着想を得たアイデアで間違いないです(？)
1回目のコンパイル時に `static_assert` を使って2回目のコンパイル時に必要なコードをコンパイルエラーとして生成することでコード全体の文脈を一度得た状態で2回目のコンパイルに臨めるので，これを用いてtype inferenceを実現するというわけですね．

ところで，本来のtype inferenceであれば上述のように関数引数として渡したらその関数引数の型から推論したり，あるいは関数のreturn文の式とその返り値型から推論したりできるはずですが，残念ながらhyper autoではこれは上手く動きません．
また，C++には暗黙変換がありますから，例えば `double` と `int` 両方を渡した場合は `double` として推論してほしいですが，これも同様にhyper autoではできません．
というわけで，これらをサポートしてみましょう．

まず前者については `unknown<ID>` が `T` に暗黙変換された場合に `infer` しないのが原因ですから，以下のメンバ関数を `unknown<ID>` に追加することで実現できそうです:

```cpp
    template <class T>
        requires not_same_as<std::remove_cvref_t<T>, unknown>
    constexpr operator T() {
        infer<std::decay_t<T>>();
        return std::declval<T>();
    }
```

一方後者は非常に面倒です．
というのも，現状hyper autoでは1回目のコンパイルで `template <> struct hpa::hyper_auto<ID> { using type = T; };` のようなコードを出力しているのですが，複数の異なる型で呼ばれると

```cpp
template <> struct hpa::hyper_auto<1> { using type = double; };
template <> struct hpa::hyper_auto<1> { using type = int; };
```

のようになってしまうので特殊化の多重定義でコンパイルエラーになってしまいます．
これを回避するためにはまず `hpa::hyper_auto<ID, Depth>` のように引数を増やして，なんとかして

```cpp
template <> struct hpa::hyper_auto<1, 0> { using type = double; };
template <> struct hpa::hyper_auto<1, 1> { using type = int; };
```

のようにしてやる必要があります．
その上で， `type` の定義を `std::common_type_t<T, typename hpa::hyper_auto<ID, Depth - 1>::type>` のようにしてやればいい感じに複数の型の共通型を取れるはずです．
しかし，コンパイル時に `infer` の呼び出し毎に異なる `Depth` を出力することなど可能なのでしょうか．
実は昔は[コンパイル時に呼び出される度に値が増える関数を実装できた](https://txt-txt.hateblo.jp/entry/2015/05/16/173721)ので，これを用いれば `infer` の出力を同じものにしつつ2回目のコンパイル時に異なる `Depth` を得ることができたのですが，現在これはDRで塞がれてしまっていて使えません^[このDRについても話が非常に複雑なのですが，ここに記述するには余白が足りないのでいずれまたどこかで]．

結論から言うと，これは現代でもコンパイラマジックを使えば可能です: `std::__is_complete_or_unbounded()` というbuiltinは直接呼び出した場合はコンパイル時でも呼び出される毎に常に最新の結果を返します^[何かメタ関数とかconstexpr関数を挟んでしまうとそのメタ関数や関数のtemplateパラメータに対して一意な結果となるようにキャッシュされてしまうので最初の呼び出しと同じ結果しか得られなくなる．だからbuiltinの呼び出しを127個並べる必要があったんですね(白目)]．
したがって， `infer` で `std::__is_complete_or_unbounded()` を呼び出すコードを吐いておけば2回目のコンパイル時にいい感じに `Depth` が増えていきます．
具体的には以下のコードは多重定義によるエラーとなりません:

```cpp
template <> struct hpa::hyper_auto<1, std::__is_complete_or_unbounded(std::__type_identity<hpa::hyper_auto<1, 0>>{}) + std::__is_complete_or_unbounded(std::__type_identity<hpa::hyper_auto<1, 1>>{}) + std::__is_complete_or_unbounded(std::__type_identity<hpa::hyper_auto<1, 2>>{}) + std::__is_complete_or_unbounded(std::__type_identity<hpa::hyper_auto<1, 3>>{})> { using type = double; };
template <> struct hpa::hyper_auto<1, std::__is_complete_or_unbounded(std::__type_identity<hpa::hyper_auto<1, 0>>{}) + std::__is_complete_or_unbounded(std::__type_identity<hpa::hyper_auto<1, 1>>{}) + std::__is_complete_or_unbounded(std::__type_identity<hpa::hyper_auto<1, 2>>{}) + std::__is_complete_or_unbounded(std::__type_identity<hpa::hyper_auto<1, 3>>{})> { using type = int; };
```

というわけで後はいい感じに辻褄を合わせれば動きます．ただしclang++には `std::__is_complete_or_unbounded()` は存在しないので，g++限定ですが…
[あなたと犬小屋，今すぐ動作確認](https://wandbox.org/permlink/Ai9PSZcM618waxdQ)

と言っていたら[後者の分についてラクラムシさん本人がもっとまともな実装を提供してくれました](https://x.com/raclamusi/status/2007181744311877735)．
`hyper_auto` リポジトリの [`common_type`](https://github.com/Raclamusi/hyper_auto/tree/common_type)ブランチにあります．
元の実装では1回目のコンパイルで直接 `hyper_auto<ID>` の特殊化を定義することで2回目のコンパイルで提供する型を決定していましたが，この実装では `inference<ID, T>` というIDと型の組を生成するのみに留めています．
そして実際に `hyper_auto<ID>::type` を取るタイミングで，全ての `inference` のリストから `ID` のもののみを取り出して，それらの `T` に対する `common_type` を取る，という結構2回目のコンパイル側に寄せた実装です．
ある変数が取りうる型の一覧を生成して，そこから実際の型を導出するという観点で型環境っぽくもありますし，変なハックが入っていないのでgccじゃないと動かないみたいなこともなく，だいぶいい感じの実装に見えますね！
また，私はこれまで割と(メタプロ面白記事の延長であっても)実用できることを前提としてまず実装を作り，解説記事では四苦八苦する，ということをやってきていたので，記事解説を平易にするために実装を簡易なものにするという発想が無く，その点でも「そういうのもあるのか…」と勉強になりました．

## Day6 『[Re: C++は常に進化している！ C++26・C++23の新機能と今後のトレンド](https://qiita.com/wx257osn2/items/e227f01e1bdff2dd7082)』

6日目，私です！枠が空いていたので穴埋め記事．
改めて書くまでもなく，2025年から継続して多くの人が生成AIとの関わり方について多数の記事を執筆してくださっています．
特に『[生成AIの成果物に責任を持ってくれ](https://note.com/qsona/n/na422e3a68e72)』や『[技術記事と生成AIとの付き合い方（2025年）](https://zenn.dev/yohhoy/articles/tech-article-with-llm2025)』辺りは必読かと思います．

この1年(2025年末→2026年末)でAIが生成できるもののクオリティは随分と変わったと思います．
実際私もAIをゴリゴリ使っている側ですし，そろそろAIそれそのものを否定できる時代ではないでしょう．
[コンテンツの内容がシャバいのが問題なのであってその過程は問題ではない](https://x.com/migisan_vrc/status/2131812183919226903)とする意見にも一定納得できる．
しかしそんな時代にもかかわらず，何とは言いませんが2026年末でもAIポン出しの読むに値しない記事が跋扈している^[率直に言ってここまでマシになってきたのに未だにまともな記事一つ生成できないのは利用者の怠慢という他無い．怠惰が美徳とは言うが結果を出せない状態でやるのはシンプルにサボりなんだよな]のも事実です．
結局，そういう記事を世に出してしまうようなシャバい層がシャバいなりにそれっぽく繕えてしまうのが問題なのですが，一方でこの"シャバさ"という概念を適切に言語化するのは非常に難しいと感じています．
AdCを主催してきた身として，初学者の参入を阻みたいわけではないんですよね．
雑に「シャバい記事の投稿は禁止」とか書くとそうした層の参入障壁にしかならないと思います．
「拙いなりに試行錯誤の跡が見える記事」と「AIポン出しクソ記事」を上手く線引くための適切な界面が見つけられず，その代替として手っ取り早くクソ記事を締め出せるのが「AI禁止」なのではないでしょうか．false positiveが多すぎるっピ！というのはまぁそうなんですが…
まぁこれは明確に締め出したい側が負うべき負担だとも思うので，C++ AdC2027までになんとか言語化したいな，あるいは誰かの言語化に乗っかりたいなと思っています．

まぁそんなこんなで，レギュレーションについて1年中悩んで，「もうそろ許してもいいだろうか…？」と暫定的な結論が出たところで見に行ったら今年は別の主催が名乗りを上げていたので，C++ AdC2026は主催をやっていません．
結果的には何かしらのレギュが必要であることがはっきりしてしまいましたが…

## Day7 『[C++ 合成関数と逆関数; 艦これのダメージ検証における利用](https://qiita.com/kc-hedgehog/items/f55dd014b49c9467ddae)』

7日目，簡易な数値計算に対してoperator overloadによるEDSLを導入することで式の構築が容易になって便利～の話．
実装について， `composable` の `operator|` は以下のように任意の型を `std::tuple` に落とす `decompose` を定義しておくことで組み合わせ爆発を抑えることができます．
非decomposableな( `composed_function` でない)型同士の場合，一度 `std::tuple<T>` を構築してから `std::tuple_cat` する部分を潰すことができないコンパイラ^[たぶん多くのコンパイラはこれを潰せない気がする．雑魚め…]だとちょっとだけオーバーヘッドが乗りますが…:

```cpp
template <typename T>
    requires is_composed_function_v<std::remove_cvref_t<T>>
constexpr const auto& decompose(T&& t){ return std::forward<T>(t).decompose(); }

template <typename T>
constexpr auto decompose(T&& t){ return std::make_tuple(std::forward<T>(t)); }

/// @brief operator|による関数の合成を提供する. CRTP.
template <typename F>
    requires std::is_class_v<F> and std::same_as<F, std::remove_cv_t<F>>
class composable {
    template <typename G>
    friend constexpr auto operator|(const G& g, const F& f) {
        return composed_function{std::tuple_cat(decompose(g), decompose(f))};
    }
};
```

さて，では宿題を解いてみましょう．求めたい `g` は `f2` と `f3` の間にあるので， `f` と `inverse` の戻り値を書き換えます:

```cpp
        const auto f  = f1 | f2 | g | f3;
```

```cpp
        const auto& [_, r3, r_, r2, r1] = inverse(x, y_min, y_sup, f);
```

すると `g : a=[1.315, 1.324), b=[27.560, 28.329)` を得るので，試しに `const auto g  = liner{1.32};` を与えると `f(x) = 180.04704` を得ます．
これは `y_min` と `y_sup` の間に収まるので，問題なさそうです．
簡単に求まりましたね．

> はーやくこいこい `std::interval`

`std::interval` は[N2137](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2137.pdf)で提案された区間演算ライブラリです．
C++0xに向けて提案されましたが，TR2送りになった後，TR(technical report)自体が廃止されて今に至ります．
TR解体後もfilesystemやらlibrary fundamentalsやらnetworkingやらはTS(technical specification)として生まれ変わって標準入りしたり議論が続いているのに対して，intervalについてはTS自体生まれていません．
現在は区間演算ライブラリの実装にあたって必要な浮動小数点数丸めモードを上手く扱える方法についての議論が活発化し，今のところは[P4231R0](https://github.com/cplusplus/papers/issues/2790)が最新のはず．
そういうわけで，区間演算ライブラリの標準化はまだまだ道のりが遠そうです．
当座は[kv](https://verifiedby.me/kv/)あたりを使うと良さそう．

## Day8 『[C++の例外の使い方を少しだけ深く理解する](https://168iroha.net/blog/article/202512080000/)』

8日目，C++の例外についての深堀り．
続き物の記事であり，『[例外処理の気持ちを理解する](https://168iroha.net/blog/article/202506211146/)』ではItanium C++ ABIにおける例外処理のうちよく使う経路の実装を大雑把に抜き出してその振舞いを追いかけることでざっくりと例外処理の低レイヤーな振舞いについて理解しようという記事で，この記事の範疇ではあくまでItanium C++ ABIの言語非依存なstack unwindingの仕組みに関する解説が主でした．
本稿ではそれを踏まえて実際にC++ではどのようなコードがどのような例外処理へとコンパイルされていくのかを追いかけています．
両記事を読むことで，やや天下り的ではあるものの^[C++の規格がそのようになっているから実装がこうなっているのであって，実装から規格の在り様を見ても制約部分についての理解の助けには必ずしもならないのでは，の立場も考えられる．尤も，Itanium C++ ABI以前からsetjmp/longjmp式の例外処理などは存在したわけで，多くの実装知見を経て現実的に処理系に過剰な負担のかかるコードは書けないように規定されたということを考えると現行の実装から規格を読み解く助けとしても問題はないように思う．]C++における例外の規定がどのような現実を見据えて設計されたか(例えば何故stack unwinding中に追加で例外を吐くことができないのか)を窺い知ることができるでしょう．
また，本記事のみに関して見ても，catch節内で捕捉した例外オブジェクト `e` を `throw e;` でthrowするとはどういうことなのか( `throw` 節のコピー初期化について)やコンストラクタにおけるfunction-try-block，自己再帰ラムダを用いた `std::nested_exception` の取り回しなど，C++例外周りの突っ込んだ話題に富んでいて，読み応えがあります．
余談のEmscriptenにおける例外処理の話もおそらく2026年のAdC記事『[小手先のWebAssemblyの最適化まとめ](https://168iroha.net/blog/article/202612130000/)』で言及されているマークアップエンジンの実装に繋がっているものと思われます．

個人的にはC++23以降は　`std::expected` を使いまくりたいのですが，どうしても手触り的にはerror propagation operatorが無いと厳しいよねという気持ちもあり…(一生言ってる)

ちなみに，GNU Compiler Collection内の他言語処理系はもちろんのことDMDとかCrystalとかC++以外の言語処理系でも結構Itanium C++ ABIのゼロコスト例外処理が使われているらしく，C++のみの視点から見るとほんとに要るんか？って感じのpersonality関数の抽象化は実際有用らしいです．

## Day9 『[C++26リフレクションでつくる tuple と variant](https://zenn.dev/yaito3014/articles/reflection-tuple-variant)』

9日目，静的リフレクションを使えばtupleもvariantも簡単に作れちまうんだ！の話．

むかーしむかし^[2012年くらい]，あるところにC++闇の軍団^[2014年くらいまでよく見かけた，インターネットでマサカリを投げあって暮らしていたC++erのこと]と呼ばれる人々がいました．
中３女子^[constexpr界隈と縄文土器界隈に未だ名を残す巨匠ボレロ村上(村上原野)のこと．故人．]を筆頭とする軍団の一部はコンパイル時処理で扱える要素数を増やすべく，日夜パラメータパック操作に対するコンパイル時再帰深度のオーダーレベル改善に勤しんでいました^[C++11まではconstexprな処理でループを書くには再帰呼び出しをするしかなかった．しかし一般にコンパイラはコンパイル時の再帰深度に対して制限が設けられており，規格上は1024回くらいが推奨されていたので，1万要素くらいのデータをコンパイル時に取り回そうとした際にconstexpr関数やtemplateメタ関数が線形実装だとコンパイルに失敗する問題があった]．
うんとこしょ，どっこいしょ．中3女子はindex_range^[C++14で言うところの `std::make_index_sequence` ]の[対数オーダー実装を与えました](https://boleros.hateblo.jp/entry/20120406/1333682532)^[ちなみにこれで用いられてるのが倍分再帰です．]．
うんとこしょ，どっこいしょ．fimbul11は[構築時対数オーダー，アクセス定数オーダーのtupleを実装しました](https://fimbul.hateblo.jp/entry/2014/05/25/014112)．
こうして，再帰深度の憂いがあんまりない世界が生まれたとさ^[ちなみにこの裏でアクセス対数オーダーのtupleを作ろうとした結果係数が爆発してコンパイル時間が終わっていたのが私]．

10年の月日が流れて，まさかあらゆるを定数オーダーで処理できる日が来るとは…感慨深いものです．
というかvariantの実装がすごい．それはそうではあるものの．
パラメータパックの取り回しについても年々改善が続いていてびっくりします(気づけば `operator[]` で添字アクセスできるようになってて宇宙猫)．
また上述の通り `make_index_sequence` は14年ほど対数オーダーが最高率でしたが，こちらも静的リフレクション以後はリフレクションで生成してしまえばよいので再帰深度は定数に落ちます．もうなんでもありや:

```cpp
template <std::size_t N>
using make_index_sequence = [:
    std::meta::substitute(
        ^^std::index_sequence,
        std::views::iota(0uz, N) |
            std::views::transform(std::meta::reflect_constant<std::size_t>)
            | std::ranges::to<std::vector>())
:];
```

そんな時代にも関わらず，標準ライブラリ実装は未だにtupleが線形オーダーだったりします．やる気あんのか？

## Day10 『[コンパイラ様のご機嫌を取りたかった2025冬](https://zenn.dev/yuk__to/articles/5c397cceed4d5b)』

10日目，なんか最適化パスと相性の悪い実用コードがあるせいでコンパイラのバージョンを上げると性能が劣化する話．
AIを生成する話はレギュレーション上認めてるって言っただろ！！！！！

現代のCPUって結局μop走ってるからISA上の命令数が減っても速くなるかはまた別みたいなとこがあったり、CPUや実行するバイナリ毎に各演算器に対する命令充填率が変わってくるので適切な最適化って何よみたいな話もあり，難しいですね…
また，CPU毎に実装を分けるのも検証環境を大量に持ってないと実測できないし保守も大変なのでしんどい問題もあります．
卑近な例では[qoixx](https://github.com/wx257osn2/qoixx)だともう少し穏当に「大体そのISAのCPU上でまずまず速いコード」みたいな状態にしてある(同じISAではCPU毎に複数実装生やすとこまではやってない)んですが、実際に分岐予測機の強いCPUと弱いCPUで速度差がつく^[現行コードより速いIntel向け実装が可能だが、それをやるとZenで遅くなる]のでどういった実装を選択するかは悩みどころだったりします．

ところで，近年論よりRUNを雑にぶん回すことがものすごく容易になってきており，物量で品質を担保できる時代が近づいてきているため廃業の危機～という気持ちになっています．きびしい

## Day11 『[C++のテンプレートパラメーター制限](https://qiita.com/K10K10/items/3710f40c74e283ebae1b)』

11日目，コンセプトについて．
コメ欄でyohhoy先生の補足があるのでそちらもちゃんと読みましょう．

ちなみに `requires(T x)` とした場合、 `T` はcopy constructibleであることを表明していることに注意(こういう場合は `T& x` などとしておくとそのような表明を避けられます)

## Day12 『[vcpkg でライブラリを楽に導入しよう](https://qiita.com/norisio/items/7589fec20a4a70e624bf)』

12日目，vcpkgでOpenCVを使ってみた話．
私も[2023年のAdC感想文でvcpkgを触りました](https://zenn.dev/wx257osn2/articles/read_cxx_adc_2023_all#day1-%E3%80%8Cc%2B%2B%E3%81%AE%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%81%AB%E9%96%A2%E3%81%97%E3%81%A6%E3%80%8D)．

> ライブラリのビルドが直列で大変時間がかかるので、並列化されることを望みます

これ過ぎてコレステロールになった．
というか[まだ解決してない](https://github.com/microsoft/vcpkg/discussions/19129)のか…正直これだけでもかなり使い勝手が悪く，しんどいのでなんとかしてほしい…
一応 `--only-downloads` で先にダウンロードだけ済ませておくとダウンロード1→ビルド1→ダウンロード2→ビルド2…という最悪の振舞いからダウンロード1→ダウンロード2…→ビルド1→ビルド2…になり，また各々のビルドはどうせフルコア使い潰すと考えると比較的マシになりそうな気はします^[ダウンロードが断続的に挟まると「ダウンロード失敗で中止」を引くタイミングが広がるので，そういう不安定要素は先に解決しておけるとうれしいみたいな話もある]．リンクのタイミングは暇してるコアも複数いそうですけど，どうせそこで複数プロセス走ってもメモリが足りなくて死にそうですしね…

> Linux の場合はすべての依存ライブラリたちが vcpkg によって満たされるわけではなく、
> 途中ビルドエラーが起きて 「 bison を入れてね」 「 autoconf も入れて」 などと次々言われることがありました。

これは逆に言えば「一般にLinuxに含まれているコンポーネントについてはOS側のツールチェーンを使える」という話でもあって、Windowsではどうせ入っていないだろうからとmsys2毎構築し直すというだいぶトンデモな作りになっているので一長一短という感じです．
上述の通りビルドが直列で終わってるのに，そこにツールチェーンのビルドまで入れられたらたまったものではないですからね…いやWindowsではそのようになっているのですが…
まぁ現代のLinuxでどこまでを「一般的なシステムに含まれているツールチェーン」と見做せるのかという話はまた別にあるので難しいところではあります．
autotoolsとか入ってない環境も珍しくないと言われたらそれはそうですからね…

## Day13 『[(C++23) flat_map: シンプルだが効率的なコンテナ](https://qiita.com/hon_no_mushi/items/ab9b534cac1c729f7b81)』

13日目，flat_mapの話．
flat_mapについては[2021年の8日目](https://flast.hateblo.jp/entry/2021/12/08/000000)とかでも紹介されていましたね．

記事内では挿入に関するパフォーマンス計測が行われていますが，そもそもflat_mapが強みを発揮するのは低容量^[極端な話キャッシュに収まる量の要素数までがベスト]かつシーケンシャルな走査処理なのであって，10万要素のランダムな挿入をしたいなら選択すべきコンテナではないという話を裏付ける結果となっていますね．
また， `std::flat_map` くんは結局コンテナではなくコンテナアダプタ(要は `std::stack` とか `std::queue` とかと同じ建付け)としての実装になっていることに注意だ．

## Day14 『[C++良すぎる　特にtry文](https://qiita.com/Raclamusi/items/5634c03f1fb07f4d0b54)』

14日目，tryブロックは必ずしも文ではない話．
8日目の記事でも言及した通りfunction-try-blockというのがあり，あります．

実をいうと私は普通の関数では可能ならfunction-try-blockを使います．ネストが浅くなってうれしいため．
一方で2025年の夏くらいまでコンストラクタのfunction-try-blockのこと知らなかったので，まだまだ無知だなとなりましたね．
まぁ知ったものの，コンストラクタのfunction-try-block，見た目がちょっと…というのはさておき，別に例外を握りつぶせるわけでもないので，やれることとしてはなんかログ吐くなどするか別の例外として吐き直すかくらいのもので，使うか…？という気持ちに．

## Day15 『[Visual Studio 2026 18.0 の C++ 新機能を試す](https://zenn.dev/reputeless/articles/cpp-vs2026-1950)』

15日目，VS2026付属MSVCの最新C++準拠状況を確認する記事．
6日目で私も述べてますが，当時VS2026リリース直後ですからね．ホットトピックでした．

手元で開発しているC++23ライブラリがあるのですが，そこではP0849のサポートで型名を明記しなくて済むようになったのが楽でしたかね．
他にもMSVC向けに様々なworkaroundを入れているのでさっさと対応を進めてほしいものです．
まだまだ道半ばという感じですが，それでも徐々にC++コンパイラへの道を歩んでいるのを見ると，まぁ…[あれは必要な犠牲だったのかな](https://zenn.dev/wx257osn2/articles/rip_cxx_amp-ksaudhawigubweinfwklaeiuhfawelifh)…いややっぱゆるせんな

## Day16 『[std::hive とは](https://qiita.com/shibainuudon/items/89e3058bded69aec41cc)』

16日目， `std::hive` の紹介．
`std::hive` は，なんかこう… `std::list<std::array<T, 処理系依存のいい感じの小さいサイズ>>` みたいなデータ構造です．
イテレーションはしたい，要素の追加と削除もしたい，イテレータは安定であって欲しい，程々に速いと嬉しい，みたいなわがままに応えてくれます．

> 要素の順番は実装依存

は？？？？？？？？？？？？？？？？？？？？？？？

知らなかったのですが， `emplace` や `insert` には挿入位置を渡すことはできず，また `hint_emplace` の `hint` 引数を埋めても無視されるらしい．そ，そんにゃぁ…
所定位置への挿入，必要だろ！！！！！！！！
「イテレーションはしたいけど順序は不定でいいです」なんてことそんなにあるか…？いやもちろん全要素に処理をできればなんでもいい，高速な要素削除が欲しいみたいなことは無いことは無いんですが，違う違うそうじゃそうじゃないになってしまった．

というわけで， `std::hive` くんが想像してたものと違い，個人的ユースケースには使えなさそう．かなしい

## Day17 『[std::hiveを実装する](https://qiita.com/shibainuudon/items/2fbc6c3d8cf9c20034f2)』

続いて17日目， `std::hive` を実装して知見を得る記事．

> イテレータのインクリメント/デクリメントは定数時間でなければならない

厳密には償却定数時間かと思いますが，これは[イテレータ要件で規定されてる](https://timsong-cpp.github.io/cppwp/n5050/iterator.requirements#general-14)やつですね．
まぁこれはiteratorは常に守らなければならないのでそういうものだと思います．

> 要素の挿入にかかる時間は定数時間でなければならない

これは割と面倒というか，後述の `index` のことを考えてかつ挿入位置を選べるようにしたい，みたいなことを言い出すとおそらく定数時間での挿入ができなさそうな気がしています．
`index` さえいないならunrolled linked listにデータを置いて走査用のデータ順を別途管理してやることでむりくり定数時間に落とせそうなのですが…

> `std::hive` のイテレータは大小比較( `operator<` , `operator<=>` )ができるようになっています。同じブロックを指しているイテレータ同士なら問題ないのですが、違うブロックを指しているイテレータ同士だと、単純にポインタを大小比較してしまうと未規定の結果となってしまいます。それを避けるために、ブロックに `index` メンバ変数が必要となります。

これはメチャクチャ規格解釈バトルという感じなんですが，[`three_way_compatible` の要求は _Cpp17BidirectionalIterator_ 要件とは別に求められている](https://timsong-cpp.github.io/cppwp/n5050/hive#overview-7)ため，上述のイテレータ要件側で規定されている「演算子は償却定数時間」の対象ではない，と主張できなくもないです．
この場合，iterator同士を双方向に進めていって衝突するか端に到着するかで判定する $O(N)$ 実装を与えることができます．
[libstdc++ではそのような実装方針となっていました](https://gcc.gnu.org/pipermail/libstdc++/2026-December/068508.html)．
この場合， `index` メンバは必ずしも必要ではなくなります．
まぁ，一般にiteratorの演算子が定数時間であろうという期待はあると思うのでだいぶ屁理屈気味な気はするのですが…

---

まぁなんか目一杯考えると私の欲しいデータ構造(挿入位置を指定できる `std::hive` っぽいやつ)も作れないこともなさそうな気がしてきたので(ほんとか？)，これはそのうち作って試したいですね．2027年の宿題とします(無限先延ばし編)

## Day18 『[AngelScript を C++ プロジェクトに組み込む](https://zenn.dev/sashi0034/articles/bf06646e0d88ac)』

18日目，静的型付きなスクリプト言語AngelScriptに関する記事．
この手のだとLuaに近いけどもう少しAngel寄りな言語として[Squirrel](http://squirrel-lang.org/)がありますね．
Squirrelは `std::int64_t` 相当と `float` 相当(C++側で `double` 相当に切り替え可)で別のprimitive型を持ち，0-originだけど，動的型付けな言語です．
Valveのゲーム作品(というかSourceエンジン)で採用実績があります．
AngelScriptはそこからさらにC++に寄せた感じに見えます．
ちなみにどちらも開発が始まりだしたのは2003年頃のようで，普通に切磋琢磨というか採用者の好みが出るタイプのプロダクト同士だったみたいですね．

記事内ではasbind20というバインディングライブラリも紹介されています．
2003年から作られてるのに最終stableリリースが去年だったり，まだまだ開発も盛んみたいです．
また， `auto` によるtype deductionに対応しているようなので静的型付き言語ではありますが割と苦しみから逃れやすそうなのも良いですね．

素朴なゲームしか作ったことがないので割とこの手のスクリプトエンジンを使った機会に乏しい(全部C++で書いてしまいがちだった)のですが，レベルデザインとかパラメータ調整みたいな細かい作業をするときはなんやかんやあったほうが便利なんですよね…

---

> 静的型付けのメリットはもはや周知の事実だと思うので、以下に生成AIによる文章を掲載しておきます。

生成AIによるものであることを明示してちょっと記載してくれているのメチャクチャ良い．こういう使い方なら歓迎なんですけどね…

> 「ドラゴンクエストX」におけるオウムガイのサイズ誤判定バグが有名ではないでしょうか

こんなのあったのか…やっぱ浮動小数点数はこわいですね

## Day19 『[LLVMとLLDをwasmで組み込んで、LLVM系コンパイラの全ビルドから実行までをブラウザ上で完結させよう](https://qiita.com/kizul_v2/items/acc6d8ab7982e9d88704)』

19日目，Webで動く自作コンパイラを作ってみよう！の話．
いやまぁできると言われればたしかに！となるが，大抵この手の話はインタプリタをwasm形式で吐き出して動かす話が殆どで，バックエンドをwasmにした自作コンパイラをwasmで出力しておいて生成したwasmをさらに読み込んで実行する話は初めて見たかも．
割と夢が広がるというか，もちろん配信サイズや実行時間について気にはなりますが，compiler explorer地味たことをGitHub Pagesのような静的コンテンツを配信できる程度のサーバーで実現可能という話なので，中々面白いです．
今後なんかライブラリとか作ったらこの形式でplayground作るのもありかも^[もちろん特定のISAとかOSに依存するタイプのそれは厳しいですが…最近そんなのばっか作ってるな…]．

## Day20 『[結局std::simdってどうなのさ](https://zenn.dev/wx257osn2/articles/std_simd_bcap8fnapwe987)』

20日目，私です！
今年の春には無事GCC16がリリースされたので，現在では私が改造した参考実装を使わなくてもlibstdc++で `std::simd` ができます:

```cpp
void saxpy_std_simd0(float a, const float* x, const float* y, float* z, std::size_t n){
  std::size_t i;
  for (i = 0; i + std::simd::vec<float>::size() <= n; i += std::simd::vec<float>::size()) {
    const std::simd::vec<float> xs = std::simd::partial_load(x + i, std::simd::vec<float>::size());
    const std::simd::vec<float> ys = std::simd::partial_load(y + i, std::simd::vec<float>::size());
    const std::simd::vec<float> zs = std::simd::fma(a, xs, ys);
    std::simd::partial_store(zs, z + i, std::simd::vec<float>::size());
  }
  if (i < n) {
    const auto remainings = n - i;
    const std::simd::vec<float> xs = std::simd::partial_load(x + i, remainings);
    const std::simd::vec<float> ys = std::simd::partial_load(y + i, remainings);
    const std::simd::vec<float> zs = std::simd::fma(a, xs, ys);
    std::simd::partial_store(zs, z + i, remainings);
  }
}
```

```
<source>: In function 'void saxpy_std_simd2(float, const float*, const float*, float*, std::size_t)':
<source>:9:49: error: 'fma' is not a member of 'std::simd'
    9 |     const std::simd::vec<float> zs = std::simd::fma(a, xs, ys);
      |                                                 ^~~
<source>:9:49: note: suggested alternatives:
In file included from /usr/include/features.h:502,
                 from /cefs/17/17a2c76db590a13a8a92c74c_consolidated/compilers_c++_x86_gcc_16.2.0/include/c++/16.2.0/x86_64-linux-gnu/bits/os_defines.h:39,
                 from /cefs/17/17a2c76db590a13a8a92c74c_consolidated/compilers_c++_x86_gcc_16.2.0/include/c++/16.2.0/x86_64-linux-gnu/bits/c++config.h:733,
                 from /cefs/17/17a2c76db590a13a8a92c74c_consolidated/compilers_c++_x86_gcc_16.2.0/include/c++/16.2.0/bits/requires_hosted.h:31,
                 from /cefs/17/17a2c76db590a13a8a92c74c_consolidated/compilers_c++_x86_gcc_16.2.0/include/c++/16.2.0/cmath:46,
                 from <source>:1:
/usr/include/x86_64-linux-gnu/bits/mathcalls.h:340:1: note:   'fma'
  340 | __MATHCALL (fma,, (_Mdouble_ __x, _Mdouble_ __y, _Mdouble_ __z));
      | ^~~~~~~~~~
/cefs/17/17a2c76db590a13a8a92c74c_consolidated/compilers_c++_x86_gcc_16.2.0/include/c++/16.2.0/cmath:3755:5: note:   'std::fma'
 3755 |     fma(_Tp __x, _Up __y, _Vp __z)
      |     ^~~
Compiler returned: 1
```

[`std::simd::fma` が動かねーじゃねーか！](https://godbolt.org/z/hhcoPE7KE)
というわけでまだまだ実装品質はイマイチみたいです．まぁどうせ `std::simd::fma` 呼んでもまともに振る舞わなかったしいいっちゃいいんですが…(ほんとか？)
(ちなみに `std::simd::vec` はある程度ちゃんと動きそうなのでまぁそこは良かった)

## Day21 『[静的リフレクションでニコニコしよう^^](https://qiita.com/tyanmahou/items/2f80f3315dd500e87ee5)』

21日目，静的リフレクションの紹介．
GCC16なら `-freflection` ，trunkなら何も無くても動きます．
一方Clangくんは中々実装されないのであった…^[鋭意開発中という感じみたいですが，[こんな感じ](https://github.com/llvm/llvm-project/issues?q=state%3Aopen+label%3A%22reflection%22+label%3Ac%2B%2B26)なのでまぁ先はまだまだ長そうですね…]

静的リフレクションを使うことで，名前空間を依存名として取り回すことができます．
つまり，two phase lookupの2nd phaseに飛ばせるわけです．
これを使えば[2020年9日目](https://zenn.dev/wx257osn2/articles/42df3e03b9c343eb4a4d)の3について別解が書けそうです:

```cpp
template<auto X, auto Name>
consteval bool has_func_template(){
  constexpr auto ctx = std::meta::access_context::current();
  template for(constexpr auto member : std::define_static_array(std::meta::members_of(X, ctx))){
    if(
        std::meta::has_identifier(member) &&
        std::meta::identifier_of(member) == Name &&
        std::meta::is_function_template(member))
      return true;
  }
  return false;
}

template<
  typename... Args,
  auto T = ^^super_awesome_library_that_has_breaking_changes_frequently::awesome_type,
  auto N = ^^super_awesome_library_that_has_breaking_changes_frequently
>
static constexpr int c(Args&&... args){
  constexpr auto c = std::define_static_string("c");
  if constexpr(has_func_template<T, c>()){
    return [:T:]::c(std::forward<Args>(args)...);
  }
  else if constexpr(has_func_template<N, c>()){
    return [:N:]::c(std::forward<Args>(args)...);
  }
  else
    throw std::logic_error("no c");
}
```

もうなんでもありや．

## Day22 『[［C++］C++26 Contracts](https://onihusube.hatenablog.com/entry/2025/12/25/093454)』

22日目，contractsの話．
まさか当時はcontractsであんなに大揉めするとは思いませんでしたね…
長年の悲願なので無事入ってよかったです．

感想文書くの1年間もサボってたため今となっては記事の内容と最新のDISにちょこちょこ差異が出てきてしまっているので，現時点との差分とか読んでて思った感想とかを以下にまとめます:

> ```cpp
> template<typename T>
> struct S {
>   T t;
>
>   int f1(int x) pre(x == 0) post(r: x != 0) // ok
>   {
>     ...
>   }
>
>   auto f2() const & noexcept [[attribute]] -> T requires std::integral<T> pre(t != 0) post(r: r < T(0));  // ok
>
>   int f3(this S& self) pre(self.t == 0) post(r: r < 0); // ok
> };
> ```

たぶん `f1` は引数に `const` か `&` が必要そう？(後述のように事後条件から引数を参照する場合は `const` にするか参照にする必要があるので)

> 結果名の式としての値カテゴリ（`decltype(r)`）は `const` 左辺値（`const T&` 、 `T` は戻り値型）となります。

[P3071R1](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p3071r1.html)のDiscussionや[P2900R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2900r3.pdf)以降の"Implicit `const`-ness"の節に記載の通り， `decltype(x)` は `T` ， `decltype((x))` が `const T&` のようです．

> 事後条件から関数引数を使用することは良くありそうですが、その場合に使用する引数は参照であるか、そうでないなら `const` 宣言されていなければなりません

これまでは宣言と定義が別の場合，(定義では `const` を書いたとしても)値渡しの引数には `const` を付けないようにしていたのですが^[マングリング上あっても無くても影響が無いこと，ユーザーから見て値渡しの引数が関数内で書き換えられるか否かはどうでもいい(syntactic noiseになりうる)こと，辺りが理由]，これからはそうも行かなくなりそうです．

> 関数引数は暗黙ムーブの対象であるため、事後条件でそのような関数引数を使用すると意図通りに動作しなくなります。

(◞‸◟) 事後条件チェックのために暗黙ムーブを阻害しないといけないのなんかこう…そうじゃないだろ！になるな

> ```cpp
> // 同じ翻訳単位内にあっても
> void f() pre([]{ return true; }()); // ok、最初の宣言
> void f() pre([]{ return true; }()); // ng、最初の宣言の契約アサーションと同一ではない
> void f();                           // ng、最初の宣言の契約アサーションと同一ではない
> ```

3行目はOKのはず？(「後の宣言で事前条件と事後条件アサーションが指定されていない場合、暗黙的に最初の宣言の事前条件と事後条件アサーションと同一のものが指定されているものとして扱われ」るはずなので)

> ```cpp
> void f1(int n);
> void f1(const int n); // ok、f1()の再宣言
>
> void f1(const int n) post(r: r == n);
> void f1(int n);   // ng、事後条件で使用している引数が（非参照）非const
> ```

下2つの戻り値型は `int` とかにしといたほうが良さそう(`void` 関数なのに `r` を束縛しているのがおかしいはず)

> このような複数回の評価が起こる場合の分かりやすく合理的な例は、事前条件/事後条件を持つ関数が共有ライブラリで定義されている場合です

calling conventionのレジスタ退避担当に応じてcaller/calleeどっちが対応するとかABIレベルで決まってくれると綺麗で良さそうみたいな素朴な気持ちがあります しらんけど

> コルーチンではコルーチンステートの初期化時にその関数引数をすべて、値の場合は `const` 修飾を無視して、コルーチンステート内にムーブして格納します。このため、事後条件から関数引数を参照することが安全ではなく、禁止されます。

上記の理由から，関数引数が値渡しでない場合，事後条件から参照することは問題なく可能っぽい．[規格上禁止されてるのは非参照引数のみ](https://timsong-cpp.github.io/cppwp/n5050/dcl.fct.def.coroutine#6)に見える


> `contract_assert()` にはこれらのような制限がなく（引数の使用もコルーチンステート内の物を参照するので無問題）、コルーチン内部で使用できコルーチンの制御フローの一部としてアサーションを行うことができる

こうなってくると(特に事前条件について) `contract_assert` で書いた方が実は便利だったりするか…？

> `std::observable()`

`std::observable_checkpoint()` くんに改名したらしい

> 堅牢化モードにおける評価セマンティクスは _enforce/quick enforce_ のどちらかが使用され、非堅牢化モードでは _ignore_ セマンティクスが使用されます（ _observe_ セマンティクスは使用されません）

重箱の隅をつつくと，規格を読む限り非堅牢可モードの実装については[違反したらUBくらいしか言ってない](https://timsong-cpp.github.io/cppwp/n5050/structure.specifications#3.5.2)ので， _ignore_ が使われる保証は必ずしも無さそう(まぁ実態は _ignore_ セマンティクスな気はしますが…UBの一環として$\overset{\scriptsize \text{プロセス}}{\small \text{鼻}}$から$\overset{\scriptsize \text{\textit{observe}セマンティクスに沿った回復処理}}{\small \text{悪魔}}$が出てくる可能性も否定できない)．

> 契約アサーションへのラベル指定機能（P3400R1 Specifying Contract Assertion Properties with Labels）などの機能拡張も検討中です

これは揉めた結果部分的に(`std::contracts::controls::enforced` のみ)入りましたね．

## Day23 『[【C++】オブザーバーパターンでイベント駆動設計を!](https://qiita.com/tsukino_/items/d8950855b7d5278c3efb)』

23日目，オブザーバーパターンの話．
現代C++だとこの手の処理は仮想関数ではなく `std::variant` を使うか，あるいは `std::function` にコールバックを登録してどうこう，というのが一般的になってきた印象があります．
C++で所謂クラスベースのOOPをやるのはかなり"お作法"を守る必要がありますし，性能的にも仮想関数呼び出しは振るわない印象です．
また `std::function` なら極端な話同一の型でオブジェクト毎に処理をガラッと変えるようなこともしやすいですしね(やりたいかは場合によりけりですが)．
というわけで，実用上は記事末尾に記載のEventBusの方がおすすめかなという気がします．

## Day24 『[C++20のコルーチンを理解したい](https://qiita.com/tomolatoon/items/eb55f2d534d4869bb63e)』

24日目，C++20コルーチンの話．
コルーチンは労働で(C++20縛りだったので) `std::generator` 相当を自前実装したのと，[2023年20日目](https://zenn.dev/wx257osn2/articles/try_to_make_a_try-saiudhleghbaowlb)でerror propagation operatorっぽい `co_await` を書いたくらいでしょうか．
まぁ一応 `co_yield` するやつと `co_await` するやつは書いたことあるということで，コルーチンチョットワカル．
嘘，なんかコンパイラの挙動が不安定で「なんでこれでSEGVするねん」となるのですが，コンパイラが悪いのか未定義動作踏んでるのかいまいち判然としません．俺たちは雰囲気でコルーチンをやっている．

また，コルーチンと言えばstackful coroutineとstackless coroutineがあって，前者はコンパイラの頑張りによってコルーチン使ってないのと遜色ないパフォーマンスが出せる！みたいなことを主張して採用されたのは有名な話ですが，ちょっと複雑になると処理系が全然最適化してくれない問題があります．
この辺は[yohhoy先生が](https://x.com/yohhoy/status/2128724016097845580) [詳しい](https://gist.github.com/yohhoy/a81abae61a7ee617351fb62bad0a4931)．

そういえばclangのコルーチン実装にバグがあったのを思い出しました．年が明けたらPR出さなきゃ…

## Day25 『何か書く』 → 本稿

25日目は無かったので当記事で代替としました(近場に置いておいたほうが何かと便利なので)．

hr_sao先生の次回作にご期待ください．

## 最後に

ということで全25日分の記事の感想でした．
参加者の皆様，ご参加いただきありがとうございました！ & 大変おまたせしました…
