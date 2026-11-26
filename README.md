# ANTLR4 parser for Python 3.8.20 &nbsp; [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

### About files:
 - PythonParser.g4 is the ANTLR4 parser grammar that based on the last "traditional" [Python grammar](https://docs.python.org/3.8/reference/grammar.html) which not yet written in [PEG](https://peps.python.org/pep-0617/)<br/><br/>

 - PythonLexerBase:
   - handles the Python indentations
   - creates encoding token
   - and manage many other things<br/><br/>

 ### Recent changes:
- tokenizing BOM Unicode character at the start of the file so it is skipped in the token stream
- moved encoding detection from PythonLexerBase to a separate component (grun4py)

#### [Previous changes](https://github.com/RobEin/ANTLR4-parser-for-Python-3.8/blob/main/changes.md)<br/><br/>

### Tokenization Compatibility:
The lexer was tested against the complete source code of the Python 3.8 Standard Lib directory. After some conversion, the token text list generated from all source files was compared with the token text list produced by Python's tokenizer (tokenize.py).
The two lists matched 100%. Naturally, this does not rule out the possibility that the lexer may still contain bugs.

### Limitations:
This lexer/parser is not intended to detect and report all syntax errors in the Python source code being analyzed.
The lexer and parser handle erroneous input only to the extent necessary for parsing. Therefore, when processing syntactically invalid source code, the lexer/parser does not guarantee that all errors will be detected or reported.
For reliable analysis, it is recommended to verify before running the lexer/parser that the source code conforms to the Python language rules, for example by using the appropriate version of the Python interpreter.

### Related links:
[ANTLR 4](https://www.antlr.org/)

[ANTLR4-tools](https://github.com/antlr/antlr4/blob/master/doc/getting-started.md#getting-started-the-easy-way-using-antlr4-tools)

[ANTLR 4 Documentation](https://github.com/antlr/antlr4/tree/master/doc)

[ANTLR 4 Runtime API](https://www.antlr.org/api/Java/)

[Python 3.8 Lexical Analysis](https://docs.python.org/3.8/reference/lexical_analysis.html)

[ANTLR4 parser for Python 2.7.18](https://github.com/RobEin/ANTLR4-parser-for-Python-2.7.18)

[ANTLR4 Python parser based on the official PEG grammar](https://github.com/RobEin/ANTLR4-Python-parser-by-PEG)
