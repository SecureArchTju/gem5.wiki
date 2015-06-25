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

### cpage_map
该指令有4个参数，分别为表示compartment ID的comp_id，表示虚拟地址的virt_addr，表示物理地址的phys_addr以及内存页状态位的page_permission_bits。

### comp_enter

### comp_attest
