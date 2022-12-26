# リダイレクション

リダイレクションとは，コマンドの標準入力もしくは，標準出力を切り替える機構のことです。
あるコマンドの標準入力を，ファイルとして切り替えたり(入力リダイレクション)， あるコマンドの標準出力をファイルに切り替えたり(出力リダイレクション)できます。

<img width="728" alt="スクリーンショット 2022-12-26 21 38 53" src="https://user-images.githubusercontent.com/92190938/209550004-cd4e2ef1-5136-4da2-91fe-d50621e19c21.png">

上の例では， `grep`コマンドの標準入力に， ファイルを接続しています。**デフォルトでは，プロセスの標準入出力は端末に接続されているため，端末のことを標準入力であると混同してしまうことが起きるのではないか，というのが knitta が考えていることです**。

(資料: http://echoes.hak.hokkyodai.ac.jp/db/281/node5.html)


~~# PIPEX 実装のアイディア
まず，pipex というプログラムは， コマンドライン引数で渡されるものが決まっている， と仮定していいのであればargv[1]で渡されたファイル名をオープンするということをできると思います。
```
#include <stdio.h>
#include <fcntl.h>

int main(int argc, char **argv)
{
  int fd;
  fd = open(argv[1], O_RDONLY);
  printf("%d\n", fd);
}
```

<img width="589" alt="スクリーンショット 2022-12-26 21 54 32" src="https://user-images.githubusercontent.com/92190938/209551315-5eb00255-f6ed-41a9-a2f8-3801d5c21aa1.png">~~
