# What would be the output of the following programs:
## Program 1:
```javascript
main(){
  var a = 300,
    b,
    c;
  if (a >= 400) b = 300;
  c = 200;
  console.log(b, c);
}
main();
```
## Program 2:
```javascript
main(){
  var a = 500,
    b,
    c;
  if (a >= 400) b = 300;
  c = 200;
  console.log(b, c);
}

main();
```
## Program 3:
```javascript
function main(){
  var x = 10,
    y = 20;
  if (x == y);
  console.log(x, y);
}
main();
```
## Program 4:
```javascript
function main(){
  var x = 3,
    y = 5;
  if (x == 3) console.log(x);
  else;
  console.log(y);
}
main();
```
## Program 5:
```javascript
function main(){
  var x = 3;
  var y = 3.0;
  if (x == y) console.log('\nx and y are equal');
  else console.log('\nx and y are not equal');
}
main();
```
## Program 6:
```javascript
function main(){
  var x = 3,
    y,
    z;
  y = x = 10;
  z = x < 10;
  console.log(x, y, z);
}

main();
```
## Program 7:
```javascript
function main(){
  var k = 35;
  console.log(k == 35, (k = 50), k > 40);
}
main();
```
## Program 8:
```javascript
function main(){
  var i = 65;
  var j = 'A';
  if (i == j) console.log('JavaScript is WOW');
  else console.log('JavaScript is a headache');
}
main();
```
## Program 9:
```javascript
function main(){
  var a = 5,
    b,
    c;
  b = a = 15;
  c = a < 15;
  console.log(a, b, c);
}
main();
```
## Program 10:
```javascript
function main(){
  var x = 15;
  console.log(x != 15, (x = 20), x < 30);
}
main();
```
# Point out the errors, if any, in the following programs:
## Program 1:
```javascript
main(){
var a = 12.25, b = 12.52 ;
if ( a = b )
console.log ( "\na and b are equal" ) ;
}
main();
```
## Program 2:
```javascript
main(){
var j = 10, k = 12 ;
if ( k >= j )
{
{
k = j ;
j = k ;
}
}
}
main();
```
## Program 3:
```javascript
main(){
if ( 'X' < 'x' )
console.log ( "\nascii value of X is smaller than that of x" ) ;
}
main();
```
## Program 4:
```javascript
main(){
var x = 10 ;
if ( x >= 2 ) then
console.log ( x ) ;
}
main();
```
## Program 5:
```javascript
main(){
var x = 10 ;
if x >= 2
console.log ( x ) ;
}
main();
```
## Program 6:
```javascript
main(){
var x = 10, y = 15 ;
if ( x % 2 = y % 3 )
console.log ( "\nCarpathians" ) ;
}
main();
```
## Program 7:
```javascript
main(){
var x = 30 , y = 40 ;
if ( x == y )
console.log( "x is equal to y" ) ;
elseif ( x > y )
console.log( "x is greater than y" ) ;
elseif ( x < y )
console.log( "x is less than y" ) ;
}
main();
```
## Program 8:
```javascript
main(){
var x = 10 ;
if ( x >= 2 ) then
console.log (x) ;
}
main();
```
## Program 9:
```javascript
main(){
var a, b ;
scanf (a, b) ;
if ( a > b ) ;
console.log ( "This is a game" ) ;
else
console.log ( "You have to play it" ) ;
}
```

# Attempt the following:

1. If cost price and selling price of an item is input through the
keyboard, write a program to determine whether the seller has
made profit or incurred loss. Also determine how much profit
he made or loss he incurred.

1. Any integer is input through the keyboard. Write a program to
find out whether it is an odd number or even number.

1. Any year is input through the keyboard. Write a program to
determine whether the year is a leap year or not.
(Hint: Use the % (modulus) operator)
1. According to the Gregorian calendar, it was Monday on the
date 01/01/1900. If any year is input through the keyboard
write a program to find out what is the day on 1 st January of
this year.
1. A five-digit number is entered through the keyboard. Write a
program to obtain the reversed number and to determine
whether the original and reversed numbers are equal or not.
1. If the ages of Ram, Shyam and Ajay are input through the
keyboard, write a program to determine the youngest of the
three.
1. Write a program to check whether a triangle is valid or not,
when the three angles of the triangle are entered through the
keyboard. A triangle is valid if the sum of all the three angles
is equal to 180 degrees.
1. Find the absolute value of a number entered through the
keyboard.
1. Given the length and breadth of a rectangle, write a program to
find whether the area of the rectangle is greater than its
perimeter. For example, the area of the rectangle with length = 5
and breadth = 4 is greater than its perimeter.
1. Given three points (x1, y1), (x2, y2) and (x3, y3), write a
program to check if all the three points fall on one straight line. 

1. Given the coordinates (x, y) of a center of a circle and it’s radius,
write a program which will determine whether a point lies inside
the circle, on the circle or outside the circle. 
(Hint: Use sqrt( ) and pow( ) functions)
1. Given a point (x, y), write a program to find out if it lies on the
x-axis, y-axis or at the origin, viz. (0, 0).