<img src= "https://github.com/thrustlang/.github/blob/main/assets/logos/new%20logo/thrustlang-logo-banner-text-italic.png" alt= "logo" style= "width: 80%; height: 80%;"></img>

# Reference Counting Runtime

<img src= "https://github.com/thrustlang/.github/blob/main/assets/standard-text-separator.png" alt= "standard-separator" style= "width: 1hv;"> </img>

``std::rt`` provides two reference counting runtimes. ``std::rt::rc`` is single threaded and stable. ``std::rt::arc`` uses atomic counter updates and requires unstable mode.

## Box and handle

A handle owns a heap box. The box stores the reference count and the value:

```thrust
struct RcBoxHeader {
    strong: usize,
    dropValue: Fn[ptr] -> s32
}

struct RcBox [T] {
    header: RcBoxHeader,
    value: T
}

struct Rc [T] {
    box: ptr[RcBox[T]]
}
```

``Arc`` uses the same layout with an ``ArcBoxHeader``.

## Operations

- ``newRc(value)`` and ``newArc(value)`` Allocate the box and return a handle with count ``1``. The dropper is resolved from the value type.
- ``newRcWithDrop(value, dropper)`` and ``newArcWithDrop(value, dropper)`` Like the previous two, but with an explicit ``Fn[ptr] -> s32`` dropper that receives the address of the value.
- ``clone(handle)`` Increments the count and returns a handle to the same box.
- ``retain(handle)`` Increments the count.
- ``release(handle)`` Consumes the handle. The last release runs the dropper and frees the box.
- ``get(handle)`` Returns ``ptr[T]`` to the value, or ``nullptr`` for an empty handle.
- ``isNull(handle)`` Returns ``true`` for an empty or consumed handle.
- ``strongCount(handle)`` Returns the current count.
- ``dropRc`` and ``dropArc`` Wrap ``release`` with ``@deallocator``, so ``@dealloc`` also works.

Handles are move-only. Copying one does not retain the box, so both slots release the same box at scope exit. Use ``clone`` to share. The compiler warns about the copies it can detect.

## Automatic release

Local variables of type ``Rc[T]`` or ``Arc[T]`` are released automatically at scope exit, on every ``return``, and on ``break`` and ``continue``. The release sets ``box = nullptr`` in the slot, so an explicit ``release`` followed by the automatic one is a no-op.

Standard collections need no dropper. The runtime resolves the deallocator of the value type from the collection modules:

```thrust
import std::rt::rc;
import std::collections::vector as vec;

fn main() s32 @public {
    var data: vec::Vector[s32] = vec::newVector[s32]();

    vec::push[s32](ref data, 1);
    vec::push[s32](ref data, 2);

    var handle: rc::Rc[vec::Vector[s32]] = rc::newRc[vec::Vector[s32]](data);

    if rc::strongCount[vec::Vector[s32]](ref handle) != 1 { return 1; }

    return 0;   // the vector buffer and the box are released here
}
```

This also holds for ``TArray``, ``VecDeque``, ``Stack``, ``Queue``, ``HashMap``, ``HashSet`` and ``TString``. These collection deallocators release the internal buffer; the contents of the elements are not released.

## User structures

A structure marked with ``@runtimeDealloc(module)`` receives a derived deallocator that releases its fields. Marked structures are created with ``newRcWithDrop`` and ``deallocatorOf``:

```thrust
import std::rt::rc;
import std::collections::vector as vec;

struct Session @runtimeDealloc(rc) {
    data: vec::Vector[s32],
    count: s32
}

fn main() s32 @public {
    var data: vec::Vector[s32] = vec::newVector[s32]();
    vec::push[s32](ref data, 1);

    var value: Session = new Session { data: data, count: 7 };

    var handle: rc::Rc[Session] = rc::newRcWithDrop[Session](value, deallocatorOf(Session));

    return 0;   // the vector buffer and the box are released here
}
```

``deallocatorOf`` is resolved in the unit that contains the call, where the structure is visible. ``newRc`` alone uses an empty dropper for structure types that are not visible to the runtime module.

## Unstable mode

``std::rt::arc`` uses the atomic builtins, so importing it requires ``-mode unstable``. ``std::rt::rc`` works in stable mode.
