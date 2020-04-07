* [GNL Lover](#GNL-lover)
* [GNL killer](#GNL-killer)
* [42TESTERS-GNL](#42TESTERS-GNL)
* [gnl-war-machine](#gnl-war-machine) --> 메모리 누수까지 확인 가능
* https://github.com/Hellio404/Get_Next_Line_Tester

## GNL lover
https://github.com/charMstr/GNL_lover
~~~
	building with main: 			mains/main.c


		test_file is:				test_file1
when BUFFER_SIZE=1:	OK with file ending with a '\ n'
when BUFFER_SIZE=2:	OK with file ending with a '\ n'
when BUFFER_SIZE=3:	OK with file ending with a '\ n'
when BUFFER_SIZE=4:	OK with file ending with a '\ n'
when BUFFER_SIZE=5:	OK with file ending with a '\ n'


		test_file is:				test_file2
when BUFFER_SIZE=1:	OK with file ending with a '\ n'
when BUFFER_SIZE=2:	OK with file ending with a '\ n'
when BUFFER_SIZE=3:	OK with file ending with a '\ n'
when BUFFER_SIZE=4:	OK with file ending with a '\ n'
when BUFFER_SIZE=5:	OK with file ending with a '\ n'


		test_file is:				test_file3
when BUFFER_SIZE=1:	OK with file ending with a '\ n'
when BUFFER_SIZE=2:	OK with file ending with a '\ n'
when BUFFER_SIZE=3:	OK with file ending with a '\ n'
when BUFFER_SIZE=4:	OK with file ending with a '\ n'
when BUFFER_SIZE=5:	OK with file ending with a '\ n'


		test_file is:				test_file4
when BUFFER_SIZE=1:	OK with file ending with a '\ n'
when BUFFER_SIZE=2:	OK with file ending with a '\ n'
when BUFFER_SIZE=3:	OK with file ending with a '\ n'
when BUFFER_SIZE=4:	OK with file ending with a '\ n'
when BUFFER_SIZE=5:	OK with file ending with a '\ n'


		test_file is:				test_file5
when BUFFER_SIZE=1:	OK with file ending with a '\ n'
when BUFFER_SIZE=2:	OK with file ending with a '\ n'
when BUFFER_SIZE=3:	OK with file ending with a '\ n'
when BUFFER_SIZE=4:	OK with file ending with a '\ n'
when BUFFER_SIZE=5:	OK with file ending with a '\ n'


		test_file is:				test_file6
when BUFFER_SIZE=1:	OK with file ending with a '\ n'
when BUFFER_SIZE=2:	OK with file ending with a '\ n'
when BUFFER_SIZE=3:	OK with file ending with a '\ n'
when BUFFER_SIZE=4:	OK with file ending with a '\ n'
when BUFFER_SIZE=5:	OK with file ending with a '\ n'


		test_file is:				test_file7
when BUFFER_SIZE=1:	OK with file ending with a '\ n'
when BUFFER_SIZE=2:	OK with file ending with a '\ n'
when BUFFER_SIZE=3:	OK with file ending with a '\ n'
when BUFFER_SIZE=4:	OK with file ending with a '\ n'
when BUFFER_SIZE=5:	OK with file ending with a '\ n'


		test_file is:				test_file8
when BUFFER_SIZE=1:	OK with file ending with a '\ n'
when BUFFER_SIZE=2:	OK with file ending with a '\ n'
when BUFFER_SIZE=3:	OK with file ending with a '\ n'
when BUFFER_SIZE=4:	OK with file ending with a '\ n'
when BUFFER_SIZE=5:	OK with file ending with a '\ n'


		test_file is:				test_file9
when BUFFER_SIZE=1:	OK with file ending with a '\ n'
when BUFFER_SIZE=2:	OK with file ending with a '\ n'
when BUFFER_SIZE=3:	OK with file ending with a '\ n'
when BUFFER_SIZE=4:	OK with file ending with a '\ n'
when BUFFER_SIZE=5:	OK with file ending with a '\ n'
		when BUFFER_SIZE= ⚠️   1024  ⚠️ : OK


	building with main: 		mains/main_INPUTS_WRONG.c


		test_file is:				Makefile
AddressSanitizer:DEADLYSIGNAL
=================================================================
==12461==ERROR: AddressSanitizer: SEGV on unknown address 0x000000000000 (pc 0x00010c3de323 bp 0x7ffee3822830 sp 0x7ffee3822780 T0)
==12461==The signal is caused by a WRITE memory access.
==12461==Hint: address points to the zero page.
    #0 0x10c3de322 in getlinestr get_next_line.c
    #1 0x10c3de7ab in get_next_line get_next_line.c:59
    #2 0x10c3df8f2 in main main_INPUTS_WRONG.c:52
    #3 0x7fff6f3867fc in start (libdyld.dylib:x86_64+0x1a7fc)

==12461==Register values:
rax = 0x0000000000000000  rbx = 0x00007ffee3822880  rcx = 0x00006080000003a0  rdx = 0x0000100000000000
rdi = 0x0000100000000000  rsi = 0x00001c1000000001  rbp = 0x00007ffee3822830  rsp = 0x00007ffee3822780
 r8 = 0x0000200000000000   r9 = 0x00000fffffffffff  r10 = 0x0000000000000000  r11 = 0xffffffffffffffff
r12 = 0x0000000000000000  r13 = 0x0000000000000000  r14 = 0x0000000000000000  r15 = 0x0000000000000000
AddressSanitizer can not provide additional info.
SUMMARY: AddressSanitizer: SEGV get_next_line.c in getlinestr
==12461==ABORTING
./GNL_lover.sh: line 22: 12461 Abort trap: 6           ./get_next_line ${TEST_FILE}
when BUFFER_SIZE=3:	GNL KO with WRONG INPUTS
when BUFFER_SIZE=0:	GNL OK with BUFFER_SIZE = 0


	building with main: 		mains/main_STDIN_FILENO.c


		test_file is:				/dev/stdin		 BUFFER_SIZE=12


			lets see how your GNL behaves with the STDIN_FILENO:
asdflk
slkfssss
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
asdflk
slkfssss
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb

<--------END
your GNL returned:0

			now compare with read behavior:
asd
asd
<--------END
0


	building with main: 		mains/main_dev_null.c


		test_file is:				/dev/null
when BUFFER_SIZE=12:	GNL OK with /dev/null


	building with main: 		mains/main_no_end_of_line_at_end.c


		test_file is:				test_file10
when BUFFER_SIZE=3:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=4:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=5:	GNL OK with no '\ n' at end of file


		test_file is:				test_file11
when BUFFER_SIZE=3:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=4:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=5:	GNL OK with no '\ n' at end of file


		test_file is:				test_file12
when BUFFER_SIZE=3:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=4:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=5:	GNL OK with no '\ n' at end of file


		test_file is:				test_file13
when BUFFER_SIZE=3:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=4:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=5:	GNL OK with no '\ n' at end of file


		test_file is:				test_file14
when BUFFER_SIZE=3:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=4:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=5:	GNL OK with no '\ n' at end of file


		test_file is:				test_file15
when BUFFER_SIZE=3:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=4:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=5:	GNL OK with no '\ n' at end of file


		test_file is:				test_file16
when BUFFER_SIZE=3:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=4:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=5:	GNL OK with no '\ n' at end of file


		test_file is:				test_file17
when BUFFER_SIZE=3:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=4:	GNL OK with no '\ n' at end of file
when BUFFER_SIZE=5:	GNL OK with no '\ n' at end of file



 🔎 check if the read function is called with 'BUFFER_SIZE': 🔎

1:		while ((bytes = read(fd, buff, BUFFER_SIZE)) > 0)

	=====> ✅




 🔎 check if a global was declared: 🔎

	=====> ✅	 0 global variable used.




 🔎 check how many static variables were declared: 🔎

	=====> ✅        1 static variable used in basic files.

	=====> ✅        1 static variable used in bonus files.

  ===>  BONUS FILES PRESENT...

  ===>  START
/* ************************************************************************** */
/* ************************************************************************** */
/* ************************************************************************** */
/* ************************************************************************** */
/*                                                                            */
/*                                                                            */
/*                                                                            */
/*                                                                            */
/*                                                        :::      ::::::::   */
/*                                                        :::      ::::::::   */
/*                                                        :::      ::::::::   */
/*                                                        :::      ::::::::   */
/*   main.c                                             :+:      :+:    :+:   */
/*   main_INPUTS_WRONG.c                                :+:      :+:    :+:   */
/*   main_STDIN_FILENO.c                                :+:      :+:    :+:   */
/*   main_dev_null.c                                    :+:      :+:    :+:   */
/*                                                    +:+ +:+         +:+     */
/*                                                    +:+ +:+         +:+     */
/*                                                    +:+ +:+         +:+     */
/*                                                    +:+ +:+         +:+     */
/*   By: charmstr <charmstr@student.42.fr>          +#+  +:+       +#+        */
/*   By: charmstr <charmstr@student.42.fr>          +#+  +:+       +#+        */
/*   By: charmstr <charmstr@student.42.fr>          +#+  +:+       +#+        */
/*   By: charmstr <charmstr@student.42.fr>          +#+  +:+       +#+        */
/*                                                +#+#+#+#+#+   +#+           */
/*                                                +#+#+#+#+#+   +#+           */
/*                                                +#+#+#+#+#+   +#+           */
/*                                                +#+#+#+#+#+   +#+           */
/*   Created: 2019/11/22 04:52:37 by charmstr          #+#    #+#             */
/*   Created: 2019/11/22 04:53:26 by charmstr          #+#    #+#             */
/*   Created: 2019/11/22 04:53:43 by charmstr          #+#    #+#             */
/*   Created: 2019/11/22 04:54:10 by charmstr          #+#    #+#             */
/*   Updated: 2019/11/22 04:53:14 by charmstr         ###   ########.fr       */
/*   Updated: 2020/03/17 20:57:16 by seunkim          ###   ########.fr       */
/*   Updated: 2019/11/22 04:53:46 by charmstr         ###   ########.fr       */
/*   Updated: 2019/11/22 04:54:13 by charmstr         ###   ########.fr       */
/*                                                                            */
/*                                                                            */
/*                                                                            */
/*                                                                            */
/* ************************************************************************** */
/* ************************************************************************** */
/* ************************************************************************** */
/* ************************************************************************** */
  ===>  END
~~~
## GNL killer
https://github.com/DontBreakAlex/gnlkiller
~~~
Your GNL got killed because it got stuck
BUFFER_SIZE = 1 KO
Your GNL got killed because it got stuck
BUFFER_SIZE = 2 KO
BUFFER_SIZE = 3 OK
BUFFER_SIZE = 4 OK
BUFFER_SIZE = 5 OK
BUFFER_SIZE = 6 OK
BUFFER_SIZE = 7 OK
BUFFER_SIZE = 8 OK
BUFFER_SIZE = 9 OK
BUFFER_SIZE = 10 OK
BUFFER_SIZE = 11 OK
BUFFER_SIZE = 12 OK
BUFFER_SIZE = 13 OK
BUFFER_SIZE = 14 OK
BUFFER_SIZE = 15 OK
BUFFER_SIZE = 16 OK
BUFFER_SIZE = 17 OK
BUFFER_SIZE = 18 OK
BUFFER_SIZE = 19 OK
BUFFER_SIZE = 20 OK
BUFFER_SIZE = 21 OK
BUFFER_SIZE = 22 OK
BUFFER_SIZE = 23 OK
BUFFER_SIZE = 24 OK
BUFFER_SIZE = 25 OK
BUFFER_SIZE = 26 OK
BUFFER_SIZE = 27 OK
BUFFER_SIZE = 28 OK
BUFFER_SIZE = 29 OK
BUFFER_SIZE = 30 OK
BUFFER_SIZE = 31 OK
BUFFER_SIZE = 32 OK
BUFFER_SIZE = 33 OK
BUFFER_SIZE = 34 OK
BUFFER_SIZE = 35 OK
BUFFER_SIZE = 36 OK
BUFFER_SIZE = 37 OK
BUFFER_SIZE = 38 OK
BUFFER_SIZE = 39 OK
BUFFER_SIZE = 40 OK
BUFFER_SIZE = 41 OK
BUFFER_SIZE = 42 OK
BUFFER_SIZE = 43 OK
BUFFER_SIZE = 44 OK
BUFFER_SIZE = 45 OK
BUFFER_SIZE = 46 OK
BUFFER_SIZE = 47 OK
BUFFER_SIZE = 48 OK
BUFFER_SIZE = 49 OK
BUFFER_SIZE = 50 OK
BUFFER_SIZE = 51 OK
BUFFER_SIZE = 52 OK
BUFFER_SIZE = 53 OK
BUFFER_SIZE = 54 OK
BUFFER_SIZE = 55 OK
BUFFER_SIZE = 56 OK
BUFFER_SIZE = 57 OK
BUFFER_SIZE = 58 OK
BUFFER_SIZE = 59 OK
BUFFER_SIZE = 60 OK
BUFFER_SIZE = 61 OK
BUFFER_SIZE = 62 OK
BUFFER_SIZE = 63 OK
BUFFER_SIZE = 64 OK
BUFFER_SIZE = 65 OK
BUFFER_SIZE = 66 OK
BUFFER_SIZE = 67 OK
BUFFER_SIZE = 68 OK
BUFFER_SIZE = 69 OK
BUFFER_SIZE = 70 OK
BUFFER_SIZE = 71 OK
BUFFER_SIZE = 72 OK
BUFFER_SIZE = 73 OK
BUFFER_SIZE = 74 OK
BUFFER_SIZE = 75 OK
BUFFER_SIZE = 76 OK
BUFFER_SIZE = 77 OK
BUFFER_SIZE = 78 OK
BUFFER_SIZE = 79 OK
BUFFER_SIZE = 80 OK
BUFFER_SIZE = 81 OK
BUFFER_SIZE = 82 OK
BUFFER_SIZE = 83 OK
BUFFER_SIZE = 84 OK
BUFFER_SIZE = 85 OK
BUFFER_SIZE = 86 OK
BUFFER_SIZE = 87 OK
BUFFER_SIZE = 88 OK
BUFFER_SIZE = 89 OK
BUFFER_SIZE = 90 OK
BUFFER_SIZE = 91 OK
BUFFER_SIZE = 92 OK
BUFFER_SIZE = 93 OK
BUFFER_SIZE = 94 OK
BUFFER_SIZE = 95 OK
BUFFER_SIZE = 96 OK
BUFFER_SIZE = 97 OK
BUFFER_SIZE = 98 OK
BUFFER_SIZE = 99 OK
BUFFER_SIZE = 100 OK
BUFFER_SIZE = 101 OK
BUFFER_SIZE = 102 OK
BUFFER_SIZE = 103 OK
BUFFER_SIZE = 104 OK
BUFFER_SIZE = 105 OK
BUFFER_SIZE = 106 OK
BUFFER_SIZE = 107 OK
BUFFER_SIZE = 108 OK
BUFFER_SIZE = 109 OK
BUFFER_SIZE = 110 OK
BUFFER_SIZE = 111 OK
BUFFER_SIZE = 112 OK
BUFFER_SIZE = 113 OK
BUFFER_SIZE = 114 OK
BUFFER_SIZE = 115 OK
BUFFER_SIZE = 116 OK
BUFFER_SIZE = 117 OK
BUFFER_SIZE = 118 OK
BUFFER_SIZE = 119 OK
BUFFER_SIZE = 120 OK
BUFFER_SIZE = 121 OK
BUFFER_SIZE = 122 OK
BUFFER_SIZE = 123 OK
BUFFER_SIZE = 124 OK
BUFFER_SIZE = 125 OK
BUFFER_SIZE = 126 OK
BUFFER_SIZE = 127 OK
BUFFER_SIZE = 128 OK
BUFFER_SIZE = 256 OK
BUFFER_SIZE = 512 OK
BUFFER_SIZE = 1024 OK
BUFFER_SIZE = 4096 OK
~~~

## 42TESTERS-GNL
https://github.com/Mazoise/42TESTERS-GNL
~~~
==========================================
============== GNL TESTS =================
==========================================
BUFFER_SIZE 2 :
[OK]
BUFFER_SIZE 3 :
[OK]
BUFFER_SIZE 1 :
[OK]
BUFFER_SIZE 42 :
[OK]
BUFFER_SIZE 9999 :
[OK]

==========================================
=========== GNL BONUS TESTS ==============
==========================================
BUFFER_SIZE 2 :
[OK]
BUFFER_SIZE 3 :
[OK]
BUFFER_SIZE 1 :
[OK]
BUFFER_SIZE 42 :
[OK]
BUFFER_SIZE 9999 :
[OK]

==========================================
=============== HUGE TESTS ===============
==========================================
GNL :
[OK]
GNL BONUS :
[OK]

==========================================
=============== THE END ==================
==========================================

Stdin & leaks can be tested with runSTDIN+LEAKS.sh and bonusrunSTDIN+LEAKS.sh
Dev/random can be tested with runDEV_RANDOM.sh and bonusrunDEV_RANDOM.sh
		>> The normal respond is an infinite loop of random characters

If you get KO on a test you can :
 - Run the specific test (ex : bash bonusrun0.sh if you have KO on bonus test with buffer 0)
 - Check the 'diff.txt' file
~~~

## gnl-war-machine
https://github.com/Alexandre94H/gnl-war-machine-v2019
~~~
--------------------------------------------------------------------------------------------
|                                    get_next_line.c                                       |
--------------------------------------------------------------------------------------------

Norme
not found

--------------------------------------------------------------------------------------------
|                                    get_next_line.h                                       |
--------------------------------------------------------------------------------------------

Norme
not found

--------------------------------------------------------------------------------------------
|                                 get_next_line_utils.c                                    |
--------------------------------------------------------------------------------------------

Norme
not found

--------------------------------------------------------------------------------------------
|                                        Testing                                           |
--------------------------------------------------------------------------------------------

If you have an error on the BUFFER_SIZE of -1 and 0 it's normal

BUFFER_SIZE        COMPIL.             DIFF                          LEAKS     RESULT
BUFF_-1            ok                  ✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓         ok        ok
BUFF_0             ok                  ✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓         ok        ok
BUFF_1             ok                  ✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓         ok        ok
BUFF_16            ok                  ✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓         ok        ok
BUFF_32            ok                  ✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓         ok        ok
BUFF_48            ok                  ✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓         ok        ok
BUFF_9999          ok                  ✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓         ok        ok


A deepthought file has been generated in /Users/stevenkim/Desktop/42/get_next_line/gnl_war_machine
~~~