***Ion syntax***

Like C language, program written in Ion composed of declarations, statements and expressions. While [C grammar](https://cs.wmich.edu/~gupta/teaching/cs4850/sumII06/The%20syntax%20of%20C%20in%20Backus-Naur%20form.htm) is written in a _left recursive_ manner for parser generators, Ion grammar has less importance, because parser is hand-written LL(1). So, grammar for Ion is purely informative and can differ from the real parser.

***Expressions***

Expression parser uses precedence climbing method for binary operators. Operator precedence is [hard-coded](https://github.com/osiyuk/Ion/blob/f8250f5abf57020a56746e1d172ed5b539752144/parser.h#L126) in procedure and can easily be changed over time.

    operand = '(' expr ')'
            | NAME
            | INT
            | FLOAT
            | STR
            | 'sizeof' '(' ( ':' type | expr ) ')'
            | 'cast' '(' type ')' expr

    postfix = POSTFIX_OPERATOR
            | '.' NAME
            | '[' expr ']'
            | '(' [ expr_list ] ')'

    unary = PREFIX_OPERATOR unary
          | operand { postfix }

    binary(q) = unary { BINARY_OPERATOR ( unary | binary(HIGHEST_PRECEDENCE) ) }

    ternary = binary(HIGHEST_PRECEDENCE) [ '?' binary(HIGHEST_PRECEDENCE) ':' ternary ]

    expr = ternary { ASSIGN_OPERATOR expr }

    expr_list = expr { ',' expr }

***Type specifiers***

    basetype = '(' type ')'
             | NAME
             | 'func' '(' [ type_list ] ')' [ ':' type ]

    type_modifier = 'const'
                  | '*'
                  | '[' [ expr ] ']'

    type = basetype { type_modifier }

    type_list = type { ',' type }

***Statements***

Statement is lexical unit that cannot appear in expression context.

    stmt = 'break'
         | 'continue'
         | 'return' expr
         | 'if' '(' expr ')' stmt [ 'else' stmt ]
         | 'while' '(' expr ')' stmt
         | 'do' stmt 'while' '(' expr ')'
         | 'for' '(' [ stmt_list ] ';' [ expr ] ';' [ stmt_list ] ')' stmt
         | 'switch' '(' expr ')' '{' { switch_case } '}'
         | '{' { stmt } '}'
         | expr

    stmt_list = stmt { ',' stmt }

    switch_case = ( 'case' expr | 'default' ) ':' { stmt }

***Declarations***

There are no such thing as _Declaration vs. Definition_, because declarations is order-independent, you do not need definition thing. If you declare function, you provide its body, if you declare new type, you can use as a base type, that will be declared later or even in different file.

    decl = 'typedef' NAME '=' type
         | 'enum' NAME '{' enum_items '}'
         | 'struct' aggregate_decl
         | 'union' aggregate_decl
         | 'const' NAME '=' expr
         | 'var' var_decl
         | 'func' func_decl

    enum_items = enum_item { [ ',' ] enum_item } [ ',' ]
    enum_item = NAME [ '=' expr ]

    aggregate_decl = NAME '{' { NAME ':' type } '}'

    var_decl = NAME ( '=' expr | ':' type [ '=' expr ] )

    func_decl = NAME '(' [ func_param_list ] ')' [ ':' type ] '{' { stmt } '}'
    func_param_list = func_param { ',' func_param }
    func_param = NAME ':' type