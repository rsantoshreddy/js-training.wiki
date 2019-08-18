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