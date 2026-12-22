# KAPTUE TALOM LAËL ELISÉE

**Self-taught programmer | Software architecture is power | Student at the National Superior Polytechnic School of Yaounde | Low-Level dev enthusiats | Too hard ? We care ? | Just enjoying programming | Data-oriented design | GPU programming | Clean architecture | Metaprogramming is dark magic | Think out of the box, or assume the box don't exist | System programming | Optimization fan | Casey Muratori critic | Illuminated by software design | Lover of mathematically correct code | AI is too fast for my own sake | Obsessed learner | Rigor is the real money**
 
* [github.com/Gesee-y](https://github.com/Gesee-y)


*Yaoundé, Cameroon | Open to International Relocation & Remote Internships*

## About me

I'm a self-taught programmer with a passion for low-level development. I'm currently a student at the National School of Engineering Yaounde, where I'm learning softs skills as I wanted to have a broader understanding of the current software industry. That's why I'm actually in the Digital Humanity course.

So I started programming at 15 years old. Me playing undertale's fangame, seeing teenagers like me programming such good games inspired me to do the same, so I embarked in that crazy journey that's programming. 

## Skills

- **Programming Languages**: Julia, Nim, Rust, C, C++, Python, JavaScript, R, Lua, Typescript
- **Software architecture**: Able to design and implement architecture that best suits a project requirement, believer that clean abstraction is power.
- **Tools**: Git, Godot 4, Gamemaker, Docker, Node.js, etc.

## Achievements

**Cruise (Nim): A Game Engine Kernel**

*[Main Repository](https://github.com/Gesee-y/Cruise/tree/undertale-engine) | [ECS Engine](https://github.com/Gesee-y/Cruise/tree/undertale-engine/src/ecs) | [Plugin System](https://github.com/Gesee-y/Cruise/tree/undertale-engine/src/plugins) | [GPGPU Backend](https://github.com/Gesee-y/Cruise/tree/undertale-engine/src/gpuarrays)*


This project is a game engine kernel written in Nim. Made to be what I conceptualized as a perfect game engine. It offers building blocks to build a game engine without going to the hell of low-level magic.
The architecture was designed to be able to host other architecture without restricting them.
I wrote more about it [here](https://github.com/Gesee-y/Cruise/tree/undertale-engine/docs/A-perfect-game-engine.md)

The engine features:

- **Dual-DAG Architecture** were game systems are modelled as vertices and dependency/resources access as edges. Through *runtime borrow checking*, safe access is guaranteed even in a wild and interrupted multithreaded environment.
- **ECS**: A fragment vector based ECS storage allowing to mimick archetypes and sparse sets behaviors through storage organization, flexibility is achieved through abstract queries, inspired from relational database (views and more). This is a high performance data oriented ECS powered by Nim metaprogramming to allows the best performances. 
- **Event System**: Based on a stateful processing pipeline, allowing runtime state composition, reactive programming and without sacrifing efficiency.
- **File Watcher**: Allowing react to changes to files while keeping a virtual representaion of the File System for editors and to allows diffing as fallback.
- **Implemented GPGPU Array**: Abstracting GPU internals through a memory-safe interface, allowing parallelized vectorized operations without sacrificing a drop of ergonimics.
- **Abstract window manager**: Allowing to switch between windowing API to make portable GUI apps without being locked with some dependency that may breaks in the future, you thank me when Wayland breaks on a distro.
- **Abstract renderer**: Following the same philosophy as window manager, allowing to switch between rendering API with small to no changes in the code. Made 
- **Goodies**: Some small other niceties such as a benchmarking tool, vector space representation (to treat colors and position the same way), Projective Geometric Algebra library with type safety, Temporary Storage with Time-To-Live, Abstract linear algebra library (bring the types, we bring the maths), a CLI and more.

**CVM (Nimony/Nim 3): Cruise Virtual Machine**

*[Repository](https://github.com/Gesee-y/Cruise/tree/undertale-engine/src/CVM)*

This project is a shader virtual machine built to eliminate shader compilation stutters.
Built with Nimony (Early Nim 3), it compile Nim code into a homemade IR that is checked for compatibility with GPU devices and compile them to a homemade bytecode. That bytecode is then fed into a VM running on GPU to execute shader programs.
The compiler starts with building the IR then do the semantic pass, then the term rewriting pass (through a graph + rules and guards) and finally the codegen pass. It can also translate Nim code into GLSL 3.3 and OpenCL 1.2, allowing to use Nim all the way down the rendering pipeline.

This project allows to swap shaders, add them without state changes nor the usual stutter and loading screens games usually accustomed us to.
Currently supporting OpenCL and OpenGL.

**Low-Level & Runtime Optimization Ecosystem (Julia)**

*[Arceus.jl](https://github.com/Gesee-y/Arceus.jl) | [Outdoors.jl](https://github.com/Gesee-y/Outdoors.jl) | [WavesFlow.jl](https://github.com/Gesee-y/WavesFlow.jl) | [FunctionPooling.jl](https://github.com/Gesee-y/FunctionPooling.jl)*


- **JIT Memory Pooling:** Resolved severe JIT runtime memory allocation overhead by constructing a method-overriding recycling engine (`FunctionPooling`), shrinking dynamic function memory footprint from **55.5 MB down to 9.9 MB** for 1,000 tasks.
- **Arceus Hardware Traits ($O(1)$):** Implemented a trait-matching and decision engine utilizing **Magic Bitboards** and processor-native bit extraction instructions (`PEXT`/`BMI2`), speeding up structural lookup speeds.
- **Audio & Windowing Core:** Authored `WavesFlow.jl`, a zero-latency multi-threaded audio engine using lock-free circular buffers and a producer-consumer cycle. And `Outdoors.jl`, an OS-agnostic windowing/input microkernel interface used to allow users to add switch backends without important modification to their code.
- **2D Animation system**: Based on a layered architecture where smaller pieces (keyframes, animation frames) compose into higher level structure (animation player, blend tree, etc.) allowing peak extensibility while being easy to understand (just understand what you use)
- **Mathematic Library**: Not the fanciest thing in Julia, but I enjoyed making a tiny 2D/3D gemedev math library
- **Niceties**: Small libs that are often useful, FixedPoint Numbers, Dual Numbers, StaticArrays, Hibitsets, FragmentArrays, plugins for my game engines and more.

**xxxxtale Engine (Godot / GDScript)**

*[xxxxtale Project](https://github.com/Gesee-y/xxxxtale-engine)*

* **Data-Driven Framework (xxxxtale):** Architected an engine framework separating engine logic from game assets using pure composition and fully serialized resources (CSV parsers), which successfully powered 3 published standalone community games.
* **Custom Custom DSL & Physics:** Designed a custom Domain Specific Language (DSL) parser for script-triggered text events and rolled out a specialized, custom 2D collision system to bypass default engine which suffered from excessive tunneling when bullets of the arena where moving too fast (nothing fancy, just me optimizing my engine with the knowledge of a 15 y/o and high-school maths).

## OPEN SOURCE CONTRIBUTION

* **Contributor to the Nimony compiler**: Fixed several bugs such as bad structural typing, improving memory safety for **nil** types with better constraints checks, designed and implemented general purpose vectors and broadcasting for the standard library.

* **[Optional Borrow checker](https://github.com/Gesee-y/CBorrowing)**: Built an optional borrow checker for Nimony through **compiler plugins**, ensuring the same level of safety as rust. Built on a query first architecture (the system query informations on variable to perform checks), it efficiently do **Non Lexical Lifetimes** and handle **Partial Borrow** (borrowing a field of an object and stille be able to use other fields)

* **[Static OOP for Nim 2](https://github.com/Gesee-y/Nim-OOP)**: Implemented static OOP through Nim's macro, it uses proc name mangling and an hidden field to recognize his methods. The memory layout of the types allows easy upcasting but make downcasting more dangerous. Allows inheritance and more!

## WORKFLOW

Inspired from my contributions to Nimony, I greatly improved my workflow:

- Prototyping first to make a functional version of the program
- Make tons of tests to push it to it's limits
- Failing tests become issues
- Each issue is fixed in a Pull Request
- Pull request sleeps some time and then I review them later and merge them
- Then stress test again and make issues

## EDUCATION & ACADEMIC ACHIEVEMENTS

**National Superior School Engineering of Yaounde (ENSPY), Cameroon**

*Master of Engineering (5-Year Program)* | Expected Graduation: 2030

* **Current Core Focus:** Computer Architecture, Mathematical Statistics, Linear Algebra, Marketing, General Economics, Applied Law.

**International Mathematical Modeling Challenge (IMMC)**

*Cameroon National Team Representative | [Our work](https://github.com/Gesee-y/IMMC2025.jl)*

* Competed globally in applied mathematics. Was about the scheduling of a global sport competition. Not quite happy with our result but yeah.

---

## HOBBIES & INTERESTS
  
* Competitive Basketball, Game Music Composition, Horror Narrative Framework Design.

## Current situation

A jobless 18 y/o struggling to find love because he is too lazy (sorry lady, but gotta rest more), actively learning to enable better opportunities.
Would be glad to do internship, mentorship, anything with "-ship" that may give me extra bucks (in a professional sense obviously).
