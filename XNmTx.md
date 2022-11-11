# XNmTx (Extended Named Text)
Format for sharing data (like JSON)  

There are a few data types: string, number, bool, and null.  
Data has a hierarchy (making a tree-like structure).  
Children are ordered, meaning that  
Each child can be accessed by index, or by name (if it has one)  

# Data Types
* string  
  * normal (JSON)  
    defined like a string in JSON `" 1st line\n2nd line"`  
  * raw (1 line)  
    starts with ':', spans a single line  `: 1st and only line`
  * raw (multiple lines)  
    implementing NmTx  
    - starting sequence is single ':' (nothing can be on the same line after it),  
    - text is aligned with the end,   
    - the indentation can only be whitespace  
* number  
  * decimal (float or int)  
    `# -123 456`  
    `# 1.4e+16`  
  * hex `x FF 20 7a`  
  * oct `o 1756`  
  * bin `b 101001`  
* bool  
  `? true`  
  `? false`  
* null  
  has no representation, simply leave blank  

## Examples  
```
.normal string {
    "1st line\n2nd line"
}
.raw single line {
    :1st and only line
}
.raw multiple lines {
    :
     1st line
     2nd line
}
\\ numbers and bool are well explained above
.null {}
```

# Nodes
Has the name, and the body.  
The body can have children and data.  
Ordering of children is significant (so the children can be accessed either with an index or a name (if they have it)).  
Data can be anywhere before, after, or between children.  
The name is everything between dot(.) and open brace({), but with trimmed whitespace at both ends (and null if empty after trim).  

## Examples

```
.name {
    :data of this node
    .child {}
    .2nd child {}
}
```
anonymous
```
. {
    ...
}
```
list of primitives
```
.list [
    # 123
    # 456
    :a bit of text
]
\\ shorhand for
.list {
    .{
        # 123
    }
    .{
        # 456
    }
    .{
        :a bit of text
    }
}
```

# Comments
```
\* with opening and closing *\
\\single line
\\
 multiple
 lines
```
Those behave like normal, raw single-line, and raw multi-line strings respectively  
Comments cannot appear inside the name of the node or inside a string (because they would be misinterpreted)  

# Parsing

Parsing should produce something like the following data structure  
```kt
class XNmTx {
    data: String | Int | Decimal | Bool | null;
    get(name: String) -> XNmTx;
    get(index: Int) -> XNmTx;
    children: Iterable<XNmTx>;
    children_with_index: Iterable<(Int, XNmTx)>;
    children_with_name: Iterable<(String?, XNmTx)>;
    children_with_all: Iterable<(Int, String?, XNmTx)>;
    // optional fields
    name: String?;
    parent: XNmTx?;
    representation: enum { JsonStr, RawSingle, RawMulti, DecNum, HexNum, OctNum, BinNum, Bool, Null };
    // or even
    representation: (data) -> String;
}
```