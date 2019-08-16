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