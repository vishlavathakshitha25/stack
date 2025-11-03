#include <stdio.h>
#define SIZE 100
int stack[SIZE];
int top=-1;
void push(int value)
{
if(top==size-1)
{
printf("stack is overflow!cannot push%d\n",value);
}
else{
stack[++top]=value;
printf("%d pushed to stack",value);
}
}
void pop(){
if(top==-1)
{
printf("stack is underflow!nothing to pop\n");
}
else{
printf("%d popped from stack\n",stack[top--];
}
}
void peek(){
if(top==-1)
{
printf("stack is empty\n");
}
else{
printf("Top element is %d\n",stack[top]);
}
}
void display(){
if(top==-1){
printf("stack is empty\n");
}
else{
printf("stack elements\n);
for(int i=top;i>=0;i--)
{
printf("%d\n",stack[i]);
}
}
int main()
{
int choice.value;
while(1)
{
printf("\n stack operations:\n");
printf("1 push\n 2 pop\n 3 peek\n 4 display\n 5 exit\n");
printf("enter your choice":);
sacnf("%d",&choice);
switch(choose){
case1:
printf("enter value to push");
scanf("%d",&value);
push(value);
break;
case2:
pop();
break;
case3:
peek();
break;
case4:
display();
break;
case5:
printf("exiting---\n"):
return 0;
default:
printf("invalid choice try again\n);
}
}
return 0;
}


