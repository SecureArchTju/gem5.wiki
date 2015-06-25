To support compartment management operations, 6 new instructions are added to the ISA and are directly supported by the Iso-X hardware.
<table>
   <tr>
      <td>Instruction </td><td>Arguments </td><td>PrivMode </td><td>CompMode</td>
   </tr>
   <tr>
      <td>1.COMP_INIT </td><td>comp id, comp base, comp size, cpt base, cpt size </td><td>Yes </td><td>No</td>
   </tr>
   <tr>
      <td>2.CPAGE_MAP </td><td>comp id, virt addr, phys addr, page permission bits </td><td>Yes </td><td>No</td>
   </tr>
   <tr>
      <td>3.COMP_ENTER </td><td>comp id </td><td>No </td><td>No</td>
   </tr>
   <tr>
      <td>4.COMP_ATTEST </td><td>None </td><td>No </td><td>Yes</td>
   </tr>
   <tr>
      <td>5.CPAGE_REVOKE </td><td>comp id, phys addr </td><td>Yes </td><td>No</td>
   </tr>
   <tr>
      <td>6.COMP_RESUME </td><td>comp id </td><td>Yes </td><td>No</td>
   </tr>
</table>


### comp_init
该指令有5个参数，分别为表示compartment ID的comp_id，表示compartment起始地址以及大小的comp_base，comp_size，表示compartment所使用页表起始地址以及大小的cpt_base，cpt_size。

用户进程将参数通过系统调用传递给操作系统。
![comp_init1](https://cloud.githubusercontent.com/assets/8860516/8345477/411e20d4-1b22-11e5-9341-23066cd96a92.png)
操作系统找到一个未使用的compartment ID，并根据compartment所用的页表大小找到一段连续的内存，其后执行Comp_Init指令。
![comp_init2](https://cloud.githubusercontent.com/assets/8860516/8345485/784690b4-1b22-11e5-8a02-e6d75e6284df.png)
Iso-X硬件执行具体操作，包括将Comp_Init指令的参数填入ID所对应的CT entry中，并清空页表所要使用的内存页。
![comp_init3](https://cloud.githubusercontent.com/assets/8860516/8345543/207738b0-1b23-11e5-9733-c4cac60e28ff.png)

### cpage_map
该指令有4个参数，分别为表示compartment ID的comp_id，表示虚拟地址的virt_addr，表示物理地址的phys_addr以及内存页状态位的page_permission_bits。

操作系统执行该条指令。

Iso-X硬件检查CMV表查看物理地址相应内存页是否已经被其他compartment使用，该条指令同时计算出整个物理页的hash值并存入到CT entry中相应位置。

### comp_enter
该指令有1个参数，为表示compartment ID的comp_id。
当进入compartment中执行时需要执行该条指令：

Iso-X硬件将该指令所指定的compartment装入到CCR寄存器中，同时将PSR寄存器中的comp模式位置1，标志进入compartment中执行代码。

### comp_attest
该指令没有参数。

### cpage_revoke
该指令有2个参数，分别为表示compartment ID的comp_id以及表示物理地址的phys_addr
当需要撤销compartment所使用的内存页时操作系统执行该指令。

Iso-X硬件会擦除该指令中phys_addr所指向的内存页，并将相应CMV表中的位置0，CT entry中的内存页数也会相应减一，当compartment没有内存页时，会被视作销毁。

### comp_resume
该指令有1个参数，为表示compartment ID的comp_id。
当需要返回compartment模式执行代码时，操作系统会执行该指令。

Iso-X硬件将该指令所指定的compartment装入到CCR寄存器中，同时将PSR寄存器中的comp模式位置1。