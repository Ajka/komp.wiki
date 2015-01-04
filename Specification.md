#**Acode**

Reserved keywords which cannot be used as names:
* while, for, foreach
* if, elseif, else
* break, cont, ret
* class
* def, extern
* new, del
* and, or, in
* null, true, false


Other tokens: 
* +, -, *, /, %, ^
* +=, -=, *=, /= 
* !=, ==, <, <=, >, >=
* &&, ||
* {,  },  (,  )
* :=, ;

Basic types:
* int
* str
* bool
* char
* double
* void

##Variable declaration:
```
type var; 
var:= value;
type var := value; 
```
Names of variables and functions should not start with a digit.  
Default value of the variable is null.   
Variable is visited in a block where is declared.

## Functions & procedures:

```
def void procedure(type att1, type att2){
    statement;   
    statement;   
    ret;


}


def type func(type att1, type att2){
    statement;
    statement;
    ret expr;
}
```
extern functions are declared as:
```
extern def type func(type attr);
```



### arrays:
```
type[size] name;
type[size][size] name;
```
example:
```
int[3] arr1;
arr1 := {1,5,2};
arr1[0] := 3;
arr1 := []; //empty
int[] arr2;
arr2 :=[4]; //size of arr2 is 4
int[5][4] arr3;

```

### set:
```
type{} name;
```
## Loops:
```
while(expr){
    ...;
}

for(int i:=0; i < n; i+=1){
    ...;
}

foreach(type name in iterable){
    ...;
}

```
-iterables are arrays and sets
## If:
```
if(expr1){
   ...;
}
elseif(expr2){
   ...;
}
else{
   ...; 
}
```

### Classes:
```
class Name(){
   type variables;
   def functions;
}
```
### Contructor & Desstructor:
Constructor:
```
new Name(type attr);
```
Destructor:
```
del Name(type attr);
```





 