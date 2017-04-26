# Example 1: Simple statement

`PROGRAM Lesson_PROGRAM`
<br>`BEGIN`
	<br>`Write('Welcome to teachSimple');`
	<br>`Read;`
<br> `END`

# Example 2: Variable Declaration and arithmetic

`PROGRAM sample2`
<br>`VAR Num1,Num2,Sum:Integer`
<br>`BEGIN`
<br>	`Write('Input number 1:');`
<br>	`Read(Num1);`
 <br>   `Write('Input number 2:');`
<br>   ` Read(Num2);`
<br>    `Sum = Num1 / Num2;`
<br>`Write(Sum);`
<br>`Read;`
<br>`END`

# Example 3: Iteration (For Loop)
`PROGRAM Sample3`
<br>`VAR Counter:Integer`
<br>`BEGIN`
	<br>`FOR Counter = 1 TO 7 DO `
	<br>	`write('Loop');`
	<br>`Read`
<br>`END`

# Example 4: Iteration (While Loop)

`PROGRAM Sample5`
<br>`VAR A:Integer`
<br>`BEGIN`
<br>`A = 5;`
<br>`WHILE A < 10 DO `
<br>`BEGIN`

<br>`write('Hello')`
<br>`END`
<br>`END`

# Example 5: Iteration (Repeat Loop)

`PROGRAM Sample7`
<br>`BEGIN`
	<br>`LOOP 7`
	<br>`write('hello');`
	<br>`//Comment test`
<br>`END`

# Example 6: Iteration (Repeat Until Loop)

`PROGRAM Sample4`
<br>`BEGIN`
	<br>`REPEAT`
	<br>`BEGIN`
		<br>`YN = 'hello';`
		<br>`a++`
	<br>`END`
	<br>`UNTIL a < 3`
<br>`END`

# Example 7: Iteration (Repeat Until Loop)

`PROGRAM sample6`
<br>`BEGIN`
<br>`IF sel == 1 THEN`
<br>`BEGIN`
<br>`END`
<br>`END`

# Example 8: Switch statement

`PROGRAM sample8`
<br>`VAR grade:string `
<br>`BEGIN`
<br>`grade = 'A';`
	<br>`SWITCH (grade) ON`
	<br>	`CASE 0: write('Excellent!')`
	<br>	`CASE 1: write('Well done')`
	<br>	`CASE 2: write('You passed')`
	<br>	`CASE 3: write('You failed')`
	<br>`END`
<br>`END`

# Example 9 Constant declaration
`PROGRAM sample9`
<br>`CONST`
  <br>  `room = 'A35D':String`
<br>`BEGIN`
	<br>`write('Constant declaration')`
<br>`END`

# Example 10 Function declaration and definition
`PROGRAM sample10`
<br>`FUNCTION DrawLine(X Integer, Y Integer):Integer`
<br>`BEGIN`
	<br>`write('Function Declaraton');`
	<br>`DrawLine(a, b);`
	<br>`//Comment test`
<br>`END`

<br>`FUNCTION DrawLine(X Integer, Y Integer)`
<br>`BEGIN `
	<br>`write('Function Declaraton')`
<br>`END`

# Example 10 Array declaration
`PROGRAM sample11`
<br>`TYPE Array = ARRAY[15] OF Integer`
<br>`BEGIN`
<br>	`write('hello');`
<br>`END`