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


### 1.comp_init
该指令有5个参数，分别为表示compartment ID的comp_id，表示compartment起始地址以及大小的comp_base，comp_size，表示compartment所使用页表起始地址以及大小的cpt_base，cpt_size。

* 用户进程将参数通过系统调用传递给操作系统。
![comp_init1](https://cloud.githubusercontent.com/assets/8860516/8345477/411e20d4-1b22-11e5-9341-23066cd96a92.png)
* 操作系统找到一个未使用的compartment ID，并根据compartment所用的页表大小找到一段连续的内存，其后执行Comp_Init指令。
![comp_init2](https://cloud.githubusercontent.com/assets/8860516/8345485/784690b4-1b22-11e5-8a02-e6d75e6284df.png)
* Iso-X硬件执行具体操作，包括将Comp_Init指令的参数填入ID所对应的CT entry中，并清空页表所要使用的内存页。
![comp_init3](https://cloud.githubusercontent.com/assets/8860516/8345543/207738b0-1b23-11e5-9733-c4cac60e28ff.png)

### 2.cpage_map
该指令有4个参数，分别为表示compartment ID的comp_id，表示虚拟地址的virt_addr，表示物理地址的phys_addr以及内存页状态位的page_permission_bits。

* 操作系统执行该条指令。
![cpage_map1](https://cloud.githubusercontent.com/assets/8860516/8345581/c26fcb00-1b23-11e5-9e29-2304d1a55b72.png)
* Iso-X硬件检查CMV表查看物理地址相应内存页是否已经被其他compartment使用，该条指令同时计算出整个物理页的hash值并存入到CT entry中相应位置。
![cpage_map2](https://cloud.githubusercontent.com/assets/8860516/8345590/d9e507e6-1b23-11e5-9eda-5240a9c0249e.png)

### 3.comp_enter
该指令有1个参数，为表示compartment ID的comp_id。

* 当进入compartment中执行时需要执行该条指令：
![comp_enter1](https://cloud.githubusercontent.com/assets/8860516/8345638/9d1232e8-1b24-11e5-8cd2-5ff4874e8d4b.png)
* Iso-X硬件将该指令所指定的compartment装入到CCR寄存器中，同时将PSR寄存器中的comp模式位置1，标志进入compartment中执行代码。
![comp_enter2](https://cloud.githubusercontent.com/assets/8860516/8345701/a7a63b68-1b25-11e5-9120-661b691ddf62.png)

### 4.comp_attest
该指令没有参数。
![comp_attest1](https://cloud.githubusercontent.com/assets/8860516/8345731/178151a2-1b26-11e5-846a-52fc7c9c5d0e.png)
![comp_attest2](https://cloud.githubusercontent.com/assets/8860516/8345758/7d069e4c-1b26-11e5-9bc1-28214b18ec8b.png)

### 5.cpage_revoke
该指令有2个参数，分别为表示compartment ID的comp_id以及表示物理地址的phys_addr。

* 当需要撤销compartment所使用的内存页时操作系统执行该指令。
![cpage_revoke1](https://cloud.githubusercontent.com/assets/8860516/8345993/ed1ad476-1b28-11e5-9aae-edc17ccb54f7.png)
* Iso-X硬件会擦除该指令中phys_addr所指向的内存页，并将相应CMV表中的位置0，CT entry中的内存页数也会相应减一，当compartment没有内存页时，会被视作销毁。
![cpage_revoke2](https://cloud.githubusercontent.com/assets/8860516/8346007/14c776b4-1b29-11e5-9af7-6e39ead8cb1e.png)

### 6.comp_resume
该指令有1个参数，为表示compartment ID的comp_id。

* 当需要返回compartment模式执行代码时，操作系统会执行该指令。
![comp_resume1](https://cloud.githubusercontent.com/assets/8860516/8345862/6e511598-1b27-11e5-8892-15c43e3a4a0e.png)
* Iso-X硬件将该指令所指定的compartment装入到CCR寄存器中，同时将PSR寄存器中的comp模式位置1。
![comp_resume2](https://cloud.githubusercontent.com/assets/8860516/8345980/d4d259ac-1b28-11e5-87dc-79b199575906.png)
