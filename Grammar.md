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

    unary = PREFIX_OPERATOR unary
          | operand { ( POSTFIX_OPERATOR | '(' expr_list ')' | '[' expr ']' | '.' NAME ) }

    binary(q) = unary { BINARY_OPERATOR ( binary(q+1) | unary ) }

    ternary = binary(1) [ '?' binary(1) ':' ternary ]

    expr = ternary

For expression parser construction will be used precedence climbing method, so we use operator precedence table.

    expression = {UNARY_OPERATOR} operand_expression {POSTFIX_OPERATOR} {postfix_expression} {OPERATOR expression}
    operand_expression = constant_literal | compound_literal | sizeof_expression | cast_expression
    postfix_expression = '[' expression ']' | '(' expression_list ')' | '.' NAME | '->' NAME
    constant_literal = NAME | INT | FLOAT | STR
    compound_literal = [typespec] '{' expression_list '}'
    sizeof_expression = 'sizeof' '(:' type ')' | 'sizeof' '(' expression ')
    cast_expression = 'cast' '(' type ')' expression
    typespec = NAME | '(:' type ')'
    type = base_type {'*' | '[' [expression] ']'}
    base_type = NAME | func_type
    func_type = 'func' '(' [type_list] ')' [':' type]
    type_list = type {',' type}
    expression_list = expression {',' expression}