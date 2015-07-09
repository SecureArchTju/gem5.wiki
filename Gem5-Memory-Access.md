### Minor::Pipeline::evaluate

<pre>
void
Pipeline::evaluate()
{
    /* Note that it's important to evaluate the stages in order to allow
     *  'immediate', 0-time-offset TimeBuffer activity to be visible from
     *  later stages to earlier ones in the same cycle */
    execute.evaluate();
    decode.evaluate();
    fetch2.evaluate();
    fetch1.evaluate();

    ……
    /* Update the time buffers after the stages */
    f1ToF2.evaluate();
    f2ToF1.evaluate();
    f2ToD.evaluate();
    dToE.evaluate();
    eToF1.evaluate();
    ……
}
</pre>

### Fetching's call stack
<pre>
Ticked::ClockEvent::process
Minor::Pipeline::evaluate
Minor::Fetch1::evaluate
Minor::Fetch1::fetchLine
ArmISA::TLB::translateTiming
ArmISA::TLB::translateComplete
ArmISA::TLB::translateFs
ArmISA::TLB::getResultTe
ArmISA::TLB::getTE
ArmISA::TLB::lookup
</pre>

### Fetch1::fetchLine
<pre>
void
Fetch1::fetchLine()
{
    ……
    Addr aligned_pc = pc.instAddr() & ~((Addr) lineSnap - 1);
    
    ……
    /* Submit the translation request.  The response will come
     *  through finish/markDelayed on this request as it bears
     *  the Translation interface */
    cpu.threads[request->id.threadId]->itb->translateTiming(
        &request->request,
        cpu.getContext(request->id.threadId),
        request, BaseTLB::Execute);
    ……
}
</pre>

### Decoding's call stack
<pre>
void
Fetch1::fetchLine()
{
    ……
    Addr aligned_pc = pc.instAddr() & ~((Addr) lineSnap - 1);
    
    ……
    /* Submit the translation request.  The response will come
     *  through finish/markDelayed on this request as it bears
     *  the Translation interface */
    cpu.threads[request->id.threadId]->itb->translateTiming(
        &request->request,
        cpu.getContext(request->id.threadId),
        request, BaseTLB::Execute);
    ……
}
</pre>

### Memory Access Request
<pre>
Ticked::ClockEvent::process
Minor::Pipeline::evaluate
Minor::Execute::evaluate
Minor::Execute::commit
Minor::Execute::commitInst
Minor::Execute::executeMemRefInst
ArmISAInst::LOAD_IMM_AY_PN::initiateAcc
readMemTiming<ExecContext, unsigned int>
Minor::ExecContext::readMem (or WriteMem)
Minor::LSQ::pushRequest
</pre>

### Address Translation
<pre>
Ticked::ClockEvent::process
Minor::Pipeline::evaluate
Minor::Execute::evaluate
Minor::Execute::commit
Minor::Execute::commitInst
Minor::Execute::executeMemRefInst
ArmISAInst::LOAD_IMM_AY_PN_SN_UN_WN_SZ4::initiateAcc
readMemTiming<ExecContext, unsigned int>
Minor::ExecContext::readMem (WriteMem)
Minor::LSQ::pushRequest
Minor::LSQ::SingleDataRequest::startAddrTranslation
ArmISA::TLB::translateTiming
ArmISA::TLB::translateComplete
ArmISA::TLB::translateFs
ArmISA::TLB::getResultTe
ArmISA::TLB::getTE
</pre>

### TLB::getTE
<pre>
Fault
TLB::getTE(TlbEntry **te, RequestPtr req, ThreadContext *tc, Mode mode,
        Translation *translation, bool timing, bool functional,
        bool is_secure, TLB::ArmTranslationType tranType)
{
    bool is_fetch = (mode == Execute);
    bool is_write = (mode == Write);

    Addr vaddr_tainted = req->getVaddr();
    Addr vaddr = 0;
    ExceptionLevel target_el = aarch64 ? aarch64EL : EL1;
    if (aarch64) {
        vaddr = purifyTaggedAddr(vaddr_tainted, tc, target_el, ttbcr);
    } else {
        vaddr = vaddr_tainted;
    }
    *te = lookup(vaddr, asid, vmid, isHyp, is_secure, false, false, target_el);
    if (*te == NULL) {
        
        Fault fault;
        fault = tableWalker->walk(req, tc, asid, vmid, isHyp, mode,
                                  translation, timing, functional, is_secure,
                                  tranType);
        // for timing mode, return and wait for table walk,
        if (timing || fault != NoFault) {
            return fault;
        }
        ……
        *te = lookup(vaddr, asid, vmid, isHyp, is_secure, false, false, target_el);
         ……
     }
    return NoFault;
}
</pre>

### Send request to slave port
<pre>
Ticked::ClockEvent::process
Minor::Pipeline::evaluate
Minor::Execute::evaluate
Minor::Execute::commit
Minor::Execute::commitInst
Minor::Execute::executeMemRefInst
ArmISAInst::LOAD_IMM_AY_PN_SN_UN_WN_SZ4::initiateAcc
readMemTiming
Minor::ExecContext::readMem  (WriteMem)
Minor::LSQ::pushRequest
Minor::LSQ::SingleDataRequest::startAddrTranslation
ArmISA::TLB::translateTiming
ArmISA::TLB::translateComplete
Minor::LSQ::SingleDataRequest::finish
Minor::LSQ::tryToSendToTransfers 
Minor::LSQ::tryToSend 
MasterPort::sendTimingReq
</pre>
