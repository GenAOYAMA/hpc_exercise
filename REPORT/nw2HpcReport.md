# ネットワーク系演習II 高能率計算　1回目レポート
## 学籍番号：36714003

## 名前：青山　元

## 使用計算機環境情報
cseサーバーです。(ssh)
* CPU: AMD EPYC 9745 2個?
* (使用可能そうなスペック: 2.4GHz （最大ブーストクロック3.7GHz） 256コア512スレッド https://www.amd.com/ja/products/processors/server/epyc/9005-series/amd-epyc-9745.html )
* メモリ: 1.0TiB(1024GiB)
* OS: 	Linux（x86_64）
* コンパイラ: g++ (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0

# 課題１
## (1)
元のコードから積の部分だけを計測するように変更すると、

平均(デフォルト通り1回目は抜く。以降も抜いて求める): 7.44444e-05

となった。10^-5秒に収まる程度のばらつきはある程度見られた。
また、和の部分だけを計測するように変更すると、

平均: 7.55556e-05

となった。こちらのばらつきはなかった。 

## (2)
元のコードに戻し計測をすると、

exercise 1: loop = 10, size = 3
|time    |ms  |
|--------|----|
|time   0|0.001933|
|time   1|0.00013|
|time   2|0.00018|
|time   3|0.000241|
|time   4|0.000151|
|time   5|0.00011|
|time   6|0.0001|
|time   7|0.00011|
|time   8|0.0001|
|time   9|0.00015|
|time avg|0.000141333|

となった。何度か実行したが1回目の計測時間が遅い傾向が見られた。

# 課題２
**時間にブレがあったため、default_loopを100から500に変更**

exercise 2: loop = 500, size = 512

|option|time [ms]|
|------|---------|
|-O0|6.77358|
|-O1|6.26248|
|-O2|6.81966|
|-O3|6.68387|
|-Ofast|6.54596|
|-Ofast(mtune=native)|6.3375|

何度か実行したが、O1が最も速い傾向になった。512*512の行列積の計算程度では基本的な最適化で十分に速くなると考えられる。

# 課題3
```
y.data[i] = 3.f * ((v * v * v * (v * (v * (v + 1.f) + 1.f) + 1.f)) + 1.f);
```
と、くくった。コンパイルオプションは-O0で、

exercise 3: loop = 100000, size = 64

|method|time [ms]|
|------|---------|
|before|0.0227563|
|after |0.00957787|

info:
default parameter: default_loop = 100000, default_size = 64
diff from ans: 1.63106e-13

となった。素朴なコンパイルではコードの最適化も有効であると分かる。

# 課題4
コンパイルオプションは-O0で、mtune=nativeはつけていない。

**before(定数項を毎回計算):**
```
for (int i = 0; i < s; i++)
{
	//計算 ansに書き込み
	ans.data[i] = (2.f * (float)M_PI + std::sqrt(5.f) + 0.5f * 0.5f) * x.data[i];
}
```
**after(定数項を事前に計算):**
```
const float c = 2.f * (float)M_PI + std::sqrt(5.f) + 0.5f * 0.5f;
for (int i = 0; i < s; i++)
{
	//計算 y(ansと同義)に書き込み
	y.data[i] = c * x.data[i];
}
```
exercise 4: loop = 10000, size = 64　で、

|method |time [ms]|
|-------|---------|
|inline |0.0110413|
|precomp|0.00340449|

となった。最初は(float)sqrtを使ったが差が出なく、std::sqrtを使うと差が出た。この場合、定数項は素朴に計算され、コードによって速度に差が出ることが分かった。

# 課題4.5
```
cod14003@cse:~/B3_nw2/hpc_exercise > mkdir -p tmp
cod14003@cse:~/B3_nw2/hpc_exercise > make -B -C src/hpc-exercise CXXFLAGS='-std=c++0x -fopenmp -Wno-unused-result -march=native -O0'
./src/hpc-exercise/hpc_exercise 4 1001 128 > tmp/q4-O0-time.txt
make: ディレクトリ '/home/g36714/cod14003/B3_nw2/hpc_exercise/src/hpc-exercise'　に入ります
g++ -std=c++0x -fopenmp -Wno-unused-result -march=native -O0   -c -o utils/mat.o utils/mat.cpp
g++ -std=c++0x -fopenmp -Wno-unused-result -march=native -O0   -c -o utils/mat_util.o utils/mat_util.cpp
g++ -std=c++0x -fopenmp -Wno-unused-result -march=native -O0   -c -o main.o main.cpp
g++ -std=c++0x -fopenmp -Wno-unused-result -march=native -O0 -o hpc_exercise utils/mat.o utils/mat_util.o main.o
make: ディレクトリ '/home/g36714/cod14003/B3_nw2/hpc_exercise/src/hpc-exercise' から出ます
cod14003@cse:~/B3_nw2/hpc_exercise > objdump -d -C -Mintel --disassemble=main src/hpc-exercise/hpc_exercise > tmp/q4-O0.asm
cod14003@cse:~/B3_nw2/hpc_exercise > objdump -d -C -Mintel src/hpc-exercise/hpc_exercise > tmp/q4-O0-all.asm
cod14003@cse:~/B3_nw2/hpc_exercise > make -B -C src/hpc-exercise CXXFLAGS='-std=c++0x -fopenmp -Wno-unused-result -march=native -O3'
./src/hpc-exercise/hpc_exercise 4 1001 128 > tmp/q4-O3-time.txt
make: ディレクトリ '/home/g36714/cod14003/B3_nw2/hpc_exercise/src/hpc-exercise'　に入ります
g++ -std=c++0x -fopenmp -Wno-unused-result -march=native -O3   -c -o utils/mat.o utils/mat.cpp
g++ -std=c++0x -fopenmp -Wno-unused-result -march=native -O3   -c -o utils/mat_util.o utils/mat_util.cpp
g++ -std=c++0x -fopenmp -Wno-unused-result -march=native -O3   -c -o main.o main.cpp
g++ -std=c++0x -fopenmp -Wno-unused-result -march=native -O3 -o hpc_exercise utils/mat.o utils/mat_util.o main.o
make: ディレクトリ '/home/g36714/cod14003/B3_nw2/hpc_exercise/src/hpc-exercise' から出ます
cod14003@cse:~/B3_nw2/hpc_exercise > objdump -d -C -Mintel --disassemble=main src/hpc-exercise/hpc_exercise > tmp/q4-O3.asm
cod14003@cse:~/B3_nw2/hpc_exercise > objdump -d -C -Mintel src/hpc-exercise/hpc_exercise > tmp/q4-O3-all.asm
```
と、資料通りのコマンドを実行した。

### -O0での命令の比較

-O0でも `2.f * (float)M_PI` と`0.5f * 0.5f` の積の部分まではコンパイル時に計算されていた。inlineとprecompの主な違いは、inlineでは要素ごとに平方根の関数呼出しと加算2回を行い、precompでは計算済みの係数を読み出す点である。
q4-O0.asm の `main` から、要素を処理する内側のループの主な命令を抜粋した。

```asm
# inline の要素ループ（aaf1〜ab62）
aafb: call   af8b <std::sqrt(float)>　　　　# aqrtの呼び出し
ab00: vmovss xmm1,DWORD PTR [rip+0x1944]   # 2π(計算済み)
ab08: vaddss xmm0,xmm0,xmm1                # 和
ab0c: vmovss xmm1,DWORD PTR [rip+0x193c]   # 0.25(計算済み)
ab14: vaddss xmm0,xmm0,xmm1                # 和
ab2e: vmovss xmm1,DWORD PTR [rax]          # x.data[i] の読出し
ab48: vmulss xmm0,xmm0,xmm1
ab4c: vmovss DWORD PTR [rax],xmm0          # ans.data[i] への書込み
ab62: jl     aaf1 <main+0x3c1>

# precomp の要素ループ（ac92〜ace1）
aca8: vmovss xmm1,DWORD PTR [rax]          # x.data[i] の読出し
acbf: vmovss xmm0,DWORD PTR [rip+0x178d]   # 全て計算済みの係数
acc7: vmulss xmm0,xmm1,xmm0
accb: vmovss DWORD PTR [rax],xmm0          # y.data[i] への書込み
ace1: jl     ac92 <main+0x562>
```

inlineでは `aafb` から `af8b <std::sqrt(float)>` に移動する。precompでは係数全体がコンパイル時に求められており、内側のループではその値を `vmovss` で読み出していた。どちらも `vmulss` で1周につきfloat 1要素を処理し、入力の読出しと出力の書込みを行う。

## -O3での命令の比較

q4-O3.asm の `main` では、inlineのSIMDループは `1ab0`、precompのSIMDループは `1970` から始まる。

```asm
# inline
1ab0: vmovups zmm4,ZMMWORD PTR [rcx+rdx*1]
1ab7: vmulps  zmm0,zmm4,ZMMWORD PTR [rip+0xb9ff]  # d4c0
1ac1: vmovups ZMMWORD PTR [rsi+rdx*1],zmm0
1ac8: add     rdx,0x40
1acc: cmp     rdi,rdx
1acf: jne     1ab0 <main+0x650>

# precomp
1970: vmovups zmm5,ZMMWORD PTR [rcx+rdx*1]
1977: vmulps  zmm0,zmm5,ZMMWORD PTR [rip+0xbb3f]  # d4c0
1981: vmovups ZMMWORD PTR [rsi+rdx*1],zmm0
1988: add     rdx,0x40
198c: cmp     rdi,rdx
198f: jne     1970 <main+0x510>
```

どちらも `d4c0` にある同じ係数を使い、平方根の関数呼出しと係数の加算は要素ループに残っていない。`vmulps` は512ビットのzmmレジスタを使い、1周でfloat 16要素をまとめて乗算する。`rdx` が1周で0x40バイト（64バイト）進むことからも、処理した要素数を確認できる。

### 実行時間と考察

どちらの最適化条件でも128×128の行列を1001回処理した。inlineとprecompの出力の差は両条件とも0だった。

| コンパイルオプション | inline [ms] | precomp [ms] |
| --- | ---: | ---: |
| -O0 | 0.0393287 | 0.0135035 |
| -O3 | 0.000771353 | 0.000771331 |

-O0ではprecompの処理時間がinlineより約66%短くなった。両方式で1周に処理する要素数と配列の読出し・書込みは共通なので、要素ごとの平方根の関数呼出しと加算2回が省かれたことが、主な理由と考えられる。

-O3では両方式の処理時間の差は約0.003%だった。どちらもコンパイル時に同じ係数が求められ、SIMDループで同じ数の要素を読み出し、乗算して書き戻している。生成された命令が示すこの共通点は、実行時間がほぼ同じだった結果と合う。
