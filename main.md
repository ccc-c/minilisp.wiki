# 主程式

```cpp

int main(int argc, char **argv) {
    // Debug flags
    debug_gc = getEnvFlag("MINILISP_DEBUG_GC");
    always_gc = getEnvFlag("MINILISP_ALWAYS_GC");

    // Memory allocation
    memory = alloc_semispace();

    // Constants and primitives
    Symbols = Nil;
    void *root = NULL;
    DEFINE2(env, expr);
    *env = make_env(root, &Nil, &Nil); // 創建 root 環境
    define_constants(root, env);  // 定義常數
    define_primitives(root, env); // 定義基本運算

    // The main loop // 主迴圈
    for (;;) {
        *expr = read_expr(root); // 讀取一個運算式 (...)
        if (!*expr) // 沒有運算式了，離開！
            return 0;
        if (*expr == Cparen)
            error("Stray close parenthesis"); // 括號位置錯誤 )
        if (*expr == Dot) // 點 . 位置錯誤
            error("Stray dot");
        print(eval(root, env, expr)); // 執行該運算式
        printf("\n");
    }
}
```