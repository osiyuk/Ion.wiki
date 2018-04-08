For language and compiler, Lexer is very important. The syntax for a language is defined in terms of _abstract_ symbols, called tokens. Tokens are defined in terms of a sequence of ASCII characters. The process of syntax analysis is based on a procedure to obtain the next token.

The first big token is INT, which obtained from decimal literals, along with octal, hexadecimal and char literals

    INT = decimal | octal | hex | char
    decimal = digit {digit}
    octal = '0' digit {digit}
    hex = '0' 'x' xdigit {xdigit}
    char = ''' (ascii | escaped) '''
    escaped = '\' ('0' | '"' | ''' | '\' | 'n' | 'r' | 't' | 'v')

Next token is FLOAT, which often hard to parse, hexadecimal floats are not supported

    FLOAT = {digit} ['.'] {digit} [exp]
    exp = 'e' ['+' | '-'] digit {digit}

There are STR token

    STR = '"' {ascii | escaped} '"'

NAME and KEYWORD tokens parsed together, the difference is if the name is presented in [keywords](https://github.com/osiyuk/Ion/blob/master/keywords.txt) set

    NAME = (alpha | '_') {alpha | digit | '_'}
    KEYWORD = 'typedef' | 'enum' | 'struct' | 'union' | ...

The only left is operator tokens, there are several groups of them, for example:

    INC = '+' '+'
    MUL = '*'
    MUL_ASSIGN = '*' '='
    LOGICAL_AND = '&' '&'
    RSHIFT = '>' '>'

More operators, details and test are available in [lex.c](https://github.com/osiyuk/Ion/blob/master/lexing.h) itself.