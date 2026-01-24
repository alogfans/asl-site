---
title: "标准库为什么出错了？stdc++ 符号重定义引发的问题"
date: 2024-04-17T19:57:27+08:00
tags: ["arm"]
draft: false
---

## 故障现象
某 Java 应用系统包含两个重要模块，分别是计算和 I/O 模块，这两个模块分别以 `*.so` 形式存在，主程序通过 `System.load()` 加载利用。计算模块有一段收集性能信息的代码：

```cpp
std::ifstream fin("/proc/meminfo");
std::string line;
while (getline(fin, line)) {
    std::istringstream iss(line);
    std::string key, unit; 
    uint64_t value;
    iss >> key >> value >> unit;
}
```

众所周知，`/proc/meminfo` 每一行输出有三个字段，因此 `key`、`value`、`unit` 都应该存储正确的内容。但是，在接入 I/O 模块后，只有 `key` 字段存储正确的内容，`value`、`unit` 的值均为空。

令人疑惑的是，这一段代码与 I/O 模块毫无关联（该模块不会直接接管 POSIX 调用），这种怪事是如何发生的？

## 分析过程

1. 进行实验，缩小问题的边界：
  1. 把相同逻辑代码放到 I/O 模块内部，其运行正常；
  2. 添加实验代码，发现无论是使用 `cin`、`cout` 还是 `fstream`、`sstream`，涉及数字类型时均不能正常解析，同时影响 `>>` 或 `<<` 之后的项目（如换行不正确等）；
  3. 读取 `iss` 状态为 `badbit`。按 C++ 文档所述是流中断或内部错误原因，一般较为少见。
2. 执行 `iss.exceptions(iss.badbit)` 报告 `bad_cast` 异常，定位到具体位置
```cpp
__check_facet(const _Facet* __f) {
  if (!__f)
  __throw_bad_cast();
  return *__f;
}
```
3. 发现内部的 `facet` 变量实质上就是 `std::facet`，且与 `std::locale` 高度相关。下面代码段执行第 5 行会报异常，尝试修改 `locale` 环境变量无果
```cpp
typedef char _CharT;
typedef std::char_traits<char> _Traits;
typedef std::num_put<_CharT, std::ostreambuf_iterator<_CharT, _Traits> > __num_put_type;
auto loc = std::locale("");
loc = std::locale(loc, "", std::locale::ctype);
std::has_facet<__num_put_type>(loc);
```
4. 按经验怀疑是链接或装载阶段出错。分析计算和 I/O 模块的链接模式，计算模块采用静态链接（`-static-libstdc++ -static-libgcc`）。I/O 模块无论使用静态链接还是动态链接，整个系统都不可用。
5. 结合抛出异常时的栈帧信息发现，计算模块的标准库代码调用了位于 I/O 模块内存映射区域内的数据。这表明，系统存在两个 libstd++ 实例（两套全局变量，两套符号），在查找符号时发生非预期行为。

## 解决问题 
1. 计算和 I/O 模块均使用动态链接，使用相同版本的 libstdc++，实验可解决此问题。这种环境下，无论是计算还是 I/O 模块，均使用相同的 C++ 标准库内部变量，维护输入输出状态等的一致性。这也是工程上推荐的做法。

2. 如果出于某种考虑（如部署方便等）要求使用静态链接，则计算和 I/O 模块均需使用静态链接。同时在链接参数中需增加 `-static-libstdc++ -static-libgcc -Wl,--exclude-libs,ALL`，避免向外暴露符号，即使两个模块有独立的 C++ 标准库内部变量，但不会交叉利用。

#退出时brpc老版本在arm机器上tls （thread local变量）导致的coredump

在 arm64 中， 当程序退出时，会触发brpc的 `task_group.cpp` 中的 `LOG(FATAL) << "bthread=" << g->current_tid() << " sched_to itself!"`：
```cpp
void TaskGroup::sched_to(TaskGroup** pg, TaskMeta* next_meta)  {
    TaskGroup* g = *pg;
    TaskMeta* const cur_meta = g->_cur_meta;
    if (__builtin_expect(next_meta != cur_meta, 1)) {
            g->_cur_meta = next_meta;
            // Switch tls_bls
            cur_meta->local_storage = tls_bls;
            tls_bls = next_meta->local_storage;
            // xxxx other code
            // else because of ending_sched(including pthread_task->pthread_task)
        } else {
            LOG(FATAL) << "bthread=" << g->current_tid() << " sched_to itself!";
        }
}
```

按照brpc内部逻辑，`next_meta` 和 `cur_meta` 肯定是不一样的值，但是在运行时发现他们是相同的值，导致走到了 `else` 中，造成了程序崩溃。

具体而言，一些编译器会优化 `thread_local` 的变量的读写，在同一个函数中间如果再次获取相同变量的值时，会直接从缓存的地址里面进行加载。但是如果在函数过程中间，线程发生切换（`bthread` 切换到另一个线程执行)，那么 `thread_local` 变量需要重新获当前运行线程的，而不应该使用之前的旧值。

## 解决方案
参考官方修复方案，当编译平台为arm时而针对某些编译工具，我们需要允许关闭优化。

### 修改点1：
在现有的代码基础上，修改`task_group.cpp`和`thread_local.h`两个文件，并生成一个patch 

修改使用brpc的WORKSPACE，将这个patch应用于brpc代码上。
```diff
---                                                                                              
 src/bthread/task_group.cpp | 87 ++++++++++++++++++++------------------                          
 src/butil/thread_local.h   | 80 ++++++++++++++++++++---------------                             
 2 files changed, 92 insertions(+), 75 deletions(-)                                              
                                                                                                 
diff --git a/src/bthread/task_group.cpp b/src/bthread/task_group.cpp                             
index 45e2b859..bde24a38 100644                                                                  
--- a/src/bthread/task_group.cpp                                                                 
+++ b/src/bthread/task_group.cpp                                                                 
                                                     
 #include                                                                           
@@ -54,7 +57,7 @@ const bool ALLOW_UNUSED dummy_show_per_worker_usage_in_vars =                  
     ::GFLAGS_NS::RegisterFlagValidator(&FLAGS_show_per_worker_usage_in_vars,                    
                                     pass_bool);                                                 
                                                                                                 
-__thread TaskGroup* tls_task_group = NULL;                                                      
+BAIDU_VOLATILE_THREAD_LOCAL(TaskGroup*, tls_task_group, NULL);                                  
 // Sync with TaskMeta::local_storage when a bthread is created or destroyed.                    
 // During running, the two fields may be inconsistent, use tls_bls as the                       
 // groundtruth.                                                                                 
@@ -65,7 +68,7 @@ extern void return_keytable(bthread_keytable_pool_t*, KeyTable*);              
                                                                                                 
 // [Hacky] This is a special TLS set by bthread-rpc privately... to save                        
 // overhead of creation keytable, may be removed later.                                         
-BAIDU_THREAD_LOCAL void* tls_unique_user_ptr = NULL;                                            
+BAIDU_VOLATILE_THREAD_LOCAL(void*, tls_unique_user_ptr, NULL);                                  
                                                                                                 
 const TaskStatistics EMPTY_STAT = { 0, 0 };                                                     
                                                                                                 
@@ -143,7 +146,7 @@ void TaskGroup::run_main_task() {                                            
     bvar::PassiveStatus cumulated_cputime(                                              
         get_cumulated_cputime_from_this, this);                                                 
     std::unique_ptr > > usage_bvar;                 
-                                                                                                
+                                                                                                
     TaskGroup* dummy = this;                                                                    
     bthread_t tid;                                                                              
     while (wait_task(&tid)) {                                                                   
@@ -166,16 +169,12 @@ void TaskGroup::run_main_task() {                                          
                              (name, &cumulated_cputime, 1));                                    
         }                                                                                       
     }                                                                                           
-    // stop_main_task() was called.                                                             
     // Don't forget to add elapse of last wait_task.                                            
     current_task()->stat.cputime_ns += butil::cpuwide_time_ns() - _last_run_ns;                 
 }                                                                                               
                                                                                                 
 TaskGroup::TaskGroup(TaskControl* c)                                                            
     :                                                                                           
-#ifndef NDEBUG                                                                                  
-    _sched_recursive_guard(0),                                                                  
-#endif                                                                                          
     _cur_meta(NULL)                                                                             
     , _control(c)                                                                               
     , _num_nosignal(0)                                                                          
@@ -185,11 +184,14 @@ TaskGroup::TaskGroup(TaskControl* c)                                       
     , _nswitch(0)                                                                               
     , _last_context_remained(NULL)                                                              
     , _last_context_remained_arg(NULL)                                                          
-    , _pl(NULL)                                                                                 
+    , _pl(NULL)                                                                                 
     , _main_stack(NULL)                                                                         
     , _main_tid(0)                                                                              
     , _remote_num_nosignal(0)                                                                   
     , _remote_nsignaled(0)                                                                      
+#ifndef NDEBUG                                                                                  
+    , _sched_recursive_guard(0)                                                                 
+#endif                                                                                          
 {                                                                                               
     _steal_seed = butil::fast_rand();                                                           
     _steal_offset = OFFSET_TABLE[_steal_seed % ARRAY_SIZE(OFFSET_TABLE)];                       
@@ -272,7 +274,7 @@ void TaskGroup::task_runner(intptr_t skip_remained) {                        
         // user function is never called, the variables will be unchanged                       
         // however they'd better reflect failures because the task is stopped                   
         // abnormally.                                                                          
-                                                                                                
+                                                                                                
         // Meta and identifier of the task is persistent in this run.                           
         TaskMeta* const m = g->_cur_meta;                                                       
                                                                                                 
@@ -283,25 +285,25 @@ void TaskGroup::task_runner(intptr_t skip_remained) {                      
             g->_control->exposed_pending_time() <<                                              
                 (butil::cpuwide_time_ns() - m->cpuwide_start_ns) / 1000L;                       
         }                                                                                       
-                                                                                                
+                                                                                                
         // Not catch exceptions except ExitException which is for implementing                  
-        // bthread_exit(). User code is intended to crash when an exception is                  
-        // not caught explicitly. This is consistent with other threading                       
+        // bthread_exit(). User code is intended to crash when an exception is                  
+        // not caught explicitly. This is consistent with other threading                       
         // libraries.                                                                           
         void* thread_return;                                                                    
         try {                                                                                   
             thread_return = m->fn(m->arg);                                                      
         } catch (ExitException& e) {                                                            
             thread_return = e.value();                                                          
-        }                                                                                       
-                                                                                                
+        }                                                                                       
+                                                                                                
         // Group is probably changed                                                            
-        g = tls_task_group;                                                                     
+        g =  BAIDU_GET_VOLATILE_THREAD_LOCAL(tls_task_group);                                   
                                                                                                 
         // TODO: Save thread_return                                                             
         (void)thread_return;                                                                    
                                                                                                 
-        // Logging must be done before returning the keytable, since the logging lib            
+        // Logging must be done before returning the keytable, since the logging lib            
         // use bthread local storage internally, or will cause memory leak.                     
         // FIXME: the time from quiting fn to here is not counted into cputime                  
         if (m->attr.flags & BTHREAD_LOG_START_AND_FINISH) {                                     
@@ -319,7 +321,7 @@ void TaskGroup::task_runner(intptr_t skip_remained) {                        
             tls_bls.keytable = NULL;                                                            
             m->local_storage.keytable = NULL; // optional                                       
         }                                                                                       
-                                                                                                
+                                                                                                
         // Increase the version and wake up all joiners, if resulting version                   
         // is 0, change it to 1 to make bthread_t never be 0. Any access                        
         // or join to the bthread after changing version will be rejected.                      
@@ -335,9 +337,9 @@ void TaskGroup::task_runner(intptr_t skip_remained) {                        
         g->_control->_nbthreads << -1;                                                          
         g->set_remained(TaskGroup::_release_last_context, m);                                   
         ending_sched(&g);                                                                       
-                                                                                                
+                                                                                                
     } while (g->_cur_meta->tid != g->_main_tid);                                                
-                                                                                                
+                                                                                                
     // Was called from a pthread and we don't have BTHREAD_STACKTYPE_PTHREAD                    
     // tasks to run, quit for more tasks.                                                       
 }                                                                                               
@@ -588,7 +590,7 @@ void TaskGroup::sched_to(TaskGroup** pg, TaskMeta* next_meta) {              
         cur_meta->local_storage = tls_bls;                                                      
         tls_bls = next_meta->local_storage;                                                     
                                                                                                 
-        // Logging must be done after switching the local storage, since the logging lib        
+        // Logging must be done after switching the local storage, since the logging lib        
         // use bthread local storage internally, or will cause memory leak.                     
         if ((cur_meta->attr.flags & BTHREAD_LOG_CONTEXT_SWITCH) ||                              
             (next_meta->attr.flags & BTHREAD_LOG_CONTEXT_SWITCH)) {                             
@@ -600,7 +602,7 @@ void TaskGroup::sched_to(TaskGroup** pg, TaskMeta* next_meta) {              
             if (next_meta->stack != cur_meta->stack) {                                          
                 jump_stack(cur_meta->stack, next_meta->stack);                                  
                 // probably went to another group, need to assign g again.                      
-                g = tls_task_group;                                                             
+                g = BAIDU_GET_VOLATILE_THREAD_LOCAL(tls_task_group);                            
             }                                                                                   
 #ifndef NDEBUG                                                                                  
             else {                                                                              
@@ -619,12 +621,13 @@ void TaskGroup::sched_to(TaskGroup** pg, TaskMeta* next_meta) {            
         RemainedFn fn = g->_last_context_remained;                                              
         g->_last_context_remained = NULL;                                                       
         fn(g->_last_context_remained_arg);                                                      
-        g = tls_task_group;                                                                     
+        g = BAIDU_GET_VOLATILE_THREAD_LOCAL(tls_task_group);                                    
     }                                                                                           
                                                                                                 
     // Restore errno                                                                            
     errno = saved_errno;                                                                        
-    tls_unique_user_ptr = saved_unique_user_ptr;                                                
+    // tls_unique_user_ptr probably changed.                                                    
+    BAIDU_SET_VOLATILE_THREAD_LOCAL(tls_unique_user_ptr, saved_unique_user_ptr);                
                                                                                                 
 #ifndef NDEBUG                                                                                  
     --g->_sched_recursive_guard;                                                                
@@ -738,7 +741,7 @@ void TaskGroup::_add_sleep_event(void* void_args) {                          
     // will be gone.                                                                            
     SleepArgs e = *static_cast(void_args);                                          
     TaskGroup* g = e.group;                                                                     
-                                                                                                
+                                                                                                
     TimerThread::TaskId sleep_id;                                                               
     sleep_id = get_global_timer_thread()->schedule(                                             
         ready_to_run_from_timer_thread, void_args,                                              
@@ -749,7 +752,7 @@ void TaskGroup::_add_sleep_event(void* void_args) {                          
         g->ready_to_run(e.tid);                                                                 
         return;                                                                                 
     }                                                                                           
-                                                                                                
+                                                                                                
     // Set TaskMeta::current_sleep which is for interruption.                                   
     const uint32_t given_ver = get_version(e.tid);                                              
     {                                                                                           
@@ -928,7 +931,7 @@ void print_task(std::ostream& os, bthread_t tid) {                           
            << "\narg=" << (void*)arg                                                            
            << "\nattr={stack_type=" << attr.stack_type                                          
            << " flags=" << attr.flags                                                           
-           << " keytable_pool=" << attr.keytable_pool                                           
+           << " keytable_pool=" << attr.keytable_pool                                           
            << "}\nhas_tls=" << has_tls                                                          
            << "\nuptime_ns=" << butil::cpuwide_time_ns() - cpuwide_start_ns                     
            << "\ncputime_ns=" << stat.cputime_ns                                                
diff --git a/src/butil/thread_local.h b/src/butil/thread_local.h                                 
index fc8bdf2c..a3cb1ff0 100644                                                                  
--- a/src/butil/thread_local.h                                                                   
+++ b/src/butil/thread_local.h                                                                   
                                                                         
                                                                                                 
-// Author: Ge,Jun (gejun@baidu.com)                                                             
 // Date: Mon. Nov 7 14:47:36 CST 2011                                                           
                                                                                                 
 #ifndef BUTIL_THREAD_LOCAL_H                                                                    
@@ -22,28 +24,41 @@                                                                              
 #include                   // NULL                                                     
 #include "butil/macros.h"                                                                       
                                                                                                 
-// Provide thread_local keyword (for primitive types) before C++11                              
-// DEPRECATED: define this keyword before C++11 might make the variable ABI                     
-// incompatible between C++11 and C++03                                                         
-#if !defined(thread_local) &&                                           \                       
-    (__cplusplus < 201103L ||                                           \                       
-     (__GNUC__ * 10000 + __GNUC_MINOR__ * 100 + __GNUC_PATCHLEVEL__) < 40800)                   
-// GCC supports thread_local keyword of C++11 since 4.8.0                                       
-#ifdef _MSC_VER                                                                                 
-// WARNING: don't use this macro in C++03                                                       
-#define thread_local __declspec(thread)                                                         
-#else                                                                                           
-// WARNING: don't use this macro in C++03                                                       
-#define thread_local __thread                                                                   
-#endif  // _MSC_VER                                                                             
-#endif                                                                                          
-                                                                                                
 #ifdef _MSC_VER                                                                                 
 #define BAIDU_THREAD_LOCAL __declspec(thread)                                                   
 #else                                                                                           
 #define BAIDU_THREAD_LOCAL __thread                                                             
 #endif  // _MSC_VER                                                                             
                                                                                                 
+#define BAIDU_VOLATILE_THREAD_LOCAL(type, var_name, default_value)             \                
+  BAIDU_THREAD_LOCAL type var_name = default_value;                            \                
+  static __attribute__((noinline, unused)) type get_##var_name(void) {         \                
+    asm volatile("");                                                          \                
+    return var_name;                                                           \                
+  }                                                                            \                
+  static __attribute__((noinline, unused)) type *get_ptr_##var_name(void) {    \                
+    type *ptr = &var_name;                                                     \                
+    asm volatile("" : "+rm"(ptr));                                             \                
+    return ptr;                                                                \                
+  }                                                                            \                
+  static __attribute__((noinline, unused)) void set_##var_name(type v) {       \                
+    asm volatile("");                                                          \                
+    var_name = v;                                                              \                
+  }                                                                                             
+                                                                                                
+#if (defined (__aarch64__) && defined (__GNUC__)) || defined(__clang__)                         
+// GNU compiler under aarch and Clang compiler is incorrectly caching the                       
+// address of thread_local variables across a suspend-point. The following                      
+// macros used to disable the volatile thread local access optimization.                        
+#define BAIDU_GET_VOLATILE_THREAD_LOCAL(var_name) get_##var_name()                              
+#define BAIDU_GET_PTR_VOLATILE_THREAD_LOCAL(var_name) get_ptr_##var_name()                      
+#define BAIDU_SET_VOLATILE_THREAD_LOCAL(var_name, value) set_##var_name(value)                  
+#else                                                                                           
+#define BAIDU_GET_VOLATILE_THREAD_LOCAL(var_name) var_name                                      
+#define BAIDU_GET_PTR_VOLATILE_THREAD_LOCAL(var_name) &##var_name                               
+#define BAIDU_SET_VOLATILE_THREAD_LOCAL(var_name, value) var_name = value                       
+#endif                                                                                          
+                                                                                                
 namespace butil {                                                                               
                                                                                                 
 // Get a thread-local object typed T. The object will be default-constructed                    
@@ -55,9 +70,8 @@ template  inline T* get_thread_local();                            
 // thread, fn will be called at program termination. Calling sequence is LIFO:                  
 // last registered function will be called first. Duplication of functions                      
 // are not checked. This function is often used for releasing thread-local                      
-// resources declared with __thread (or thread_local defined in                                 
-// butil/thread_local.h) which is much faster than pthread_getspecific or                       
-// boost::thread_specific_ptr.                                                                  
+// resources declared with __thread which is much faster than                                   
+// pthread_getspecific or boost::thread_specific_ptr.                                           
 // Returns 0 on success, -1 otherwise and errno is set.                                         
 int thread_atexit(void (*fn)());                                                                
 int thread_atexit(void (*fn)(void*), void* arg);                                                
--                                                                                               
2.23.0 
```   
### 修改点2：
除了修改了文件，编译参数也有所修改在brpc编译的thirdparties/brpc/arm64.patch 中，添加了以下编译参数
```diff
-+        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fno-gcse")                               
++        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fno-gcse -fno-cse-follow-jumps -fno-move-loop-invariants")   
```

## 参考资料
- 参考官方修复方案： https://github.com/apache/brpc/pull/2156/files
- 类似问题： https://github.com/apache/brpc/issues/845 

