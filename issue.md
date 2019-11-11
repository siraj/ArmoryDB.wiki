The build : commit 47057fb9be68685484186059cdc4a467489c57a9 (HEAD -> dev, origin/dev)

## issue -01

when transactions are done between blocksetlttle wallet and external bitcoin-qt wallet.

```log
-WARN  - 2019-11-08 - 19:39:19.543: (/home/siraj/projects/blockchain/siraj/ArmoryDB/cppForSwig/Server.cpp:150) !!!! out of server write loop with pending message: -1
-INFO  - 2019-11-08 - 19:39:26.735: (/home/siraj/projects/blockchain/siraj/ArmoryDB/cppForSwig/ZeroConf.cpp:1777) sent inv packet
-ERROR - 2019-11-08 - 19:39:36.735: (/home/siraj/projects/blockchain/siraj/ArmoryDB/cppForSwig/ZeroConf.cpp:1791) tx broadcast timed out (send)
```

## issue -02

Blocksettle wallet does not register with ArmoryDB

```log
-INFO  - 2019-11-08 - 20:11:50.516: (/home/siraj/projects/blockchain/siraj/ArmoryDB/cppForSwig/BDM_Server.cpp:2343) unregistered bdv: cb0ab8d02387524b
```

## issue -03

random crash when building the index. 

```log
Process 17508 stopped
* thread #2, name = 'ArmoryDB', stop reason = signal SIGSEGV: invalid address (fault address: 0x40)
    frame #0: 0x00005555555e962a ArmoryDB`std::vector<unsigned char, std::allocator<unsigned char> >::size(this=0x0000000000000038) const at stl_vector.h:806
   803 	      /**  Returns the number of elements in the %vector.  */
   804 	      size_type
   805 	      size() const _GLIBCXX_NOEXCEPT
-> 806 	      { return size_type(this->_M_impl._M_finish - this->_M_impl._M_start); }
   807 	
   808 	      /**  Returns the size() of the largest possible %vector.  */
   809 	      size_type
(lldb) 

(lldb) bt
* thread #2, name = 'ArmoryDB', stop reason = signal SIGSEGV: invalid address (fault address: 0x40)
  * frame #0: 0x00005555555e962a ArmoryDB`std::vector<unsigned char, std::allocator<unsigned char> >::size(this=0x0000000000000038) const at stl_vector.h:806
    frame #1: 0x00005555555e7990 ArmoryDB`BinaryData::getSize(this=0x0000000000000038) const at BinaryData.h:122
    frame #2: 0x0000555555601317 ArmoryDB`BinaryData::getRef(this=0x0000000000000038) const at BinaryData.cpp:34
    frame #3: 0x0000555555677543 ArmoryDB`LMDBBlockDatabase::putValue(this=0x00005555560103c0, db=SPENTNESS, key=0x0000000000000020, value=0x0000000000000038) at lmdb_wrapper.cpp:895
    frame #4: 0x00005555558ab2ca ArmoryDB`operator(__closure=0x00007f909dffab38, begin=std::map<BinaryData, BinaryData, std::less<BinaryData>, std::allocator<std::pair<const BinaryData, BinaryData> > >::iterator @ 0x00007f909dffaaf0, end=std::map<BinaryData, BinaryData, std::less<BinaryData>, std::allocator<std::pair<const BinaryData, BinaryData> > >::iterator @ 0x00007f909dffaae8) at BlockchainScanner_Super.cpp:1091
    frame #5: 0x00005555558ab7fe ArmoryDB`BlockchainScanner_Super::writeSpentness(this=0x00007f90ebffdd80) at BlockchainScanner_Super.cpp:1145
    frame #6: 0x00005555558a961f ArmoryDB`operator(__closure=0x00007f904c74b208) at BlockchainScanner_Super.cpp:852
    frame #7: 0x00005555558af733 ArmoryDB`std::__invoke_impl<void, BlockchainScanner_Super::scanSpentness()::<lambda()> >((null)=__invoke_other @ 0x00007f909dffae40, __f=0x00007f904c74b208)> &&) at invoke.h:60
    frame #8: 0x00005555558aeb56 ArmoryDB`std::__invoke<BlockchainScanner_Super::scanSpentness()::<lambda()> >(__fn=0x00007f904c74b208)> &&) at invoke.h:95
    frame #9: 0x00005555558b0a62 ArmoryDB`std::thread::_Invoker<std::tuple<BlockchainScanner_Super::scanSpentness()::<lambda()> > >::_M_invoke<0>(this=0x00007f904c74b208, (null)=_Index_tuple<0> @ 0x00007f909dffae90) const at thread:244
    frame #10: 0x00005555558b08ff ArmoryDB`std::thread::_Invoker<std::tuple<BlockchainScanner_Super::scanSpentness()::<lambda()> > >::operator(this=0x00007f904c74b208)() const at thread:253
    frame #11: 0x00005555558b0816 ArmoryDB`std::thread::_State_impl<std::thread::_Invoker<std::tuple<BlockchainScanner_Super::scanSpentness()::<lambda()> > > >::_M_run(this=0x00007f904c74b200) const at thread:196
    frame #12: 0x00007ffff7ed76af libstdc++.so.6`___lldb_unnamed_symbol439$$libstdc++.so.6 + 15
    frame #13: 0x00007ffff7c59164 libpthread.so.0`start_thread(arg=<unavailable>) at pthread_create.c:486
    frame #14: 0x00007ffff7b81def libc.so.6`__GI___clone at clone.S:95
```