# リダイレクション

リダイレクションとは，コマンドの標準入力もしくは，標準出力を切り替える機構のことです。
あるコマンドの標準入力を，ファイルとして切り替えたり(入力リダイレクション)， あるコマンドの標準出力をファイルに切り替えたり(出力リダイレクション)できます。

<img width="728" alt="スクリーンショット 2022-12-26 21 38 53" src="https://user-images.githubusercontent.com/92190938/209550004-cd4e2ef1-5136-4da2-91fe-d50621e19c21.png">

上の例では， `grep`コマンドの標準入力に， ファイルを接続しています。**デフォルトでは，プロセスの標準入出力は端末に接続されているため，端末のことを標準入力であると混同してしまうことが起きるのではないか，というのが knitta が考えていることです**。

(資料: http://echoes.hak.hokkyodai.ac.jp/db/281/node5.html)


# PIPEX 実装のアイディア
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
<img width="597" alt="スクリーンショット 2022-12-26 22 05 06" src="https://user-images.githubusercontent.com/92190938/209552090-48ce0416-ce46-410c-bd2e-78c92b970e33.png">


# 出力リダイレクションしてみる
ここで次に まずは**標準出力としてファイルを接続する**ということからやってみたいです(pipexは読み込まなくちゃいけないんだけど)。
```
// 参考url: https://people.cs.rutgers.edu/~pxk/416/notes/c-tutorials/dup2.html
#include <stdlib.h>
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main(int argc, char **argv)
{
	int	pid, status;
	int	newfd;

	newfd = open("./test.txt", O_WRONLY, 0666);

	if (newfd < 0)
	{
		fprintf(stderr, "failed to open file");
		exit(1);
	}
	close(1);
	dup2(newfd, 1);
	write(1, "Hello World!", 13);
	close(newfd);
	return 0;
}
```

`dup`というシステムコールを呼ぶことで， 新しく open したファイルと， このプロセスの標準出力を紐づけて，出力リダイレクションしています。
<img width="598" alt="スクリーンショット 2022-12-26 22 09 16" src="https://user-images.githubusercontent.com/92190938/209552434-0833035c-1dc5-48c2-945a-d017f8596ffc.png">

第一部完

