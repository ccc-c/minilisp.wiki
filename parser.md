# minilisp 的語法剖析 parser

```cpp

static Obj *read_expr(void *root) { // 讀取一個 expr = (...)
    for (;;) {
        int c = getchar();
        if (c == ' ' || c == '\n' || c == '\r' || c == '\t')
            continue;
        if (c == EOF)
            return NULL;
        if (c == ';') {
            skip_line();
            continue;
        }
        if (c == '(')
            return read_list(root);
        if (c == ')')
            return Cparen;
        if (c == '.')
            return Dot;
        if (c == '\'')
            return read_quote(root);
        if (isdigit(c)) // 數值
            return make_int(root, read_number(c - '0'));
        if (c == '-' && isdigit(peek())) // 負號開頭的數值
            return make_int(root, -read_number(0));
        // 注意，任何一個 id 都是 symbol，除非用 ' quote ，否則查不到的話，就會創建新符號
        if (isalpha(c) || strchr(symbol_chars, c)) // symbol 名稱符號
            return read_symbol(root, c);
        error("Don't know how to handle %c", c);
    }
}

```