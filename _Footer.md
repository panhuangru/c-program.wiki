#include <stdio.h>
#include <stdlib.h>

/* run this program using the console pauser or add your own getch, system("pause") or input loop */

int main(void){
	int input = 0;
	int remain = 0;
	
	printf("enter:");
	scanf("%d",&input);
	remain = input % 2;
	if(remain ==1){
		printf("%d so le\n", input);
		
	}
	else{
		printf("%d so chan\n", input);
	} 
	return 0;
}