#include <stdio.h>
#include <stdlib.h>

/* run this program using the console pauser or add your own getch, system("pause") or input loop */

int main(void){
	int score = 0;
	
	
	printf("enter:");
	scanf("%d",&score);
	
	if(score>=90){
		puts("A");}
		
	else if(score>=80 && score<90){
		puts("b");
	}
	else if(score>=70 && score<80){
		puts("c");
	}
	else if(score>=70 && score<60){
		puts("d");
	}
	else{
		puts("e fail");
	}
}