# minilisp 的 Closure 閉包機制

* [維基百科: 閉包](https://zh.wikipedia.org/wiki/%E9%97%AD%E5%8C%85_(%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%A7%91%E5%AD%A6))

```cpp
// Searches for a variable by symbol. Returns null if not found.
static Obj *find(Obj **env, Obj *sym) { // 查表取出符號值
    for (Obj *p = *env; p != Nil; p = p->up) { // 注意：這裡會一層一層往上查表 (當下層沒查到就會往上查)
        for (Obj *cell = p->vars; cell != Nil; cell = cell->cdr) { // 查目前這層是否有該變數。
            Obj *bind = cell->car;
            if (sym == bind->car)
                return bind;
        }
    }
    return NULL;
}

// ...
// Returns a newly created environment frame. // 這就是造成 closure 的 frame
static Obj *push_env(void *root, Obj **env, Obj **vars, Obj **vals) {
    DEFINE3(map, sym, val);
    *map = Nil;
    for (; (*vars)->type == TCELL; *vars = (*vars)->cdr, *vals = (*vals)->cdr) {
        if ((*vals)->type != TCELL)
            error("Cannot apply function: number of argument does not match");
        *sym = (*vars)->car;
        *val = (*vals)->car;
        *map = acons(root, sym, val, map);
    }
    if (*vars != Nil)
        *map = acons(root, vars, vals, map);
    return make_env(root, map, env); // 注意，map 是新函數的 frame，連接到舊的 env ??
}
```