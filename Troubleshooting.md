When I try to build my newly created project I get:
`bin/msba2/swsoci/core.a(kernel_init.o): In function `kernel_init':
kernel_init.c:(.text+0x9c): undefined reference to `main'
collect2: ld returned 1 exit status`
<pre>
Make sure that you have
1. correctly set the PROJECT environment variable and
2. appended UseModule <your_project_name> to the project's Jamfile
</pre>
