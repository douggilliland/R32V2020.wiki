* Fragment of a list file ([https://stackoverflow.com/questions/16154870/how-to-read-a-nasm-assembly-program-lst-listing-file Example taken from here]).
** Not source code for the R32V2020 - just a typical assembler list file
<pre>    45                                  main:
    46                                  
    47                                  
    48 00000000 B804000000                  mov eax, 4      ; system call 4
    49 00000005 BB01000000                  mov ebx, 1      ; standard output 
    50 0000000A B9[00000000]                mov ecx, studentInfo    ; 'Program by Raphael Stein'
    51 0000000F BA23000000                  mov edx, infoLen
    52 00000014 CD80                        int 0x80
    53                                      
    54                                      ;Program Begins
    55                                  
    56                                      ; Ask for key input
    57 00000016 B804000000                  mov eax, 4      ; system call 4
    58 0000001B BB01000000                  mov ebx, 1      ; standard output 
    59 00000020 B9[23000000]                mov ecx, askForKey  ; 'Press key and Enter: '
    60 00000025 BA16000000                  mov edx, askLen 
    61 0000002A CD80                        int 0x80
    62                                      ; Take input
    63 0000002C B803000000                  mov eax, 3  ; system call 3 to get input
    64 00000031 BB00000000                  mov ebx, 0  ; standart input device
    65 00000036 B9[00000000]                mov ecx, key    ; pointer to id
    66 0000003B BA02000000                  mov edx, 2  ; take in this many bytes
    67 00000040 CD80                        int 0x80</pre>

* The numbers on the left are the binary output of the assembler, related to your source code lines.
* First column is source code line
* The second column is address or offset. For example 00000023 is the address where your prompt label askForKey: is.
* Third column is binary value. For example if you look at your prompt text Press it translates directly to hex values 5072657373
<pre>52 00000014 CD80                        int 0x80</pre>
* reads like this:
* source code line 52, offset 00000014 contains binary value CD80, compiled from instruction INT 0x80.
* You can also see that the next line that has an address next to it is 57 00000016, where the 16 came to be from the 14 before + 2 bytes for CD80

