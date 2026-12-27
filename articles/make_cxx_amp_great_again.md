---
title: "13年前の規格で遊ぼう ～C++でGPGPU！～"
emoji: "🪟"
type: "tech"
topics: ["cpp"]
published: true
---

:::message
この記事は[C++ Advent Calendar 2026](https://qiita.com/advent-calendar/2026/cxx)の20日目の記事です(大遅刻)．
19日目はkizulさんがitanium cxx abiについて書く予定らしい．
:::

ここ　~~1週間~~ 2週間^[遅刻したツケ]で急激に冷え込んできましたが皆様如何お過ごしでしょうか．
私は骨董品GPUをぶん回して暖を取っています．
さて，皆様もご家庭に1つくらいはGPUがあると思いますが^[どうせスマホくらい持ってるだろ]，みなさんGPUには何を計算させているでしょうか．
現代のGPUはその上でLLMが動くそうです．とても汎用的ですね．しかも暖も取れます．流石General Processing Units．

本稿では，13年前の規格を用いてC++でGraphical Purpose computing on General Processing Units，GPGPUをやっていきます．

# 単一ソースなC++コードで書いた計算をGPUで動かしたい！

- ホスト-デバイスのコードを同じところに書きつつ
- データ構造やアルゴリズムには `template` が使えて
- なんなら描画系との協調動作もしつつ
- GPUベンダーには依存しない

ヘテロジニアスなコードが，書きた～～～い！！！！！！

前回までのあらすじ！
[11年くらい前から似たようなことをやっていた](https://qiita.com/wx257osn2/items/6ad749f194db12c98467)^[他に非公開のコードとして，2019年頃にC++ AMPを用いて高速にPCを自動操作するプロジェクトの開発をしていました．もちろんプロジェクトごと頓挫しています]ら，[使ってたAPIがコンパイラから消されちゃった！](https://zenn.dev/wx257osn2/articles/rip_cxx_amp-ksaudhawigubweinfwklaeiuhfawelifh)^[去年リリースされたVS2026で[本当に削除されてしまった](https://learn.microsoft.com/en-us/cpp/overview/what-s-new-for-msvc?view=msvc-180#removed-features-1)．かなしいね][DPC++を使っても上手く行かない](https://zenn.dev/wx257osn2/articles/does_dpcxx_dream_of_cxx_amp-oiansdlwiubg)し，私たち^[and You!]これからどうしたらいいの～！？

---

[I(`@wx257osn2`)](https://twitter.com/wx257osn2)です．
[前回](https://zenn.dev/wx257osn2/articles/does_dpcxx_dream_of_cxx_amp-oiansdlwiubg)からもう4年も経ってしまった．その間なんもしてないです．ここ数年はWindowsでのプログラミングもGPUのことも忘れてCPU上でSIMDと戯れていました．まぁWindowsとかいうやつ年々悪くなっていくからな…もう見捨てたほうがいいかもしらん．
それはそれとして，やはりせっかく作ったものが他人の一存で歴史の闇に葬られるというのはなんだか気に食わないですし，昨今寒いですからね．久々にGPUをぶん回して室温を上げていきたいところです．
というわけで，冒頭の胡乱な文章の通り，2026年に[C++ AdC2015 20日目](https://qiita.com/wx257osn2/items/6ad749f194db12c98467)の焼き直しをやります．
本稿は2部構成を取ります．まずは振り返りとして，C++ AMPは何故死ぬに至ったのか改めて考えます．
次に，11年前の記事で作ったC++ AMPアプリケーションであるshampooを動かしていきます．

# MicrosoftはなぜC++ AMPを殺したのか

> 🪟＜きみしにたまへ

そもそも何故C++ AMPは死ぬに至ったのか．
5年前の拙著『[C++ AMPの死について](https://zenn.dev/wx257osn2/articles/rip_cxx_amp-ksaudhawigubweinfwklaeiuhfawelifh)』では，C++ AMPの死の原因を以下のように推測していました．

> [MSVCは近年C++20対応など標準規格準拠に向けたコンパイラへの変更が大量に行われており，その煽りを食っているのが既存の独自拡張の山だ．C++ AMPもその例に漏れず，過去のコンパイラでコンパイルできたコードがコンパイルできない，といったバグはもちろんのこと，そもそもヘッダが過去のMSVCの(規格違反な)仕様を前提として実装されていたためincludeするとビルドエラーになるなど，散々な状態であった．](https://zenn.dev/wx257osn2/articles/rip_cxx_amp-ksaudhawigubweinfwklaeiuhfawelifh#%E8%BF%91%E5%B9%B4%E3%81%AEc%2B%2B-amp%E4%BA%8B%E6%83%85)

> [死因について推測してみると，まぁユーザーが比較的少ない中コンパイラの改変に追従しきれなくなってサポートが限界に来たということなんだろう，たぶん．](https://zenn.dev/wx257osn2/articles/rip_cxx_amp-ksaudhawigubweinfwklaeiuhfawelifh#c%2B%2B-amp%E3%81%AE%E6%AD%BB)

今振り返ってみてもこれが主要因なのは間違いない気がするのですが，改めて考え直すと他にも複数の要因があるように思えてきました．
というわけで，この章では個人の妄想を開陳していきます．
Microsoftの公式見解とかは全く無いので，興味がなければ次章に飛んでください．

## そもそもC++ AMPはどのように実行されるのか

MSVCからC++ AMPが削除された要因を考えるにあたって，C++ AMPがMSVC上でどのように実現されていたのかをある程度知っておく必要があります．
そこでまず，C++ AMPのMSVC実装がどのような仕組みで動いていたのか簡単に思い出してみましょう．

MSVCはC++ AMPコードを受け取ると，まずフロントエンドでオーバーロード解決などを処理します．
次に，バックエンドでAMPのカーネルをHLSLに変換し，[`D3DCompile`](https://learn.microsoft.com/ja-jp/windows/win32/api/d3dcompiler/nf-d3dcompiler-d3dcompile)を呼び出します．
生成されたバイトコードはアプリケーションの `.text` 領域に配置されます．
ホストコードは入力とバイトコードをデバイスに渡して[`ID3D11DeviceContext::Dispatch`](https://learn.microsoft.com/ja-jp/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-dispatch)します．

よくあるオフラインコンパイル型のGPGPU実装という感じですね．

:::details 余談: C++ AMPが `d3dcompiler_47.dll` を要求する理由
ちなみに余談なのですが，C++ AMPのバイナリは `D3DCompile` などを含むDLLである `d3dcompiler_47.dll` を要求します．
ですが，上述の通りMSVCはHLSLの文字列を保持してオンラインコンパイルしているのではなく，バックエンドでバイトコードまで落としています．
にも関わらず実行時にもシェーダーコンパイラを要求するのは何故なのでしょうか？
これはDirectComputeが入出力をどう扱っているのかを考えるとわかります．

DirectComputeではリソースへアクセスする際にビューを通してアクセスするのですが，ビューはその種類ごとにリソースへのアクセス方法に制限があり，読み書きできるビューもあれば読み込みしかできないビューもあります．
読むだけであれば読み込みしかできないビューを通すことで，キャッシュコヒーレンシなどを考える余地が減って性能が稼げそうですね^[まぁ実際に蓋開けてみたらここまで単純な話でもなかったりして大変だったのですが…]．
通常であればどのようなビューを渡して各ビューにどのリソースをバインドするのか，その全てをHLSLやDirect3DのAPIを通して明示的に記述するので，例えばHLSLのオフラインコンパイラである `fxc` でオフラインコンパイルして生成したバイトコードをそのまま `Dispatch` できます．
ですが，C++ AMPでは実行時まで `array_view` の参照先がどのリソースなのかわかりません．
蓋を開けたら2つの `array_view` が同一の `array` を参照してました，みたいなことが起こりうるわけです．
この場合，一方が読み書き可能なビュー，他方が読み込み専用のビューだと後者で読む値についてコヒーレンシが上手く取れなさそうですね．
そういうわけで，実行時にこの辺のリソースのバインドについて調整が必要で，バイトコードを弄るために `d3dcompiler_47.dll` の関数を呼ぶみたいです^[これはD3D11でCSを実行する場合であったとしても，複数ビューが渡される想定だったが実態は同一のビューだった，みたいなシチュエーションでは明示的にAPIを読んでバインドの調整をします．C++ AMP越しだと裏で勝手にやってくれるので依存関係が一件不思議に見えるという話]．

DirectComputeを直に使う場合はバイトコードにビューの種類が埋め込まれているのでエイリアス問題は静的に解決されます(同一のリソースを読み書き可能ビューと読み込み専用ビューからアクセスするカーネルの結果は期待したものにならない，はず．DirectCompute触ったこと殆ど無いのでしらんけど)．
CUDAでも引数に `__restrict__` ^[これはC++ AMPの `restrict(cpu, amp)` 指定子ではなくC言語の `restrict` 修飾子の方です]が付いていなければ安全側に倒して遅くなるし，付いていればエイリアス問題に対して一定の仮定を置いて高速化します( `__restrict__` 付きの引数にエイリアシングしたポインタを渡せば未定義動作です)．これもコンパイル時に静的に解決していますね．
一方C++ AMPではコンパイル時に解決せずに，実行時に部分的に再コンパイル^[レジスタの付替えくらいの感じ]のようなことをしてこれを実現しているのです．
:::

## 歴史から見るC++ AMP

では次に，歴史を振り返ってみましょう．
2012年，MicrosoftはC++ AMPを策定．2年後の2013年末には[C++ AMP v1.2](http://download.microsoft.com/download/2/2/9/22972859-15C2-4D96-97AE-93344241D56C/CppAMPOpenSpecificationV12.pdf)を策定しました^[本稿の表題にある13年前の規格とはこれを指します]．
そして2021年夏に公開されたVS2022 Preview2でdeprecatedが発表されました．
C++ AMP単体のタイムラインはこの10年間であり，C++erとしてMSVCとC++ AMPのみを眺めていると先に述べた通りMSVCの実装側の都合のように思えます．
しかし，先述の通りMSVCのC++ AMP実装はバックエンドがDirectXです．これは当然Windowsというプラットフォームでしか動作しません．
そこで，それらの歴史も合わせて振り返ってみましょう:

|年/月|C++ AMP|MSVC|DirectX|Windows|
|--|--|--|--|--|
|2009/10|||DirectX 11がリリース，Shader Model 4.0・4.1・5.0の登場|Windows 7がリリース|
|2012/2|[C++ AMPの仕様](http://download.microsoft.com/download/4/0/E/40EA02D8-23A7-4BD2-AD3A-0BFFFB640F28/CppAMPLanguageAndProgrammingModel.pdf)が公開^[仕様側にはAugustと書いてあるが，調べる限り[2月開催のMS主催イベントGoingNative 2012に合わせてリリースしたらしい](https://www.infoq.com/jp/news/2012/02/CPP_AMP_Published/)．もしかしたら半年間の間に改定が入った？]||||
|2012/9|MSVCでC++ AMPが正式サポート|VS 2012リリース|||
|2012/10|||DirectX 11.1がリリース|Windows 8がリリース|
|2013/10||VS 2013リリース|DirectX 11.2がリリース|Windows 8.1がリリース|
|2013/12|C++ AMP v1.2が公開||||
|2015/7||VS 2015リリース|DirectX 12がリリース，Shader Model 5.1登場|Windows 10がリリース|
|2017/1|||[DirectXShaderCompiler(DXC)](https://github.com/microsoft/DirectXShaderCompiler)がOSSとして公開，`fxc` の開発が下火に||
|2017/3||VS 2017リリース|||
|2017/4|||Shader Model 6.0登場|Win10 1703リリース|
|2017/10|||Shader Model 6.1登場|Win10 1709リリース|
|2018/4|||Shader Model 6.2登場|Win10 1803リリース|
|2018/10|||Shader Model 6.3登場|Win10 1809リリース|
|2019/4||VS 2019リリース|||
|2019/5|||Shader Model 6.4登場|Win10 1903リリース|
|2020/5|||Shader Model 6.5登場|Win10 2004リリース|
|2021/4|||Shader Model 6.6登場||
|2021/9|VS2022 Preview2にてC++ AMPがdeprecatedに||||
|2021/11||VS 2022リリース|||
|2021/10||||Windows11がリリース|
|2022/7|||Shader Model 6.7登場||
|2023/1||||Windows 8.1 サポート終了|
|2024/3|||Shader Model 6.8登場||
|2025/11|MSVCから正式にC++ AMPが削除|VS 2026リリース|||
|2026/2|||Shader Model 6.9登場||
|2026/12|||Shader Model 6.10登場||

DirectX 11が2009年にリリースされcompute shaderが扱えるようになるも，CPU向けのC++コードとは異なりHLSLを用いて書いたコードをD3D11の作法に則って `Dispatch` しなくてはならなかった当時．
ここのギャップを解消すべくMicrosoftが生み出したのがC++ AMPなわけです．
ですからバックエンドは当然D3D11のcompute shaderです．2012年時点では先進的な実装だったと言えるでしょう．

ところがGPUの進化はグラフィックスAPI側の想定から逸れはじめ，徐々にAPIとハードウェア設計に乖離が見られるようになりました．
2013年にはAMDがMantleを発表．これはデモや実験の色が強いものでしたが，ハードウェアに寄せた設計のローレベルAPIを用いることでD3D11では出せないパフォーマンスが出せることを示しました．また，裏ではAppleが似たような方針のMetalを発表しましたが，これも2014年のことです．
こうしてMicrosoftも2015年に低レベルAPIであるDirectX 12をリリースするに至ります．

ここが転換点だったのだと思います: もしDirectX 12を念頭に置いたC++ AMP v2を公表していた場合，もしかすると今でもC++ AMPは現役だったかもしれません．
しかし，これは難しい話でしょう．そもそも何故低レベルなAPIが生えたのかといえば性能を求めユースケースに応じてチューンしやすくするためです．
実際，DX12や同じく低レベルなAPIであるVulkanを触ったことのある方なら分かると思いますが，性能を出そうとするとユースケースに応じてゴリゴリAPIを叩くしかなく，下手にラップをすれば隠蔽しただけかゆいところに手が届かなくなります．
一方C++ AMPはデータの同期すら自動で行われる程度に高レイヤーなAPIです．
仮に作られてもinteropの部分だけがDX12対応の，絶妙に性能が出せない，なんとも言えないAPIに落ち着いていたかもしれません．

もしかしたらMS社内でDX12対応のC++ AMP v2の構想もあったのかもしれませんが，少なくともリリースはされませんでした．
KhronosがぼちぼちSYCLにやる気があったので，こうしたユースケースはそちらに寄せてしまえば良さそうという考えもあったのかも知れません^[もしそうならMSVCでD3D12バックエンドのSYCLサポートせんかい]．
そうこうしているうちにC++ AMPのバックエンドとして利用していた `fxc` (`d3dcompiler_47.dll`)は次世代シェーダーコンパイラDXCに代替されてしまいます．
ここでMSVCの実装が更改されなかったのは中々痛手だったと思います． `D3DCompile` 周りの機能開発が止まってしまったので，MSVC上のC++ AMPも必然歩みを止めざるを得なくなってしまいました．
その後もWindowsもDirectXもMSVCも進化を続けていきました．
気づけばもうWindows10はセキュリティアップデートしか降ってこなくなり，世の中のWindowsでDX12が扱えないものはサポートされなくなって久しいです．
DX11は今でもサポートされていますが，APIとして動くという話であって実態はD3D12上に構築されています^[これも冷静に考えると大概ようやっとるという気持ちになる]．
MSVCはVC++コンパイラからC++コンパイラになるべくとてつもない変更が入り続けました．
こうして，C++ AMPだけが8年の間何一つ進歩しないままD3D11拡張としてMSVCの実装を妨げるようになっていってしまったのではないか，というのが私の妄想です．

つまり，やはり決定打としてはMSVCの積極的標準準拠などの素早い開発を妨げていたことだとは思うのですが，deprecatedの方向に舵を倒すのを助けた周辺状況として，使っていた実装がメンテナンスモード扱いだったこと，全体的にD3D11バックエンド(のような旧来型のAPI)を念頭に置いた規格であったこと，C++ AMPの思想のまま移行するにはDX12が低レベルすぎた(移行する旨味を出すのが難しかった)こと，あたりが複合的に作用していたのでは，ということがDirectXの歴史を眺めると見えてくるということです．

# 死に体のC++ AMPで書かれたソフトウェアはどのようにこの先生きのこるのか

というわけで，骨董品というか，未来が無いC++ AMPくんなのですが．
『C++ AMPの死について』で述べた通り，[当時MSは移行先についての案内を出す計画](https://zenn.dev/wx257osn2/articles/rip_cxx_amp-ksaudhawigubweinfwklaeiuhfawelifh#fnref-6634-7)でした．
5年経過した現在，なんと[未だに続報はありません](https://learn.microsoft.com/en-us/previous-versions/cpp/parallel/amp/cpp-amp-overview?view=msvc-160)．計画は白紙になったと考えてよいでしょう^[まぁ本当に計画していたのかはぶっちゃけ当時からかなり懐疑的ではありましたが]．

待っていても仕方がありません．
**Microsoftがサポートしてくれないならこちらでサポートしてしまいましょう**．


@[nanoha](https://github.com/tanikaze-project/nanoha)

@[otoha](https://github.com/tanikaze-project/otoha)

nanohaは `clang-cl` ドライバベースのx86_64 Windows向けC++ AMPコンパイラです．
nanohaはC++コードを受け取ると内部でC++ AMPモードのコンパイルパスを起動し，ホスト・デバイス双方のコンパイルを行います．
デバイスパスはDXBCバックエンドを通ってバイトコードを含む独自形式のイメージを生成し，これをホストパスの生成物である実行形式に含める形です．

otohaはnanohaが出力する独自形式イメージを実行するC++ AMPランタイムです．
MSVCでもコンパイラであるMSVCとランタイムである `vcamp140.dll` が分かれており，これに倣っています．
nanohaとotohaの間でやり取りするカーネルイメージは独自形式のものなので，ここはMSVCと互換性はありません(既存のコードはnanohaで再コンパイルが必要です)．

nanohaとotohaは以下の特徴を持ちます:

- C++23サポート
    - Clangベースなため
    - ちなみに実装の都合でC++17以下は対応してません！まぁ現代でC++20以降使っとらんやつなんておらんやろ(ほんとか？)
- Visual Studioから呼び出し可能
    - `clang-cl` ドライバベースなため
- 数学関数サポート
    - musl libcのlibmを移植することで，MSVCではサポートされていなかった数学関数もサポート
    - C++ AMP規格に準拠した高精度実装
        - MSVCの `precise_math` は精度不足や非正規化数周りの処理がザルで規格違反な実装がいくつかある
- GPUでも `direct3d_printf` などをサポート
    - MSVCの実装だとGPUでは使えず，Referenceラスタライザをバックエンドとしてデバッグモード時のみ利用可能
    - nanoha側でイメージにメタ情報を付加して，メタ情報があるカーネルの実行時にotohaランタイムが専用のバッファを用意する作り
- 概ねMSVCより高速な実行を実現
    - HLSLにトランスパイルして `fxc` でコード生成するMSVCとは異なり，C++コードからLLVMで直接DXBCバイトコードを出力．LLVMベースなのでデフォルトでもそこそこ速い上に，細かい独自最適化パスを追加してより高速化
    - ランタイム側の挙動も詰めることでメモリアクセスなどの振舞いを高速化
    - GPU向けとWARP向けで異なるコードを生成
        - 特に `precise_math` について，GPU向けではdouble-floatやtriple-floatを用いた実装を提供することでより高速な計算を実現
          double-floatとかtriple-floatとかの部分は[ライブラリとして別途切り出し](https://github.com/tanikaze-project/aoarashi)てあって，これはnvccに向けてCUDAから触ることとかもできるようにしてあります

## 実装経緯とか感想とか

唐突に自作言語処理系がお出しされて何？？？？となったかと思いますので，一応経緯とかを書こうと思います．
といっても，この1年でAIがかなりマシになってたので，ふと行けるのでは？と思いつきで1か月と1週間前^[11/20]から暇を見つけてAIを走らせ始めたらなんかいい感じにC++ AMPコンパイラができちゃった，という感じなのですが…
まぁでも，言語処理系をAIで作っている人は世の中にぼちぼちいます．
また[C++ AdC 2021 20日目](https://zenn.dev/wx257osn2/articles/opencl_cxx_on_nvidia_gpu-askjdhw)でも軽く触れた通り，ClangはCUDAのコンパイルができます．
つまり，C++拡張オフラインコンパイルでGPGPU自体はベースにしようとしているOSSで前例があるということです．
さらに，C++ AMPは規格が公開されており，既存の処理系であるMSVCも存在します^[まぁMSVCがC++ AMP規格に完全準拠してるわけではないんですけど]．
AIくんからするとだいぶ作業しやすいタスクだったんじゃないかなと思います．

実装についてはほとんど全部AIに丸投げして，報告とかコードを眺めつつあれやこれやと口を出したり作業指示したりしてました．
1ヶ月突貫で作ったおもちゃなのでまぁまだまだ粗が目立つのですが，少なくとも主要なユースケースでは問題なく動作するはずです．
上述の通り細々とした細工をしてあるので結構速度も出ますし，MSVCよりは最新C++への準拠性も良いのでそこそこいい感じにできたのではないかと思っています．

作らせてみた感想としては，とにかく既存のコンパイラ屋さんはすごいということです．
当たり前なんですけどC++拡張のコンパイラを実装するということはC++のコンパイラを実装することを含むので，ゼロからなんてやってられません．
この点Clangとかいう結構ちゃんと動くしそこそこ綺麗なソースコードのC++コンパイラが何故かOSSで公開されている^[Apple唯一の偉業]ので，あとはフロントエンドにC++ AMP拡張を入れて，バックエンドにDXBCコード生成を入れればC++ AMPコンパイラが作れてしまいます．
また，上述の通りMSVCとかいう既存実装が存在する上に，C++ AMPは規格が公開されているので，規格通りに振る舞うよう実装してMSVCの挙動と突き合わせればAIがそこそこ動くものを実装できてしまいます．
ところで雑な方針でインクリメンタルに実装すると最終的にコーナーケースが全然動かないゴミが生成されてしまうのですが，その点MSVCは大体のコードに対していい感じにそこそこの速度で振る舞うんですよね．
冷静に考えてなんでこんなわけのわからない規格の動く実装があるんだ…？と首を傾げ続ける毎日でした^[C++からHLSLへのトランスパイラを実装するの普通にしんどそう]．
いやまぁ，それを言い出したらそもそもC++とかいう言語の時点でだいぶそうなのですが…
一方で，C++ AMPの規格については記載のとおりに実装することが不可能だったり，記述が曖昧だったり，MSVCが規格に反した実装になってたりします．
なんだかんだでnanohaもMSVCよりは規格準拠したつもりですが，部分的にMSVCの解釈に寄せたりなんかいい感じのバランスを突いたつもりです．

しかし，ゲームが作りたかったはずなのに気づいたらWinAPIとかDirectXのラッパーライブラリを書き出し，ついにはコンパイラにまで手を出してしまった．どうしてこんなことに…

# shampooを動かす

というわけで11年前に作ったコードをコンパイルしてみましょう．
まずはtoolchainを導入します．[プロジェクトのreleaseページ](https://github.com/tanikaze-project/tanikaze/releases)から[`tanikaze-0.0.1-x64.zip`](https://github.com/tanikaze-project/tanikaze/releases/download/v0.0.1/tanikaze-0.0.1-x64.zip)をダウンロードし，適当なディレクトリに展開します．
次に，shampooをcloneし， `vcxproj` にnanohaを導入します．
`tanikaze-0.0.1-x64\msbuild\nanoha.props` をproperty sheetとしてimportすればよいので，なんかいい感じのところに書き足しておきます．

それではVSのNative Tools Command Promptを起動して `msbuild` しましょう！

```bash
R:\shampoo>msbuild
MSBuild のバージョン 17.11.9+a69bbaaf5 (.NET Framework)
2026/12/27 17:07:12 にビルドを開始しました。

ノード 1 上のプロジェクト "R:\shampoo\shampoo.sln" (既定のターゲット)。
ValidateSolutionConfiguration:
  ソリューション構成 "Debug|x64" をビルドしています。
プロジェクト "R:\shampoo\shampoo.sln" (1) は、ノード 1 上に "R:\shampoo\shampoo.vcxproj" (2) をビルドしています (既定のターゲット)。
InitializeBuildStatus:
  "R:\shampoo\intermediate\Debug\shampoo.tlog\unsuccessfulbuild" のタッチ タスクを実行しています。
ClCompile:
  R:\tanikaze-0.0.1-x64\bin\nanoha.exe /c /Z7 /JMC /nologo /W3 /WX- /diagnostics:column /sdl /Od /D _UNICODE /D UNICODE /EHsc /RTC1 /MDd /GS /fp:precise /Zc:wchar_t /Zc:forScope /Zc:inline /std:c++latest /Fo"R:\shampoo\intermediate\Debug\\" /Fd"R:\shampoo\intermediate\Debug\vc142.pdb" /external:env:EXTERNAL_INCLUDE /Gd /TP /FC /errorReport:queue src\main.cpp
  In file included from src\main.cpp:3:
  In file included from R:\shampoo\include\will/graphics.hpp:7:
  In file included from R:\shampoo\include\will\d3d.hpp:6:
R:\shampoo\include\will\com.hpp(479,31): error : const_cast to 'VARIANT' (aka 'struct tagVARIANT'), which is not a reference, pointer-to-object, or pointer-to-data-member [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\com.hpp(665,181): error : expected ';' after return statement [R:\shampoo\shampoo.vcxproj]
  In file included from src\main.cpp:3:
  In file included from R:\shampoo\include\will/graphics.hpp:7:
  In file included from R:\shampoo\include\will\d3d.hpp:8:
R:\shampoo\include\will\dxgi.hpp(16,9): error : using declaration refers into 'resource<IDXGIFactory2>', which is not a base class of 'dxgi_object<IDXGIAdapter2>' [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(256,25): message : in instantiation of template class 'will::dxgi::dxgi_object<IDXGIAdapter2>' requested here [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(257,9): error : use of class template 'dxgi_object' requires template arguments [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(15,9): message : template is declared here [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(265,11): error : use of class template 'dxgi_object' requires template arguments [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(15,9): message : template is declared here [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(16,9): error : using declaration refers into 'resource<IDXGIFactory2>', which is not a base class of 'dxgi_object<IDXGISurface2>' [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(264,36): message : in instantiation of template class 'will::dxgi::dxgi_object<IDXGISurface2>' requested here [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(271,27): message : in instantiation of template class 'will::dxgi::adapter::device::dxgi_device_sub_object<IDXGISurface2>' requested here [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(328,11): error : use of class template 'dxgi_device_sub_object' requires template arguments [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(264,11): message : template is declared here [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(16,9): error : using declaration refers into 'resource<IDXGIFactory2>', which is not a base class of 'dxgi_object<IDXGIResource1>' [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(264,36): message : in instantiation of template class 'will::dxgi::dxgi_object<IDXGIResource1>' requested here [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(348,22): message : in instantiation of template class 'will::dxgi::adapter::device::dxgi_device_sub_object<IDXGIResource1>' requested here [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(349,11): error : use of class template 'dxgi_device_sub_object' requires template arguments [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(264,11): message : template is declared here [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(16,9): error : using declaration refers into 'resource<IDXGIFactory2>', which is not a base class of 'dxgi_object<IDXGIOutput1>' [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(469,18): message : in instantiation of template class 'will::dxgi::dxgi_object<IDXGIOutput1>' requested here [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(470,9): error : use of class template 'dxgi_object' requires template arguments [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(15,9): message : template is declared here [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(16,9): error : using declaration refers into 'resource<IDXGIFactory2>', which is not a base class of 'dxgi_object<IDXGIOutputDuplication>' [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(550,30): message : in instantiation of template class 'will::dxgi::dxgi_object<IDXGIOutputDuplication>' requested here [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(625,10): error : use of class template 'dxgi_object' requires template arguments [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(15,9): message : template is declared here [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(16,9): error : using declaration refers into 'resource<IDXGIFactory2>', which is not a base class of 'dxgi_object<IDXGISwapChain1>' [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(671,22): message : in instantiation of template class 'will::dxgi::dxgi_object<IDXGISwapChain1>' requested here [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(689,9): error : use of class template 'dxgi_object' requires template arguments [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(15,9): message : template is declared here [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(260,54): error : use of undeclared identifier 'get_parent' [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(279,23): error : member reference type 'const surface' is not a pointer; did you mean to use '.'? [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(279,25): error : no member named 'ReleaseDC' in 'will::dxgi::adapter::device::surface' [R:\shampoo\shampoo.vcxproj]
R:\shampoo\include\will\dxgi.hpp(329,62): error : use of undeclared identifier 'get_device_impl' [R:\shampoo\shampoo.vcxproj]
  fatal error: too many errors emitted, stopping now [-ferror-limit=]
プロジェクト "R:\shampoo\shampoo.vcxproj" (既定のターゲット) のビルドが終了しました -- 失敗。

プロジェクト "R:\shampoo\shampoo.sln" (既定のターゲット) のビルドが終了しました -- 失敗。


ビルドに失敗しました。

"R:\shampoo\shampoo.sln" (既定のターゲット) (1) ->
"R:\shampoo\shampoo.vcxproj" (既定のターゲット) (2) ->
(ClCompile ターゲット) ->
  R:\shampoo\include\will\com.hpp(479,31): error : const_cast to 'VARIANT' (aka 'struct tagVARIANT'), which is not a reference, pointer-to-object, or pointer-to-data-member [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\com.hpp(665,181): error : expected ';' after return statement [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(16,9): error : using declaration refers into 'resource<IDXGIFactory2>', which is not a base class of 'dxgi_object<IDXGIAdapter2>' [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(257,9): error : use of class template 'dxgi_object' requires template arguments [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(265,11): error : use of class template 'dxgi_object' requires template arguments [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(16,9): error : using declaration refers into 'resource<IDXGIFactory2>', which is not a base class of 'dxgi_object<IDXGISurface2>' [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(328,11): error : use of class template 'dxgi_device_sub_object' requires template arguments [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(16,9): error : using declaration refers into 'resource<IDXGIFactory2>', which is not a base class of 'dxgi_object<IDXGIResource1>' [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(349,11): error : use of class template 'dxgi_device_sub_object' requires template arguments [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(16,9): error : using declaration refers into 'resource<IDXGIFactory2>', which is not a base class of 'dxgi_object<IDXGIOutput1>' [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(470,9): error : use of class template 'dxgi_object' requires template arguments [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(16,9): error : using declaration refers into 'resource<IDXGIFactory2>', which is not a base class of 'dxgi_object<IDXGIOutputDuplication>' [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(625,10): error : use of class template 'dxgi_object' requires template arguments [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(16,9): error : using declaration refers into 'resource<IDXGIFactory2>', which is not a base class of 'dxgi_object<IDXGISwapChain1>' [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(689,9): error : use of class template 'dxgi_object' requires template arguments [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(260,54): error : use of undeclared identifier 'get_parent' [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(279,23): error : member reference type 'const surface' is not a pointer; did you mean to use '.'? [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(279,25): error : no member named 'ReleaseDC' in 'will::dxgi::adapter::device::surface' [R:\shampoo\shampoo.vcxproj]
  R:\shampoo\include\will\dxgi.hpp(329,62): error : use of undeclared identifier 'get_device_impl' [R:\shampoo\shampoo.vcxproj]

    0 個の警告
    19 エラー

経過時間 00:00:04.20
```

メッチャエラー出た

何故このようなことが起こるのかと言うと，私が昔作ったWinAPIラッパーライブラリがC++ではなくVC++で書かれているからです^[あの頃は若く，標準C++とVC++がどれくらい離れてるかよくわかってませんでした．こいつtwo phase lookupしねぇじゃん！]．かなしいね
というわけでちゃんとC++で書き直して^[正確には「AIに書き直してもらって」]，ビルド後の後処理を書き足すと^[shampooではビルド後に `bin` ディレクトリに実行バイナリをコピーするようになっている．そこに `otoha0.dll` もコピーするように加える]

![shampoo](/images/make_cxx_amp_great_again/shampoo.png)

無事動きました．動くものは[こちら](https://github.com/wx257osn2/shampoo)

というわけで，clangが受け付けそうなC++で書かれたC++ AMPコードならビルドすれば大筋動くはずです．
`.vcxproj` の場合はプロパティシートのimport，CMakeの場合は `--toolchain=path/to/tanikaze/cmake/nanoha.cmake` か何かしてやると良いと思います．
直接使う場合はシンプルに `PATH` に通してやってください．

# まとめ

というわけで，C++23が扱えるWindows向けC++ AMPコンパイラをAIに生成してもらいました．
本稿ではとりあえず作って動かした，紹介！という感じでしたので，またそのうち細かい実装の解説などもしたいと思います．
結構細々と指示を出して最適化とかを頑張らせたので…

ともかく，これでC++ AMPは私のやる気が続く間は安泰そうです．嘘，延命措置はしましたが言語拡張として未来が無いので早く移行しましょう．
え？どこに移行するのかって？

次回！『nanoha，SYCLサポート』！お楽しみに！

---

21日目はyokoyama-midoriさんの『[AtCoder に登録したら解くべき精選過去問 10 問を C++ のコンパイル時計算で解いてみた](https://yokoyama-midori.github.io/posts/compile-time-function-execution/)』です．
