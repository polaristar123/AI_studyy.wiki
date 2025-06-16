```c
#include<stdio.h>
#pragma warning(disable:4996)
int main()
{
	FILE* fp = NULL;

	fp = fopen("mydata.txt", "wt");
	fprintf(fp, "data hello~");

	fclose(fp);
}
```

