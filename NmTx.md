# NmTx (Named Text)
simple guidance for defining multiline strings  

I propose that strings are defined starting with some sequence,  
indentation is stripped from each line  
and string ends when indentation is lesser, or EOF is reached  

One note: each line starts with the same indentation as the starting sequence + 1 space

example  
```
   |:
   |  1st line
   | 2nd line
   |no longer part of the text
```
gives `" 1st line\n2nd line"`  


More formally  
Let `i` = all characters on the line before the starting sequence (in the example above 4 spaces + '|')  
Let `s` = starting sequence (in the example above `:`)  
Let `lines[i]` = i-th line of stored text (in the example above `lines[1] = " 1st line"` (assuming 1-indexed))  
representation of the text is (in Python syntax) `i + s + "\n" + "".join(i + " " + line for line in lines)`
