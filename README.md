# some-cs-fundamentals

A deliberately simplified three-layer computing stack: virtual hardware, compiler, and operating systembuilt as a learning project.

`fatherboard` intentionally leaves out hardware details such as L1 caches, RAM latency, and multicore execution so the core mechanics of compilation and OS design stay visible.

## Authorship

| Layer | Directory | Author | Scope |
| :--- | :--- | :--- | :--- |
| **OS & Apps** | `/koreOS` | `@kiki-phong` | Operating system and userland programs written in Mitosis |
| **Compiler** | `/mitosis` | `@y-phong` | Python-like language and compiler targeting Fatherboard |
| **Hardware** | `/fatherboard` | `@y-phong` | Virtual CPU, memory, and basic I/O simulator |
