## Hi there 👋
Section.data
hello : d  'Hello, World!',_10
hellolength: equ _$-hello

Section .text
global _start

_start:
Mov_eax, 4
Mov ebx, 1
Mov ecx, hello
Mov edx, hellolength

int 80h
mov wax,1
Mov ebx, 0

<!--
**rockinem/Rockinem** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
