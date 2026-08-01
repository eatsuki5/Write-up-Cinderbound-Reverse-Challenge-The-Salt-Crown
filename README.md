
# Write-up-Cinderbound-Reverse-Challenge-The-Salt-Crown

This repo is intended for the explanation of the Cinderbound Reverse challenge for the Cyberapocalypse The Salt Crown CTF organised by HackTheBox

| Field      | Details                               |
| ---------- | ------------------------------------- |
| Event      | Cyber Apocalypse 2026: The Salt Crown |
| Challenge  | Cinderbound                           |
| Category   | Reverse                               |
| Author     | danou_78                              |
| Team       | ShadowNet Community                   |
| Final Flag | HTB{c1nd3rbound_v0w5}                 |

Hello every reader here is the write up of the very easy challenge of reverse category called Cinderbound of the SaltCrown CTF . I want to apolagise for my errors in grammar because English is not my native language. This write up is written in a beginner friendly way

## 1 Understanding the real problem

When we download the cinderbound zip we will encounter a problem. We find  a .mpy file. What is an mpy file ? A mpy file stand for micropython, is a derived form of python`.mpy` is the compiled bytecode format used by MicroPython

If we try to execute the .mpy file with python we will have an error this is because an mpy file can be only executed into an micropython environment. So how can we analyse his code ? WE will need to install mpy-tools which we can get it from the git repo of micropython
```bash
git clone https://github.com/micropython/micropython.git
```
after that we will need to cd to the micropython directory and after to the tools one

then we will need to execute it 

```bash
./mpy_tool.py -xd cinderbound.mpy 
```
(-x and -d stand for -x, hexdump and -d for --disassemble to see the instruction)

then we will found a huge block of instructions i'll try to do 2 block of code one to explain the low level instructions and another the translation in python.

First line we will found the magic number and other stuff like functions who you will find familliar
`
```
00000000: 4d06 001f 0801 186a 7564 6765 5f73 7263  M......judge_src  judge_src.py
00000010: 2e70 7900 0f0a 6a75 6467 6500 7910 7379  .py...judge.y.sy  <module> judge append syllable
00000020: 6c6c 6162 6c65 0081 5781 6f81 590a 1007  llable..W.o.Y...  len ord list
00000030: 0235 3707 0331 3239 0703 3135 3407 0233  .57..129..154..3  57 129 154 31
00000040: 3107 0331 3939 0703 3139 3207 0237 3307  1..199..192..73.  199 192 73
00000050: 0332 3433 0702 3433 0703 3137 3607 0332  .243..43..176..2  243 43 176 255
00000060: 3535 0703 3137 3307 0235 3407 0332 3033  55..173..54..203  173 54 203
00000070: 0702 3637 0702 3135 4c00 0201 3200 1602  ..67..15L...2...  67 15 <module>
00000080: 5163 0185 4059 1402 0420 2324 232a 322e  Qc..@Y... #$#*2.  judge
00000090: 3023 00c1 2280 5ac2 2b00 c312 05b0 3401  0#..".Z.+.....4. `
```

after that we will find the real name before the obfuscation of the code in instructions the source_file was called judge_src.py. (mpy extension is created after indication of the mpy module in python).

##  2 Translation from instruction to a real code

Then we will fall into this 
```
obj_table: [(57, 129, 154, 31, 199, 192, 73, 243, 43, 176, 255, 173, 54, 203, 67, 15)]
simple_name: <module>
  raw bytecode: 9 00:02:01:32:00:16:02:51:63
  prelude: (1, 0, 0, 0, 0, 0)
  args: []
  line info: 
  32:00       MAKE_FUNCTION 0
  16:02       STORE_NAME judge
  51          LOAD_CONST_NONE 
  63          RETURN_VALUE 
  children: [judge]
```
As i understand,module is what we call the parent function of the mpy environment and children [judge] is simplelly the ''main'' function which we will work. See the obj_table above the simple_name ? It will be necessary(if you ask why the obj_const is into a list is because mpy environment class all const objet into a list to be more simple to access if there was a second object , it will might write like that [(list),(another_list)])

Then we will see finally the main function called judge
```
simple_name: judge
raw bytecode: 88 59:14:02:04:20:23:24:23:2a:32:2e:30:23:00:c1:22:80:5a:c2:2b:00:c3:12:05:b0:34:01:80:42:6b:57:c4:12:06:b0:b4:55:34:01:b2:ee:b4:8d:f4:22:81:7f:ef:ee:c5:b2:12:06:b0:b4:55:34:01:f2:22:81:7f:ef:c2:b3:14:03:b5:36:01:59:81:e5:58:5a:d7:43:10:59:59:b3:12:07:b1:34:01:d9:63
  prelude: (12, 0, 0, 1, 0, 0)
  args: ['syllable']
```
Who take in argument syllable, we can now start to translate those instructions into real code.
```python
def judge(syllable):
```

i will try to show at least 10 instructions at the time:

```
 LOAD_CONST_OBJ (57, 129, 154, 31, 199, 192, 73, 243, 43, 176, 255, 173, 54, 203, 67, 15)
  c1          STORE_FAST 1 
  22:80:5a    LOAD_CONST_SMALL_INT 90
  c2          STORE_FAST 2 
  2b:00       BUILD_LIST 0
  c3          STORE_FAST 3 
  12:05       LOAD_GLOBAL len
  b0          LOAD_FAST 0 
  34:01       CALL_FUNCTION 1
  80          LOAD_CONST_SMALL_INT 0 
```

Here we have very much info let's try to find what they mean

LOAD_CONST_OBJ loads an object stored in the constant table. In this case, it is the tuple used later for verification.
 LOAD_FAST can be interpreted as variables soo i will name it as FAST X(X for the number).
Then we have the FAST 1 who is the const object , we have after a creation of an integer who is stored into FAST 2 , a empty list who is stored in FAST 3 and a len function who is used for all the function, LOAD_FAST 0 mean we we will try to access at the first variable 0 who is the argument ```syllable``` 

to make it more clear we have that 

FAST 0 : syllable

FAST 1 : object  tuple

FAST 2 : 90 (because is the integer)

FAST 3 : the empty list set a 0 []

In pyhon we will have that 
```python
def judge(syllable):
	const = (57, 129, 154, 31, 199, 192, 73, 243, 43, 176, 255, 173, 54, 203, 67, 15)
	fast_2 = 90
	fast_3 = []
	length = len(syllable)
```

Let pass the the next 10 instructions

```
   LOAD_CONST_SMALL_INT 0 
  42:6b       JUMP 43
  57          DUP_TOP 
  c4          STORE_FAST 4 
  12:06       LOAD_GLOBAL ord
  b0          LOAD_FAST 0 
  b4          LOAD_FAST 4 
  55          LOAD_SUBSCR 
  34:01       CALL_FUNCTION 1
```
here we set a variable with a 0 integer we will call it 
x = 0
and is it stored in the top of the stack the first value( we need to jump at the offset 43 to complet out code more later)

JUMP is mainly used for loop instructions this mean for example on a while loop that the code will first see if the condition is true if not nothing will be done.

DUP_TOP mean to duplicate the top of the stack

and after that we have the LOAD_FAST 4 instruction that's add another variable into our bag  FAST = 0 and another function is set the ord() one.

so FAST 4 = 0 

Here there are new instructions LOAD_FAST that mean the programm will take the value or data from the address created as FAST 1 FAST 0 explained above.

```python
def judge(syllable):
	const = (57, 129, 154, 31, 199, 192, 73, 243, 43, 176, 255, 173, 54, 203, 67, 15)
	fast_2 = 90
	fast_3 = []
	length = len(syllable)
	x = 0
	while #we don't know at this moment
```
LOAD_SUBSCR  is used into an index sequence like access of an element of a list or tuple.
LOAD FAST 2 mean we will "call" or access at the value of the variable FAST 2 where here is fast_2

```
  b2          LOAD_FAST 2 
  ee          BINARY_OP 23 __xor__ 
  b4          LOAD_FAST 4 
  8d          LOAD_CONST_SMALL_INT 13 
  f4          BINARY_OP 29 __mul__ 
  22:81:7f    LOAD_CONST_SMALL_INT 255
  ef          BINARY_OP 24 __and__ 
  ee          BINARY_OP 23 __xor__ 
  c5          STORE_FAST 5 
```
It start to be more difficult here, here __xor__ mean a xor operation will be done we access to the fast_4 variable who is 0, we load the variable FAST 2 who is set at 90 we make a xor with LOAD_FAST 4 who is 0 and we have 2 new value 13 and 255 and new operation multiplication and the and operation , and a new variable FAST 5 which will store the result. Soo

FAST 5 = something

and after we start to mixe this up 

we can have something like that 

fast_5 = (ord(syllable[fast_4]) ^fast_2) ^ ((fast_4 * 13) & 255)

what did we have here ? fast_5 is the result variable we applied the ord function on the syllable judge's argument with the index of fast_4 soo fast_4 is our one of the while condition, we applied to it fast_2 who is 90 and after we xor another time with the index multiply with 13 and after we apply the and operand with 255

we can have have that to be more understanble(sorry i think this is wrong):

result = (ord(syllable[x])^90)^ ((x * 13)&255)

we start to have something more clear on our python translation:

```python
def judge(syllable):
	const = (57, 129, 154, 31, 199, 192, 73, 243, 43, 176, 255, 173, 54, 203, 67, 15)
	fast_2 = 90
	fast_3 = []
	length = len(syllable)
	x = 0
	while x # Always unclear at this stage:
		result=(ord(syllable[x])^fast_2)^((x * 13)&255)
	
```
The next 10 will be more simple because we already saw the same instruction
```
 b2          LOAD_FAST 2 
  12:06       LOAD_GLOBAL ord
  b0          LOAD_FAST 0 
  b4          LOAD_FAST 4 
  55          LOAD_SUBSCR 
  34:01       CALL_FUNCTION 1
  f2          BINARY_OP 27 __add__ 
  22:81:7f    LOAD_CONST_SMALL_INT 255
  ef          BINARY_OP 24 __and__ 
  c2          STORE_FAST 2 
```
the code  load FAST_2 and ord function, and other variable FAST_0 and FAST_4 and the same instructions the SUBSCR , we apply the add (addition +) to fast 2 and the ord function who contain fast 0 and fast 4 and then we apply the "and" operand with 255 and we store the result in FAST_2 itself. With this information we can write this.

fast_2 = (fast_2 + ord(syllable[fast_4])) & 255

or like this:

fast_2 = (fast_2 + ord(syllable[x]))& 255.

And then in python:

```python
def judge(syllable):
	const = (57, 129, 154, 31, 199, 192, 73, 243, 43, 176, 255, 173, 54, 203, 67, 15)
	fast_2 = 90
	fast_3 = []
	length = len(syllable)
	x = 0
	while x # Always unclear at this stage:
		result=(ord(syllable[x])^fast_2)^((x * 13)&255)
		fast_2 = (fast_2 + ord(syllable[x]))& 255
```
That indicate that fast_2 will be changed in funtion of the number of loop and soo 90 will change at every itiration.

Next we have two new instructions

```
  b3          LOAD_FAST 3
  14:03       LOAD_METHOD append
  b5          LOAD_FAST 5 
  36:01       CALL_METHOD 1
  59          POP_TOP 
  81          LOAD_CONST_SMALL_INT 1 
  e5          BINARY_OP 14 __iadd__ 
  58          DUP_TOP_TWO 
  5a          ROT_TWO 
  d7          BINARY_OP 0 __lt__ 
```
Here we have 2 variables and a append function which we can already complet :

```python
fast_3.append(result)
```
this instructions with the CALL_METHOD one will push the value  into the top of the stack which is none (this is why i corrected at the top of the write-up because a mistake of misunderstood)

We will need to follow the stack to be more clear:

at the call_method the append function gave us None which will be clean by the POP_TOP

| TOP at the start with the const at 0 | CALL_METHOD | after the POP_TOP | LOAD of const 1 | iaad operator | TOP_DUP_TWO | ROT_TWO    |
| ------------------------------------ | ----------- | ----------------- | --------------- | ------------- | ----------- | ---------- |
| x                                    | None        | x                 | 1               | x1            | x1          | len(const) |
| len(const)                           | x           | len(const)        | x               | len(const)    | len(const)  | x1         |
|                                      | len(const)  |                   | len(const)      |               | x1          | x1         |
|                                      |             |                   |                 |               | len(const)  | len(const) |

soo here we can finally foudn the two condition of the while loop because the __ lt __ satnd for less than and it will try to do x1 < len(const) of the while loop 

now our python code can be write like that 

```python
def judge(syllable):
	const = (57, 129, 154, 31, 199, 192, 73, 243, 43, 176, 255, 173, 54, 203, 67, 15)
	fast_2 = 90
	fast_3 = []
	length = len(syllable)
	x = 0
	while x < len(const)
		result=(ord(syllable[x])^fast_2)^((x * 13)&255)
		fast_2 = (fast_2 + ord(syllable[x]))& 255
		# Here the fast_3 and fast_5
		fast_3.append(result)
		x+=1
```

| TOP_DUP_TWO | ROT_TWO    | The Condition is True | POP_JUMP_IF_TRUE |POP_TOP,POP_TOP |
| ----------- | ---------- | ----------------------|------------------|----------------|      
| x1          | len(const) | True                  |x1                |                |
| len(const)  | x1         | x1                    |len(const)        |                |
| x1          | x1         | len(const)            |                  |                |
| len(const)  | len(const) |                       |                  |                |

here x1 and len(const) become a boolean and the pop_jump_if_true will remove of the stack the boolean and it will remain only x1 and len(const) and the stack will finally be remove with the 2 next POP instructions

```
  43:10       POP_JUMP_IF_TRUE -48
  59          POP_TOP 
  59          POP_TOP 
  b3          LOAD_FAST 3 
  12:07       LOAD_GLOBAL list
  b1          LOAD_FAST 1 
  34:01       CALL_FUNCTION 1
  d9          BINARY_OP 2 __eq__ 
  63          RETURN_VALUE 
```
after that we load fast_3 (which contain all of the value of result) and fast_1 as a list and the __ eq __ operator who stand for equal, we use it to return the equality between fast_3 and fast_1

```python
def judge(syllable):
	const = (57, 129, 154, 31, 199, 192, 73, 243, 43, 176, 255, 173, 54, 203, 67, 15)
	fast_2 = 90
	fast_3 = []
	length = len(syllable)
	x = 0
	while x < len(const)
		result=(ord(syllable[x])^fast_2)^((x * 13)&255)
		fast_2 = (fast_2 + ord(syllable[x]))& 255
		# Here the fast_3 and fast_5
		fast_3.append(result)
		x+=1
		
	return fast_3 == list(fast_1)
```
and we finally end the translation. But how did we can try to find the flag ? Even we can't find the lfag now it will be more simple now because now we understand the code using chr() function the opposite of ord() wich will transform decimal in ASCII char

we will start by creating the constant object our first tuple 

```python
const = (
    57, 129, 154, 31,
    199, 192, 73, 243,
    43, 176, 255, 173,
    54, 203, 67, 15
)
def decryption():
	const1 = 90
	flag = []
	# We will use enumerate function
	for x, value in enumerate(const):
		# for each index for example 0 *13 = 0 and 255 will also make 0 and this is for each index of the const tuple
		result1 = (x * 13)&255
		# Here we try to exchange the xored values of const by applying one of the xor rule a ^b = c soo c^b=a for example in our first code result was each index of syllable xored by 90 and xored  with index multiply with 13 and "and" operand
		result2 = value ^ result1 ^ const1 
		#Here we change the decimal integer into ASCII
		result_final = chr(result2)
		flag.append(result_final)
		#Here same as for judge
		const1 = (const1 + result2) & 255
	return "".join(flag)
print(decryption())
```
And we finally obtain the flag **HTB{c1nd3rbound_v0w5}** , and i want just want to add something by adding the evolution of the decimal value who end up into ASCII

first we will try with the result1
```python
const = (
    57, 129, 154, 31,
    199, 192, 73, 243,
    43, 176, 255, 173,
    54, 203, 67, 15
)

const1 = 90
flag = []
result1_value = []

for x, value in enumerate(const):
    result1 = (x * 13)&255
    result1_value.append(result1)
    result2 = value ^ result1 ^ const1 

    result_final = chr(result2)
    flag.append(result_final)
    const1 = (const1 + result2) & 255
print(result1_value)
```
here by putting a new list with result1 we obtain:
[0, 13, 26, 39, 52, 65, 78, 91, 104, 117, 130, 143, 156, 169, 182, 195]
replacing result1 by result2 we obtain:
[99, 49, 110, 100, 51, 114, 98, 111, 117, 110, 100, 95, 118, 48, 119, 53]
and finally with result_final:
['c', '1', 'n', 'd', '3', 'r', 'b', 'o', 'u', 'n', 'd', '_', 'v', '0', 'w', '5']

Thank's to you for reading this write up it was very long and i tryed to do my best to be the more clear as possible if you have advice don't hesitate to dm me on discord : danou_78 
