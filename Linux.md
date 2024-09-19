# Introduction
>All Linux OS are based on unix OS. as follow same architecture.

>First Author- Linus Torvalds.

> Why Linux -  Fast, secure, light-weight

***
> ## Linux Vs Windows:

  * Windows comes with license (price), linux is free, open source
  * W-No many customization options present, L-Lots of linux options available in the market
  * W-Easy to get vulnerable, malware threats and L-Virus can't easily break the kernal.

### Linux Distrubution
> Linux: There are many different Linux distributions with various configurations, making it harder to write malware that can affect all Linux systems at once.

> Windows: Since most systems use a standardized version of Windows, it’s easier for malware to be written in a way that affects a broad range of systems.

### Security Focus in Design:
> Linux: Many Linux distributions (especially server-oriented ones) have security built into their core philosophy. Tools like SELinux and AppArmor provide advanced security mechanisms.

> Windows: Although Microsoft has significantly improved security in Windows over time, especially with tools like Windows Defender, the system was initially designed with a greater focus on ease of use rather than security.

### Monolithic vs. Modular System:
> Linux: Linux is highly modular, allowing administrators to build very specific system configurations with minimal services running, reducing the potential attack surface.

> Windows: Windows systems tend to run more services by default, increasing the potential vectors for attack.

***
### Linux Architecture
![image](https://github.com/user-attachments/assets/cf5c3719-59d5-40bc-a3d7-18bd5d9cd108)

***
### Shell
> In simple terms, a shell in Linux is like a middleman between you and the computer. It's a program that lets you type commands to tell the computer what to do, like open files, run programs, or move things around. You type your command, and the shell translates it into actions that the computer can understand and execute.
Think of it like texting instructions to your computer, and the shell is the one that reads your messages and makes things happen!

> Popular Shell names: Bash, zsh, fish, tcsh
***
### Kernal
> Is core computer program that make communication between software and hardware.

> kernal Operations: Resource, memory, device management and system calls.

***
### Linux CMD
<img width="440" alt="image" src="https://github.com/user-attachments/assets/b7b0c6db-301c-4bd7-9d69-c3edfeb09641">
<img width="434" alt="image" src="https://github.com/user-attachments/assets/97b6774c-4529-446a-835e-20e8d1476df4">
 
* Echo $SHELL  -- Get current Shell name
***
* Alias - give alias name to any complex cmd
> Open the .bashrc file:

`nano ~/.bashrc`

> Add your alias to the file:

`alias ll='ls -lah'`

`ctrl+O`
`enter`
`ctrl+x`

> Save and close the file, then run:

`source ~/.bashrc`

***
> touch 123.txt -- create file

> touch 123.txt 234.txt 456.txt -- create more than 1 file 

> vi 123.txt -- open file, to save and close type: esc + wq!

> nano 123.txt -- open file, to save and close: ctrl+o then enter then ctrl+x

>sudo cmd -- super user/ admin privileges

> sudo su -- switch from current user to root user.

> su john -- switch from current user to john user

> cat /etc/passwd -- to see list of users
***
> grep -- used to search pattern in file or folder

> grep "pattern" filename

> example: grep "hello" file.txt

> grep -n "main" script.sh   -- serch line number
***
> mkdir -- make directory

> rmdir  -- remove directory

>  rm  *.txt -- remove all file with suffix txt

***
### echo
<img width="293" alt="image" src="https://github.com/user-attachments/assets/0ace6e90-859a-433c-b22d-b63ff82d662e">

> a=123 -- assign variable

> echo $a -- print variable

> a=2  and b=3 -- assigned two number to variables

> echo $((a+b))  - Double parentheses are needed to perform any arithmetic operations
***


