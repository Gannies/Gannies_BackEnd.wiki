![화면 캡처 2024-10-05 095855](https://github.com/user-attachments/assets/08cfad08-4bf8-42b2-8c5f-4e8cca3acd97)

```
> nurse-center_be@0.0.1 build
> nest build


<--- Last few GCs --->

[2780:0x7480000]    17742 ms: Scavenge 474.8 (486.6) -> 473.2 (486.6) MB, pooled: 0 MB, 1.32 / 0.00 ms  (average mu = 0.533, current mu = 0.481) allocation failure;
[2780:0x7480000]    17764 ms: Scavenge 474.9 (486.6) -> 473.5 (486.9) MB, pooled: 0 MB, 2.05 / 0.00 ms  (average mu = 0.533, current mu = 0.481) allocation failure;
[2780:0x7480000]    17780 ms: Scavenge 475.2 (486.9) -> 473.5 (491.1) MB, pooled: 0 MB, 3.51 / 0.00 ms  (average mu = 0.533, current mu = 0.481) allocation failure;


<--- JS stacktrace --->

FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory
----- Native stack trace -----

 1: 0xe17ec6 node::OOMErrorHandler(char const*, v8::OOMDetails const&) [node]
 2: 0x123b8c0 v8::Utils::ReportOOMFailure(v8::internal::Isolate*, char const*, v8::OOMDetails const&) [node]
 3: 0x123bb97 v8::internal::V8::FatalProcessOutOfMemory(v8::internal::Isolate*, char const*, v8::OOMDetails const&) [node]
 4: 0x14696c5  [node]
 5: 0x1482f39 v8::internal::Heap::CollectGarbage(v8::internal::AllocationSpace, v8::internal::GarbageCollectionReason, v8::GCCallbackFlags) [node]
 6: 0x1457608 v8::internal::HeapAllocator::AllocateRawWithLightRetrySlowPath(int, v8::internal::AllocationType, v8::internal::AllocationOrigin, v8::internal::AllocationAlignment) [node]
 7: 0x1458535 v8::internal::HeapAllocator::AllocateRawWithRetryOrFailSlowPath(int, v8::internal::AllocationType, v8::internal::AllocationOrigin, v8::internal::AllocationAlignment) [node]
 8: 0x143120e v8::internal::Factory::NewFillerObject(int, v8::internal::AllocationAlignment, v8::internal::AllocationType, v8::internal::AllocationOrigin) [node]
 9: 0x189239c v8::internal::Runtime_AllocateInYoungGeneration(int, unsigned long*, v8::internal::Isolate*) [node]
10: 0x1dec476  [node]
```