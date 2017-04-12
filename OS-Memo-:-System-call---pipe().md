```c
/* pipe() system call 예제 
 * : pipe(int filedes[2]) 와 같이 parameter를 줘서
 * 한 쌍의 파일 기술자를 반환하여 filedes 배열에 넣어줌
 * filedes[0] : 읽기용, filedes[1] : 쓰기용
*/

#include <sys/wait.h>
#include <assert.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <string.h>

int main(int argc, char *argv[])
{
    int pfd[2];
    pid_t cpid;	// fork 해준 pid
    char buf;

    assert(argc == 2);	// 반드시 인수를 하나만 줘야함

    if (pipe(pfd) == -1)  // 파이프가 제대로 만들어지지 않음(pipe 실패)
    {
        perror("pipe"); 
	exit(EXIT_FAILURE);
    }

    cpid = fork();
    if (cpid == -1)  // 자식이 제대로 만들어지지 않음(fork 실패)
    {
	perror("fork");
	exit(EXIT_FAILURE);
    }

    if (cpid == 0)  // 자식이 파이프로부터 메시지를 읽어옴
    {
        close(pfd[1]);  // 쓰기 부분을 닫아준다(자식은 읽어오기만 하므로)
	write(STDOUT_FILENO, "child : ", 7);
        while (read(pfd[0], &buf, 1) > 0)  // 파일의 끝을 나타내는 0까지 읽음
            write(STDOUT_FILENO, &buf, 1);  // 읽은 내용 출력

        write(STDOUT_FILENO, "\n", 1);
        close(pfd[0]);	// 다 읽었으니 닫는다
        _exit(EXIT_SUCCESS);
    }
    else
    {
        close(pfd[0]);  // 자식이 아니면 부모로 판단 - 읽기 부분을 닫아준다
        write(pfd[1], argv[1], strlen(argv[1]));  // 받아온 내용을 써준다(write)
        close(pfd[1]);  // 다 썼으니 닫는다
        wait(NULL);   // 자식을 기다린다
        exit(EXIT_SUCCESS);
    }
}
```