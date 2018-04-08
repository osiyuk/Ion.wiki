For language and compiler, Lexer is very important. The syntax for a language is defined in terms of _abstract_ symbols, called tokens. Tokens are defined in terms of a sequence of ASCII characters. The process of syntax analysis is based on a procedure to obtain the next token.

The first big token is INT, which obtained from decimal literals, along with octal, hexadecimal and char literals

    decimal = digit {digit}
    octal = '0' digit {digit}
    hex = '0' 'x' xdigit {xdigit}
    char = ''' ['\'] ascii '''

Next token is FLOAT, which often hard to parse

    float = {digit} ['.'] {digit} ['e' ['+' | '-'] digit {digit}]

There are STR token

    string = '"' {ascii} '"'

NAME and KEYWORD tokens parsed together, the difference is if the name is presented in [keywords](https://github.com/osiyuk/Ion/blob/master/keywords.txt) set

    name = (alpha | '_') {alpha | digit | '_'}
    keyword = 'typedef' | 'enum' | 'struct' | 'union' | ...

The only left is operator tokens, there are several groups of them, basic:

    left_paren = '('
    right_paren = ')'
    left_brace = '['
    left_brace = '['
    left_brace = '['