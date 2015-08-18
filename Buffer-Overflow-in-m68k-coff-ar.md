<PRE>joakim@joakim-VirtualBox:~/work/gcc-build/gcc$ /opt/m68k/bin/m68k-coff-ar  rc ./libgcc.a libgcc/./_mulsi3.o libgcc/./_udivsi3.o libgcc/./_divsi3.o libgcc/./_umodsi3.o libgcc/./_modsi3.o libgcc/./_double.o libgcc/./_float.o libgcc/./_floatex.o libgcc/./_eqdf2.o libgcc/./_nedf2.o libgcc/./_gtdf2.o libgcc/./_gedf2.o libgcc/./_ltdf2.o libgcc/./_ledf2.o libgcc/./_eqsf2.o libgcc/./_nesf2.o libgcc/./_gtsf2.o libgcc/./_gesf2.o libgcc/./_ltsf2.o libgcc/./_lesf2.o libgcc/./_muldi3.o libgcc/./_negdi2.o libgcc/./_lshrdi3.o libgcc/./_ashldi3.o libgcc/./_ashrdi3.o libgcc/./_cmpdi2.o libgcc/./_ucmpdi2.o libgcc/./_floatdidf.o libgcc/./_floatdisf.o libgcc/./_fixunsdfsi.o libgcc/./_fixunssfsi.o libgcc/./_fixunsdfdi.o libgcc/./_fixdfdi.o libgcc/./_fixunssfdi.o libgcc/./_fixsfdi.o libgcc/./_fixxfdi.o libgcc/./_fixunsxfdi.o libgcc/./_floatdixf.o libgcc/./_fixunsxfsi.o libgcc/./_fixtfdi.o libgcc/./_fixunstfdi.o libgcc/./_floatditf.o libgcc/./_clear_cache.o libgcc/./_enable_execute_stack.o libgcc/./_trampoline.o libgcc/./__main.o libgcc/./_absvsi2.o libgcc/./_absvdi2.o libgcc/./_addvsi3.o libgcc/./_addvdi3.o libgcc/./_subvsi3.o libgcc/./_subvdi3.o libgcc/./_mulvsi3.o libgcc/./_mulvdi3.o libgcc/./_negvsi2.o libgcc/./_negvdi2.o libgcc/./_ctors.o libgcc/./_ffssi2.o libgcc/./_ffsdi2.o libgcc/./_clz.o libgcc/./_clzsi2.o libgcc/./_clzdi2.o libgcc/./_ctzsi2.o libgcc/./_ctzdi2.o libgcc/./_popcount_tab.o libgcc/./_popcountsi2.o libgcc/./_popcountdi2.o libgcc/./_paritysi2.o libgcc/./_paritydi2.o libgcc/./_divdi3.o libgcc/./_moddi3.o libgcc/./_udivdi3.o libgcc/./_umoddi3.o libgcc/./_udiv_w_sdiv.o libgcc/./_udivmoddi4.o libgcc/./fpgnulib.o libgcc/./xfgnulib.o libgcc/./unwind-dw2.o libgcc/./unwind-dw2-fde.o libgcc/./unwind-sjlj.o libgcc/./gthr-gnat.o libgcc/./unwind-c.o libgcc/./_eprintf.o libgcc/./__gcc_bcmp.o
*** buffer overflow detected ***: /opt/m68k/bin/m68k-coff-ar terminated
======= Backtrace: =========
/lib/x86_64-linux-gnu/libc.so.6(+0x7338f)[0x7f538f89c38f]
/lib/x86_64-linux-gnu/libc.so.6(__fortify_fail+0x5c)[0x7f538f933c9c]
/lib/x86_64-linux-gnu/libc.so.6(+0x109b60)[0x7f538f932b60]
/lib/x86_64-linux-gnu/libc.so.6(+0x109069)[0x7f538f932069]
/lib/x86_64-linux-gnu/libc.so.6(_IO_default_xsputn+0xbc)[0x7f538f8a470c]
/lib/x86_64-linux-gnu/libc.so.6(_IO_padn+0xa0)[0x7f538f8986d0]
/lib/x86_64-linux-gnu/libc.so.6(_IO_vfprintf+0x3c5d)[0x7f538f87694d]
/lib/x86_64-linux-gnu/libc.so.6(__vsprintf_chk+0x84)[0x7f538f9320f4]
/lib/x86_64-linux-gnu/libc.so.6(__sprintf_chk+0x7d)[0x7f538f93204d]
/opt/m68k/bin/m68k-coff-ar[0x407a70]
/opt/m68k/bin/m68k-coff-ar[0x40967f]
/opt/m68k/bin/m68k-coff-ar[0x41077f]
/opt/m68k/bin/m68k-coff-ar[0x404f36]
/opt/m68k/bin/m68k-coff-ar[0x40544d]
/opt/m68k/bin/m68k-coff-ar[0x402f05]
/lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0xf5)[0x7f538f84aec5]
/opt/m68k/bin/m68k-coff-ar[0x40328f]
======= Memory map: ========
00400000-00446000 r-xp 00000000 08:01 1092706                            /opt/m68k/bin/m68k-coff-ar
00645000-00646000 r--p 00045000 08:01 1092706                            /opt/m68k/bin/m68k-coff-ar
00646000-00647000 rw-p 00046000 08:01 1092706                            /opt/m68k/bin/m68k-coff-ar
00647000-0064b000 rw-p 00000000 00:00 0 
01252000-01318000 rw-p 00000000 00:00 0                                  [heap]
7f538ee00000-7f538ee16000 r-xp 00000000 08:01 397812                     /lib/x86_64-linux-gnu/libgcc_s.so.1
7f538ee16000-7f538f015000 ---p 00016000 08:01 397812                     /lib/x86_64-linux-gnu/libgcc_s.so.1
7f538f015000-7f538f016000 rw-p 00015000 08:01 397812                     /lib/x86_64-linux-gnu/libgcc_s.so.1
7f538f016000-7f538f829000 r--p 00000000 08:01 663765                     /usr/lib/locale/locale-archive
7f538f829000-7f538f9e4000 r-xp 00000000 08:01 402363                     /lib/x86_64-linux-gnu/libc-2.19.so
7f538f9e4000-7f538fbe3000 ---p 001bb000 08:01 402363                     /lib/x86_64-linux-gnu/libc-2.19.so
7f538fbe3000-7f538fbe7000 r--p 001ba000 08:01 402363                     /lib/x86_64-linux-gnu/libc-2.19.so
7f538fbe7000-7f538fbe9000 rw-p 001be000 08:01 402363                     /lib/x86_64-linux-gnu/libc-2.19.so
7f538fbe9000-7f538fbee000 rw-p 00000000 00:00 0 
7f538fbee000-7f538fc11000 r-xp 00000000 08:01 402360                     /lib/x86_64-linux-gnu/ld-2.19.so
7f538fdee000-7f538fdf1000 rw-p 00000000 00:00 0 
7f538fe06000-7f538fe07000 rw-p 00000000 00:00 0 
7f538fe07000-7f538fe0e000 r--s 00000000 08:01 931091                     /usr/lib/x86_64-linux-gnu/gconv/gconv-modules.cache
7f538fe0e000-7f538fe10000 rw-p 00000000 00:00 0 
7f538fe10000-7f538fe11000 r--p 00022000 08:01 402360                     /lib/x86_64-linux-gnu/ld-2.19.so
7f538fe11000-7f538fe12000 rw-p 00023000 08:01 402360                     /lib/x86_64-linux-gnu/ld-2.19.so
7f538fe12000-7f538fe13000 rw-p 00000000 00:00 0 
7ffe91b14000-7ffe91b36000 rw-p 00000000 00:00 0                          [stack]
7ffe91b69000-7ffe91b6b000 r-xp 00000000 00:00 0                          [vdso]
7ffe91b6b000-7ffe91b6d000 r--p 00000000 00:00 0                          [vvar]
ffffffffff600000-ffffffffff601000 r-xp 00000000 00:00 0                  [vsyscall]
Aborted (core dumped)
joakim@joakim-VirtualBox:~/work/gcc-build/gcc$ 
</PRE>