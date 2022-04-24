# minilisp 的解譯器

## 主運算函數 eval()

```cpp
// Evaluates the S expression.
static Obj *eval(void *root, Obj **env, Obj **obj) {
    switch ((*obj)->type) {
    case TINT:
    case TPRIMITIVE:
    case TFUNCTION:
    case TTRUE:
    case TNIL:
        // Self-evaluating objects
        return *obj; // 基本型態，直接傳回
    case TSYMBOL: { 
        // Variable
        Obj *bind = find(env, *obj); // 變數，查出其值後傳回
        if (!bind)
            error("Undefined symbol: %s", (*obj)->name);
        return bind->cdr;
    }
    case TCELL: {
        // Function application form // 函數
        DEFINE3(fn, expanded, args);
        *expanded = macroexpand(root, env, obj); // 先執行巨集展開
        if (*expanded != *obj) // 若展開後不同
            return eval(root, env, expanded); // 則運算展開後的式子
        *fn = (*obj)->car; // 否則取出頭部
        *fn = eval(root, env, fn); // 運算頭部
        *args = (*obj)->cdr; // 再取出尾部
        if ((*fn)->type != TPRIMITIVE && (*fn)->type != TFUNCTION) // 頭部必須是函數
            error("The head of a list must be a function");
        return apply(root, env, fn, args); // 執行該函數 fn(args)
    }
    default:
        error("Bug: eval: Unknown tag type: %d", (*obj)->type);
    }
}
```

## 函數 apply

函數 apply 主體

```cpp
// Apply fn with args.
static Obj *apply(void *root, Obj **env, Obj **fn, Obj **args) { // (fn (params) args) => 呼叫 fn(params=args)
    if (!is_list(*args))
        error("argument must be a list");
    if ((*fn)->type == TPRIMITIVE) // 如果是基礎函數
        return (*fn)->fn(root, env, args); // 呼叫對應 C 語言函數
    if ((*fn)->type == TFUNCTION) { // 如果是自定義函數
        DEFINE1(eargs);
        *eargs = eval_list(root, env, args); // 計算展開 args 參數
        return apply_func(root, env, fn, eargs); // 將算完的參數帶入
    }
    error("not supported");
}
```

其中 apply_func() 會創建新一層的 env ，完成 closure 機制

```cpp
static Obj *apply_func(void *root, Obj **env, Obj **fn, Obj **args) { // 呼叫 fn(args)
    DEFINE3(params, newenv, body);
    *params = (*fn)->params;
    *newenv = (*fn)->env;
    *newenv = push_env(root, newenv, params, args); // 每個函數都會創建一個新的 frame (env),把 params 綁到 args
    // 注意： env 是附屬於 fn 的，每個函數都有自己的 env
    *body = (*fn)->body;
    return progn(root, newenv, body); // 以 newenv 為環境執行 body，這就是 closure 的實作方式
}

```

