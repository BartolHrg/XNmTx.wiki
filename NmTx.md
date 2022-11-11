# NmTx (Named Text)
simple guidance for defining multiline strings  

This guide can be implemented in your programming language or in data storage file format (like JSON)

I propose that strings are defined starting with some **starting sequence**, which tells you how much is string block indented,  
block of text, each line starting with said indentation, which is then removed from the result,    
and string ends when indentation is lesser, or EOF is reached  

Recommendation: Text should be aligned with either the start or the end of the starting sequence  
When implementing, you need to state clearly what is the case  

# Examples
for `"1st line\n2nd line"`
## aligned with the start
```
s =
  "
  1st line
  2nd line
;
s = "
    1st line
    2nd line
;

s = 
  string
  1st line
  2nd line
;
s = string
    1st line
    2nd line
; 
```
## aligned with the end
```
s =
  "
   1st line
   2nd line
;
s = "
     1st line
     2nd line
;

s = 
  string
        1st line
        2nd line
;
s = string
          1st line
          2nd line
; 
```
