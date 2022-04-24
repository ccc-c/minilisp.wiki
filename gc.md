# minilisp 的垃圾蒐集

* [理論基礎: 图解GC(垃圾回收)复制算法加强版（1）Cheney的复制算法](https://blog.csdn.net/MrLiii/article/details/113521913)

* 程式: https://github.com/ccc-c/minilisp/blob/master/ccc/gc.c

```cpp

// Implements Cheney's copying garbage collection algorithm.
// http://en.wikipedia.org/wiki/Cheney%27s_algorithm
static void gc(void *root) {
    assert(!gc_running);
    gc_running = true; // 開始垃圾蒐集

    // Allocate a new semi-space.
    from_space = memory;
    memory = alloc_semispace();

    // Initialize the two pointers for GC. Initially they point to the beginning of the to-space.
    scan1 = scan2 = memory;

    // Copy the GC root objects first. This moves the pointer scan2.
    forward_root_objects(root); // 移動 root 環境的物件

    // Copy the objects referenced by the GC root objects located between scan1 and scan2. Once it's
    // finished, all live objects (i.e. objects reachable from the root) will have been copied to
    // the to-space.
    while (scan1 < scan2) { // 將 root 指向的物件從 scan1 (FROM) 搬到 scan2 (to) 去
        switch (scan1->type) {
        case TINT:
        case TSYMBOL:
        case TPRIMITIVE:
            // Any of the above types does not contain a pointer to a GC-managed object.
            break;
        case TCELL:
            scan1->car = forward(scan1->car); // 每個 list 的 car, cdr 都搬到新位址
            scan1->cdr = forward(scan1->cdr);
            break;
        case TFUNCTION:
        case TMACRO:
            scan1->params = forward(scan1->params); // 每個 macro 的 params, body, env 都搬到新位址
            scan1->body = forward(scan1->body);
            scan1->env = forward(scan1->env);
            break;
        case TENV:
            scan1->vars = forward(scan1->vars); // 每個 env 的 vars, up 都搬到新位址
            scan1->up = forward(scan1->up);
            break;
        default:
            error("Bug: copy: unknown type %d", scan1->type);
        }
        scan1 = (Obj *)((uint8_t *)scan1 + scan1->size); // 前進到下一個物件
    }

    // Finish up GC. // 結束垃圾蒐集
    munmap(from_space, MEMORY_SIZE);
    size_t old_nused = mem_nused;
    mem_nused = (size_t)((uint8_t *)scan1 - (uint8_t *)memory);
    if (debug_gc)
        fprintf(stderr, "GC: %zu bytes out of %zu bytes copied.\n", mem_nused, old_nused);
    gc_running = false;
}

```

其中的 forward 函數

```cpp
// Moves one object from the from-space to the to-space. Returns the object's new address. If the
// object has already been moved, does nothing but just returns the new address.
static inline Obj *forward(Obj *obj) { // 將 obj 從 from 區移到 to 區
    // If the object's address is not in the from-space, the object is not managed by GC nor it
    // has already been moved to the to-space.
    ptrdiff_t offset = (uint8_t *)obj - (uint8_t *)from_space;
    if (offset < 0 || MEMORY_SIZE <= offset)
        return obj;

    // The pointer is pointing to the from-space, but the object there was a tombstone. Follow the
    // forwarding pointer to find the new location of the object.
    if (obj->type == TMOVED) // 已經移過去了，不用再移
        return obj->moved;

    // Otherwise, the object has not been moved yet. Move it. // 還沒移過去，開始移
    Obj *newloc = scan2; // 目標位址
    memcpy(newloc, obj, obj->size); // 移過去
    scan2 = (Obj *)((uint8_t *)scan2 + obj->size); // 將 scan2 往後移動

    // Put a tombstone at the location where the object used to occupy, so that the following call
    // of forward() can find the object's new location.
    obj->type = TMOVED;  // 標示該物件已完成移動
    obj->moved = newloc; // 標示該物件的新位址
    return newloc;       // 傳回該物件的新位址
}

```
