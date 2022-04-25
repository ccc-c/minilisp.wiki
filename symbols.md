## 符號表

注意：符號表和 env (frame) 是不同的，符號表只有一份，但 env 則是個堆疊。

```cpp
// The list containing all symbols. Such data structure is traditionally called the "obarray", but I
// avoid using it as a variable name as this is not an array but a list.
static Obj *Symbols;
// ...
// May create a new symbol. If there's a symbol with the same name, it will not create a new symbol
// but return the existing one.
static Obj *intern(void *root, char *name) { // 如果 name 變數存在，就傳回該變數，否則創建 name 為新變數
    for (Obj *p = Symbols; p != Nil; p = p->cdr)
        if (strcmp(name, p->car->name) == 0)
            return p->car;
    DEFINE1(sym);
    *sym = make_symbol(root, name);
    Symbols = cons(root, sym, &Symbols);
    return *sym;
}
// ...
// Copies the root objects. // 移動 root 環境的物件
static void forward_root_objects(void *root) {
    Symbols = forward(Symbols); // 移動符號表到新記憶體區
    for (void **frame = root; frame; frame = *(void ***)frame) // 移動 frame 到新記憶體區
        for (int i = 1; frame[i] != ROOT_END; i++)
            if (frame[i])
                frame[i] = forward(frame[i]);
}
// ...
int main(int argc, char **argv) {
    Symbols = Nil;
// ...
```