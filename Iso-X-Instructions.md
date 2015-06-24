### comp_init
该指令有5个参数，分别为表示compartment ID的comp_id，表示compartment起始地址以及大小的comp_base，comp_size，表示compartment所使用页表起始地址以及大小的cpt_base，cpt_size。

用户进程将参数通过系统调用传递给操作系统。

### cpage_map
该指令有4个参数，分别为表示compartment ID的comp_id，表示虚拟地址的virt_addr，表示物理地址的phys_addr以及内存页状态位的page_permission_bits。

### comp_enter

### comp_attest
