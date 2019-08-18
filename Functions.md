# What would be the output of the following programs:


Program 1:
```javascript
function main(){
  console.log( "\nOnly stupids use C?" );
  display();
}
display(){
  console.log( "\nFools too use C!" );
  main();
}
```
Program 2:
```javascript
function main(){
  console.log( "\nC to it that C survives" );
  main();
}
```
Program 3:
```javascript
function main(){
  var i = 45, c ;
  c = check ( i );
  console.log( c );
}
check ( var ch ){
  if ( ch >= 45 )
    return ( 100 );
  else
    return ( 10 * 10 );
  }
```
Program 4:
```javascript
function main(){
  var i = 45, c ;
  c = multiply ( i * 1000 );
  console.log( c );
}
check ( var ch ){
  if ( ch >= 40000 )
    return ( ch / 10 );
  else
    return ( 10 );
}
```
# Answer the following:

1. Write a function to calculate the factorial value of any integer
entered through the keyboard.
1. Write a function power ( a, b ), to calculate the value of a
raised to b.

1. Any year is entered through the keyboard. Write a function to
determine whether the year is a leap year or not.

1. A positive integer is entered through the keyboard. Write a
function to obtain the prime factors of this number.
For example, prime factors of 24 are 2, 2, 2 and 3, whereas
prime factors of 35 are 5 and 7.

1. Write a function which receives a float and an int from
main( ), finds the product of these two and returns the product
which is printed through main( ).

1. Write a function that receives 5 integers and returns the sum,
average and standard deviation of these numbers. Call this
function from main( ) and print the results in main( ).

1. Write a function that receives marks received by a student in 3
subjects and returns the average and percentage of these
marks. Call this function from main( ) and print the results in
main( ).