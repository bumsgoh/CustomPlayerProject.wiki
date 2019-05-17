C API 로 작업하려면 스위프트 객체 참조를 raw Pointer로 변경하거나 raw Pointer로 부터 참조해야한다. 스위프트 Unmanaged struct는 이러한 작업을 위한 표준 도구이다.

**Overview**
Getting Swift references into and out of the world of C encompasses two separate tasks.

스위프트 참조는 두개의 다른 작업으로 대표되는 C의 세계에서 이루어진다.

첫번째 작업은 바로 객체 참조를 void* raw byte 로 변환하거나 void *를 다시 객체 참조로 바꾸는 것이다. 스위프트의 객체 참조가 포인터로 이루어져있기 때문이 이러한 방식은 꽤나 명백하다. 그저 어떤 타입으로 가져올지만 정해주면 되는것이다. 이러한 작업은 unsafeBitCast로 하게되며 웬만하면 추천하지 않는 방식이다. 만약 이런 세부사항이 변하기라도 하면 문제가 생길것이기 때문에 Unmaged를 사용하게 된다.

두번째 작업은 스위프트가 확인할 수 없는 포인터를 사용하는 메모리 매니지먼트를 만들어 내는 것이다. 스위프트 ARC 메모리 매니지먼트는  retain, release 호출을 적절히 넣어주기 위해서 컴파일러가  각 객체에 대한 참조를 관리하는 것을 요구한다. 일단 포인터가 C로 전달되면 더이상 메모리 매니지먼트가 이러한 작업을 해줄 수 없다. 대신에 프로그래머가 수동으로 각 단계마다 어떻게 메모리 관리를 할지 시스템에게 꼭 알려주어야 한다. Unmanaged는 이러한 작업을 도와주게 된다. Unmanaged는 객체에 대한 참조를 감싸고 있고 Unmanaged 값을 장기간 잡고있을 수 있게해준다. 하지만 보통은 잠시동안 한시적으로 사용한다.

**From Swift to C**

스위프트 객체 참조를 C로 넘기기 위해서 프로그래머는 해당 객체 참조로 부터 Unmanaged 값을 만들어줘야 하며 그다음 raw Pointer를 요청하면 된다. Unmanaged를 생성하는데에 두가지 방법이 있는데 어떤 것이 필요한지 알기 위해서는 각 시스템의 메모리 매니지먼트 요구사항을 알아내야 한다.

 `Unmanaged.passRetained(obj)` 를 사용하는것은 unbalanced retain 를 객체에 대하여 실행한다. 이것은  포인터를 전달하는 C API가 어떤것이든 효과적으로 주도권을 넘겨주게 된다.

Using `Unmanaged.passRetained(obj)` will perform an unbalanced retain on the object. This effectively confers ownership on whatever C API you're passing the pointer to. It must be balanced with a release at a later point, or the object will leak.

Using `Unmanaged.passUnretained(obj)` will leave the object's retain count unchanged. This does not confer any ownership on the C API you pass the pointer to. This is suitable when passing to a C API which takes ownership internally (for example, passing an object into a `CFArray` which will retain it) and when passing to a C API which uses the value immediately but doesn't hold onto it long-term. If you pass such a value to a C API that holds the pointer long-term and doesn't take ownership, your object may be deallocated prematurely resulting in a crash or worse.

Once you have the `Unmanaged` value, you can obtain a raw pointer from it using the `toOpaque` method. Since you already decided how memory management needs to be handled, there's only one call here, and no decisions to make at this point.

Here's an example of how you'd get a raw pointer with ownership:

```
    let ptr = Unmanaged.passRetained(obj).toOpaque()
    FunctionCall(ptr)
```

And here's an example without ownership:

```
    let ptr = Unmanaged.passUnretained(obj).toOpaque()
    FunctionCall(ptr)
```

In both cases, `ptr` is an `UnsafeMutableRawPointer` which is Swift's equivalent to C's `void *`, and can be passed into C APIs.

**From C to Swift**
To retrieve a reference from C into Swift code, you create an `Unmanaged` value from the raw pointer, then take a reference from it. There are two ways to take a reference: one which consumes an unbalanced retain, and once which performs no memory management.

To create the `Unmanaged` value, use `fromOpaque`. Unlike `passRetained` and `passUnretained`, you must specify the generic type for `Unmanaged` when using `fromOpaque` so that the compiler knows which class you're expecting to receive.

Once you have the `Unmanaged` value, you can get a reference out of it. Using `takeRetainedValue` will perform an unbalanced release, which will balance an unbalanced retain previously performed with `passRetained`, or by C code which confers ownership on your code. Using `takeUnretainedValue` will obtain the object reference without performing any retain or release.

Here's an example of getting a reference from a pointer while performing an unbalanced release:

```
    let obj = Unmanaged<MyClass>.fromOpaque(ptr).takeRetainedValue()
    obj.method()
```

And without a retain or release:

```
    let obj = Unmanaged<MyClass>.fromOpaque(ptr).takeUnretainedValue()
    obj.method()
```

**Patterns**
It's possible to use `Umanaged` in a one-sided way, with C APIs which take a pointer and do stuff with it, or which return a pointer. But the most common way to use `Unmanaged` is with C APIs which pass around a context pointer. In this situation, you control both sides, and you need to figure out your memory management to avoid crashing or leaking. How you do that will depend on what you're doing. There are a few fundamental patterns to use.

**Synchronous Callback**
Some APIs call you back immediately with your context pointer, completing all of their work before they return. In this case, you can pass the object unretained, and take it unretained. For example, here's some code that calls `CFArrayApplyFunction` and calls a method on `self` for each element in the array:

```
    let context = Unmanaged.passUnretained(self).toOpaque()
    let range = CFRangeMake(0, CFArrayGetCount(array))
    CFArrayApplyFunction(array, range, { element, context in
        let innerSelf = Unmanaged<MyClass>.fromOpaque(context!).takeUnretainedValue()
        innerSelf.method(element)
    }, context)
```

Because the function runs immediately, and we know that `self` will stay alive for the duration, we don't need to do any memory management on it.

**Asynchronous One-Shot Callback**
Some APIs perform a single callback later on, for example to inform you that some task has completed. In this case, you want to retain going in, and release in the callback. Here's an example using `CFHost` to perform asynchronous DNS resolution. As a bonus, this code also contains a one-sided use of `Unmanaged`to retrieve the return value of `CFHostCreateWithName`.

It starts by creating the host. `CFHostCreateWithName` returns an `Unmanaged`, presumably because it hasn't had any curated bridging done to it. Since it returns a value that we own, we use `takeRetainedValue()` on it to get the underlying value out:

```
    let host = CFHostCreateWithName(nil, "mikeash.com" as CFString).takeRetainedValue()
```

We need a context to pass to the host object. We'll ignore all fields of this context except `info`, which is the raw pointer where we'll put the pointer to `self`:

```
    var context = CFHostClientContext()
    context.info = Unmanaged.passRetained(self).toOpaque()
```

We'll set the callback using `CFHostSetClient`:

```
    CFHostSetClient(host, { host, typeInfo, error, info in
```

Here, we retrieve `self` passed through `info` by using `Unmanaged` again. Since we passed it retained, we use `takeRetainedValue` here to balance it out. We can then use the resulting reference.

```
        let innerSelf = Unmanaged<MyClass>.fromOpaque(info!).takeRetainedValue()
        innerSelf.resolved(host)
    }, &context)
```

This code starts the asynchronous resolution process:

```
    CFHostScheduleWithRunLoop(host, CFRunLoopGetCurrent(), CFRunLoopMode.commonModes.rawValue)
    CFHostStartInfoResolution(host, .addresses, nil)
```

**Asynchronous Multi-Shot Callback**
Finally, some APIs take a callback which they invoke many times later on. To handle this, you need to retain going in to ensure that the object stays alive. You must *not* release in the callback, since the first callback would destroy the object and leave subsequent callbacks with a pointer to junk. Instead, you must release the value later on, when all of the callbacks are done. Typically the API will provide a separate destruction callback to handle this.

Here's an example using `CFRunLoopTimer` to perform a task once per second. It starts by creating a context and filling out the `info` field like above:

```
    var context = CFRunLoopTimerContext()
    context.info = Unmanaged.passRetained(self).toOpaque()
```

This example also fills out the context's `release` field. In the `release` callback, it uses `fromOpaque` to get an `Unmanaged` for the `info` pointer, and then calls `release` to balance the retain:

```
    context.release = { Unmanaged<MyClass>.fromOpaque($0!).release() }
```

It then creates the timer and passes a callback:

```
    let timer = CFRunLoopTimerCreate(nil, 0, 1, 0, 0, { timer, info in
```

It retrieves `self` using `Unmanaged`. It uses `takeUnretainedValue` here, since we don't want to modify the object's retain count:

```
        let innerSelf = Unmanaged<MyClass>.fromOpaque(info!).takeUnretainedValue()
        innerSelf.doStuff()
    }, &context)
```

Finally, it adds the timer to the runloop so the timer will fire:

```
    CFRunLoopAddTimer(CFRunLoopGetCurrent(), timer, CFRunLoopMode.commonModes)
```

**Miscellaneous Functionality**
Most of what you need from `Unmanaged` can be done using `fromOpaque`, `passRetained`, `passUnretained`, `takeRetainedValue`, `takeUnretainedValue`, and `toOpaque`. However, `Unmanaged` also exposes methods for performing memory management directly on objects without the window dressing of passing or taking values. We saw that briefly in the previous example with the call to `release`. `Unmanaged` provides three plain memory management calls:

- `retain`
- `release`
- `autorelease`

These all do exactly what their names indicate. It's rare to need these, aside from `release` to balance retains as shown above, but they're there if you do.

**Conclusion**
One of Swift's great strengths is the smoothness with which it interoperates with C code. The `Unmanaged`API is a key component of that. Unfortunately, it requires the programmer to make memory management decisions as pointers move in and out of Swift, but that's an inherent part of the job it does. Once you have the memory management figured out, it's mostly straightforward to use.

원본 사이트 ref: https://www.mikeash.com/pyblog/friday-qa-2017-08-11-swiftunmanaged.html