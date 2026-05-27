# 调用全局函数

`global_f();`

`4005ed`: `49 89 df mov r15,rbx`

`4005f0`: `48 b8 56 f5 df ff ff movabs rax,0xffffffffffdff556`

`4005f7`: `ff ff ff`

`4005fa`: `48 01 d8 add rax,rbx`

`4005fd`: `ff d0 call rax`