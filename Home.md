#SVEmbedJSON

![](https://img.shields.io/badge/license-MIT-green)

JSON embedded in SystemVerilog

## Introduction

JSON allows representation of data as lists and dictionaries and can be directly mapped to SystemVerilog data structures. Giving semantic meaning to the data is upto the user. It can represent configuration, packets, or even sequence scheduling.

The JSON parsing library is implemented in SystemVerilog but is generated from the grammar specification of JSON. 

## Reference

1. [ECMA-404](https://www.ecma-international.org/publications/files/ECMA-ST/ECMA-404.pdf)
1. [RFC-8259](https://www.rfc-editor.org/rfc/rfc8259.txt)
1. [json-tutorial](https://github.com/miloyip/json-tutorial)
1. IEEE1800-IEEE Standard for SystemVerilog

## Development

JSON literals are of the type boolean, string, or a number. Only the ascii set is supported in string. 
Composite types are lists and dictionaries implemented as SystemVerilog queues and associative arrays.

### API Description

The json object is held in the `Val_` type.

### JSON library usage

The following are some usage examples:

```
    import json_pkg::*;

    JSON parse_tree;
    Interp i = new();
    Val_ val = new();

    string json_str = "{ \"a\" : [ 1, 2, \"array_added_text\" ],\n \"f\" : false, \"i\" : 123, \"n\" : null,\n \"o\" : { \"2\" : 2, \"3\" : 3,\n \"inner_obj\" : { \"auth\" : \"zcr\", \"grade\" : 5 } }\n , \"s\" : \"abc\", \"t\" : true }          \n";

    parse_tree = psJSON(json_str);

    if (parse_tree) begin
      i.interpret(parse_tree);
      val = i.get_json_val();
    end
```

### Compile flow
```
make -C src
```
to compile and run a simple json parse.
