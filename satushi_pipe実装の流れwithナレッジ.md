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
# 多段pipeの場合
※closeの意味を把握しないといけない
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

//pipe() make pipe 
//[1] is input
//[0] is output
int pfd[9][2]

//https://keiorogiken.wordpress.com/2017/12/15/%E3%82%B7%E3%82%A7%E3%83%AB%E3%81%AE%E5%A4%9A%E6%AE%B5%E3%83%91%E3%82%A4%E3%83%97%E3%82%92%E8%87%AA%E4%BD%9C%E3%81%97%E3%81%A6%E3%81%BF%E3%82%8B/
int main()
{
	char *argv = {"ls", "|", "head", "|", "wc", NULL}
	// ls | head | wc 
	int i;
	int pipe_locate = [10];
	int pipe_count = 0;
	pipe_locate[0] = -1;

	for (i = 0; argv[i] != NULL; i++)
	{
		if (strcmp(argv[i], "|") == 0)
		{
			pipe_count++;
			pipe_locate[pipe_count] = i;
			argv[i] = NULL;
			//execvp is see the null is end of CMD
			//we only use execv so this must change 
		}
	}
	if (pipe_count == 0) // if no pipe, argv[0] (= some CMD) is actived
	{
		if (fork() == 0) //child
		{
			execvp(argv[0], argv);
			exit(0);
		}else{ //parent
			int status;
			wait(&status);
		} //parent is wating child's CMD action, and end it, exit()
	}
	//lot pipe's function
	for (i = 0; i < pipe_count + 1 && pipe_count != 0; i++)
	{
		if (i != pipe_count)
		{
			pipe(pfd[i]);// if is not last command, make pipe. if 2's pipe, pfd[1][0] =  output pfd[1][1] = input
		}
		if (fork() == 0)// child process
		{
			if (i == 0)//first command
			{
				dup2(pfd[i][1], 1);// first command is wanted to input pipe[1] (= pipe's input), so used dup2
				close(pfd[i][0]);
				close(pfd[i][1]);// why close..?
			}
			else if (i == pipe_count)// last CMD
			{
				dup2(pfd[i - 1][0], 0);// this is last, so output is stdOUT, but argment is input by before pipe, so close pfd[last][1]
				close(pfd[i - 1][0]);//why close..?
				close(pfd[i - 1][1]);
			}
			else//middle
			{
				dup2(pfd[i - 1][0], 0);
				dup2(pfd[i][1], 1);
				close(pfd[i - 1][0]);
				close(pfd[i - 1][1]);
				close(pfd[i][0]);
				close(pfd[i][1]);
			}
			execvp(argv[pipe_locate[i] + 1], argv + pipe_locate[i] + 1);
			exit(0);
		}
		else if (i > 0)
		{
			close(pfd[i - 1][0]);
			close(pfd[i - 1][1]);
		}
	}
	int status;

	//afterall wait child process
    for (i = 0; i < pipe_count + 1; i++) {
        wait(&status);
    }
    return 0;
}
```