# そもそものパイプの動き
そもそもパイプは下記のようなパターンを想起したものである<br>
cat test.c | head<br>
のようなときにtest.cの中身のはじめ10行が出てくるものである<br>
<br>
処理の流れとしては下記を想起すればよさそうである<br>
１、一つ目のコマンドの結果を受け取る<br>
２、コマンド結果を二つ目のコマンドに渡す<br>
<br>
であるならば何故、パイプで実装するのか？（不明⇒イシューに<br>
※ヒトコト　双方向通信において、遠隔であるときに片方のサーバーからはコマンドを送り、もう片方はコマンドを受け取る、という流れを起こしたい場合<br>
pipeでないとまずい...？<br>
<br>
上記のような疑問は生まれるが、シェル上ではその実装がされていない
おもに
http://www.coins.tsukuba.ac.jp/~syspro/2005/No3.html
などを参照にしてほしいが、パイプとはfork()によりmainを複製していき、結果をつなげていく必要がある。<br>
<br>
ここで重要になるのがpipe()である<br>
<br>
pipeとは入力一つに出力一つが出来るような、内容のものになっている、イメージとしてはecho helloとしたときのhelloが入力に入っているように見え（多分カーネル側から見て）、helloを画面に出力するという、この一連の流れであると思われる<br>
mainにpipeを作っているときに、forkを作成するとどうなるのだろうか？答えは下記画像のような形である<br>
![image](https://user-images.githubusercontent.com/86003237/209570929-740a6673-99f0-4721-ab7f-5a2170cceb9e.png)<br>
親にも子にも共通したパイプが出来る<br>
（感覚的には独立しそうではあるが、そうはならない）<br>
ここで親の入力は切る（close()）を行い、この出力を切ればfork　⇒　main　の流れが完成する。<br>
これがpipeの基本である、という事である。<br>
<br>
# 簡単なpipe実装
```C
#include <readline/readline.h>
#include <stdlib.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <stdarg.h>
#include <signal.h>
#include <sys/types.h>
#include <stddef.h>
#include <stdbool.h>
#include <fcntl.h>
#include <sys/stat.h>
#include <sys/wait.h>

int pipe_fd[2];

void do_child()
{
	char *p = "Hello dad\n";

	sleep(10);
	printf("%s\n", "I'm child");
	close(pipe_fd[0]);
	while (*p != '\0')
	{
		if (write(pipe_fd[1], p, 1) < 0)
		{
			perror("write");
			exit(1);
		}
		p++;
	}
	printf("end children\n");
}

void do_parent()
{
	char c;
	int count, status;

	printf("this is parent\n");
	close(pipe_fd[1]);
	//pipe's input is limited one(one input one output)
	//and input is tied to child(output is tied to parent)
	//pipe is undirectional streaming
	// so read is started after child process
	// (so that print("this is parent") is outputed)?
	printf("this is not waiting child\n");
	while ((count = read(pipe_fd[0], &c, 1)) > 0)
	{
		putchar(c);
	}
	if (count < 0)
	{
		perror("read");
		exit(1);
	}
	printf("this is waiting child\n");
	// if (wait(&status) < 0) 
	// {
	// 	perror("wait");
	// 	exit(1);
	// }
	printf("end parent\n");
}

int main()
{
	//first, make pipe in main()
	//next, fork(), then make a pipe shared by main and forked
	//lust, close main's input and fork's input

	//f
	int child; //fork process's PID

	printf("here is not made fork, so one time implement\n"); 
	if (pipe(pipe_fd) < 0)
	{
		perror("pipe");
		exit(1);
	} //pipe made
	if ((child = fork()) < 0)
	{
		perror("fork");
		exit(1);
	} //child process made, made common pipe
	printf("child num is %d\n", child);
	if (child)
		do_parent();
	else
		do_child();
}
```