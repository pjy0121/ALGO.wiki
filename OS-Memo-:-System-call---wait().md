```c
/* wait() system call 예제
 * 예제에선 wait()에 여러가지 옵션을 줄 수 있는 waitpid() 를 사용하였음.
 * pid_t waitpid(pid_t pid, int *statloc, int options)
 * 자식(프로세스)의 pid, 상태, 여러가지 옵션을 parameter로 받아
 * 상태가 변한 자식의 pid 반환
*/

#include <sys/wait.h>
#include <stdlib.h>
#include <unistd.h>
#include <stdio.h>

int main(int argc, char *argv[])
{
    pid_t cpid, w;
    int status;	// 부모의 상태를 나타내는 변수

    cpid = fork(); // 자식 fork(fork() system call)
    if (cpid == -1)	// fork 실패
    {
        perror("fork");
	exit(EXIT_FAILURE);
    }

    if (cpid == 0)	// 자식의 영역
    {
	printf("Hi~ I'm a child!\n");
        printf("Child PID is %ld\n", (long) getpid()); // 자식 영역이 실행되고 있다는 것과 상태를 변화시킬 자식의 pid를 getpid() system call로 반환한 값을 통해 알려줌
        if (argc == 1)
            pause();	// 신호를 기다리기 위해 멈춤
        _exit(atoi(argv[1]));
    }
    else	// 부모의 영역
    {
	do
	{
	    w = waitpid(cpid, &status, WUNTRACED | WCONTINUED); // 상태가 변한 자식의 pid 반환
	    if (w == -1)  // 에러
	    { 
		perror("waitpid");
		exit(EXIT_FAILURE);
	    }
	    if(WIFEXITED(status))
	    	printf("Child is dead\n"); // 자식이 종료되면 true
	    else if (WIFSIGNALED(status))  // 자식이 피살당하면 true
                printf("Child is killed by signal\n");
	    else if (WIFSTOPPED(status))  // 자식이 중단되면 true
                printf("Child is stopped by signal\n");
            else if (WIFCONTINUED(status))  // 자식이 재개되면 true
                printf("Continued\n");

	} while (!WIFEXITED(status) && !WIFSIGNALED(status)); // 자식이 정상적으로 종료될 경우 혹은 자식이 신호에 의해 죽을 경우 반복 종료
	printf("Hi~ I'm a parent\n");
        exit(EXIT_SUCCESS);
    }
}
```
