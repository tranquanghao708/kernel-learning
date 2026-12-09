# Kernel : `fork()`

<table>
<tr>
<td>

**mục lục**

- 1.Introduction to Process Creation
  - 1.1. Process Creation là gì?
  - 1.2. Vai trò của `fork()` trong Unix/Linux
  - 1.3. Process vs. Thread
  - 1.4. Parent Process và Child Process
  - 1.5. Process Creation Lifecycle
  - 1.6. Tổng quan về cơ chế `fork()` trong Linux Kernel

- 2.Process Architecture in Linux Kernel
  - 2.1. Process Representation trong Kernel
  - 2.2. Cấu trúc `task_struct`
  - 2.3. Process ID (PID) và Thread ID (TID)
  - 2.4. Process Descriptor và Task Management
  - 2.5. Process State và State Transitions
  - 2.6. Quan hệ Parent–Child trong Kernel
  - 2.7. Process Tree và Process Hierarchy

- 3.`fork()` System Call
  - 3.1. POSIX `fork()` Interface
  - 3.2. Function Prototype và Parameters
  - 3.3. Return Values
  - 3.4. System Call Entry
  - 3.5. `fork()` và Linux System Call Implementation
  - 3.6. `clone()` và `clone3()` 
  - 3.7. Quan hệ giữa `fork()`, `clone()` và `vfork()`

- 4.Kernel-Level Process Creation
  - 4.1. Tổng quan quá trình tạo Child Process
  - 4.2. System Call Dispatch
  - 4.3. `kernel_clone()`
  - 4.4. `copy_process()`
  - 4.5. Khởi tạo `task_struct` mới
  - 4.6. Cấp phát PID và quản lý PID Namespace
  - 4.7. Thiết lập Parent–Child Relationship
  - 4.8. Khởi tạo Kernel Stack
  - 4.9. Thiết lập CPU Register Context
  - 4.10. Đưa Child Process vào Scheduler

- 5.Memory Management During `fork()`
  - 5.1. Address Space và `mm_struct`
  - 5.2. Virtual Memory Areas (VMA)
  - 5.3. `dup_mm()` và `dup_mmap()`
  - 5.4. Sao chép Memory Mapping
  - 5.5. Page Table và Page Table Entries
  - 5.6. Physical Memory Sharing
  - 5.7. Copy-on-Write (COW)
  - 5.8. Write Protection và Page Fault
  - 5.9. Cơ chế xử lý COW khi ghi dữ liệu
  - 5.10. Anonymous Memory và File-backed Memory
  - 5.11. `MAP_PRIVATE` và `MAP_SHARED` khi `fork()`
  - 5.12. Chi phí bộ nhớ và hiệu năng của `fork()`

- 6.File Descriptor Management
  - 6.1. File Descriptor Table
  - 6.2. `files_struct`
  - 6.3. `copy_files()`
  - 6.4. File Descriptor Inheritance
  - 6.5. Open File Description và `struct file`
  - 6.6. File Offset Sharing
  - 6.7. File Status Flags và Descriptor Flags
  - 6.8. File Descriptor Lifecycle giữa Parent và Child
  - 6.9. Pipe và IPC sau `fork()`

- 7.Other Resource Inheritance
  - 7.1. Signal Dispositions
  - 7.2. Signal Mask
  - 7.3. Credentials và User Identity
  - 7.4. Current Working Directory
  - 7.5. Root Directory và Filesystem Context
  - 7.6. Resource Limits (`rlimit`)
  - 7.7. Namespaces
  - 7.8. Các tài nguyên không được kế thừa hoặc được thiết lập lại

- 8.Scheduling and Execution
  - 8.1. Child Process Initial State
  - 8.2. Scheduler và Run Queue
  - 8.3. Context Switching
  - 8.4. Parent và Child Execution Order
  - 8.5. CPU Register State sau `fork()`
  - 8.6. Return Value trong Parent và Child
  - 8.7. Process Scheduling và Concurrency

</td>
<td>

- 9.Process Termination and Reaping
  - 9.1. Process Exit
  - 9.2. `exit()` và `exit_group()`
  - 9.3. `do_exit()`
  - 9.4. Parent Process và `wait()` / `waitpid()`
  - 9.5. Zombie Process
  - 9.6. Orphan Process
  - 9.7. PID Reclamation
  - 9.8. Process Resource Cleanup

- 10.Error Handling and Limitations
  - 10.1. `fork()` Failure Conditions
  - 10.2. `EAGAIN` và Process Limits
  - 10.3. `ENOMEM` và Memory Allocation Failure
  - 10.4. PID Limits và `RLIMIT_NPROC`
  - 10.5. Kernel Resource Constraints
  - 10.6. Fork Bomb và Resource Exhaustion
  - 10.7. Error Handling trong Userspace

- 11.`fork()` and `execve()` Interaction
  - 11.1. Process Creation và Program Execution
  - 11.2. `fork()` → `execve()` Workflow
  - 11.3. Address Space Replacement
  - 11.4. ELF Loading
  - 11.5. Memory Mapping sau `execve()`
  - 11.6. File Descriptor Inheritance qua `execve()`
  - 11.7. `FD_CLOEXEC` và `O_CLOEXEC`
  - 11.8. Process Debugging với `fork()` và `execve()`

- 12.Kernel Source Code Analysis
  - 12.1. Linux Kernel Source Tree
  - 12.2. `kernel/fork.c`
  - 12.3. `kernel_clone()`
  - 12.4. `copy_process()`
  - 12.5. `dup_mm()` và `dup_mmap()`
  - 12.6. `copy_files()`
  - 12.7. `copy_sighand()` và `copy_signal()`
  - 12.8. `wake_up_new_task()`
  - 12.9. Call Graph của quá trình `fork()`
  - 12.10. Kernel Source Code Walkthrough

- 13.Practical Analysis and Experiments
  - 13.1. Xây dựng chương trình C sử dụng `fork()`
  - 13.2. Quan sát PID và PPID
  - 13.3. Quan sát Address Space trước và sau `fork()`
  - 13.4. Thực nghiệm Copy-on-Write
  - 13.5. Phân tích Page Fault
  - 13.6. Theo dõi System Call bằng `strace`
  - 13.7. Phân tích bằng GDB và Pwndbg
  - 13.8. Quan sát Process Tree
  - 13.9. Phân tích bằng `/proc/[pid]/`
  - 13.10. Theo dõi Kernel Function bằng `ftrace` / `bpftrace`

- 14.Security and Performance Considerations
  - 14.1. Security Boundaries giữa Parent và Child
  - 14.2. Memory Isolation
  - 14.3. COW và các vấn đề bảo mật
  - 14.4. Fork-related Resource Exhaustion
  - 14.5. Performance Overhead
  - 14.6. Fork Optimization trong Linux
  - 14.7. Các vấn đề liên quan đến Multithreaded Process

- 15.References and Further Reading
  - 15.1. Linux Kernel Documentation
  - 15.2. Linux Kernel Source Code
  - 15.3. POSIX Specification
  - 15.4. The Linux Programming Interface
  - 15.5. Linux Kernel Development
  - 15.6. Experimental Notes and References

</td>
</tr>
</table>

---