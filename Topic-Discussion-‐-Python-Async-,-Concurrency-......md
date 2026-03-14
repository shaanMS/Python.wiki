# 🔄 Python Async — Coroutine, Task, Future
## Conceptual Explanation + Diagrams + Mini Snippets

---

## 🎯 Teen Concepts — Ek Nazar Mein

| Concept | Definition | Code |
|--------|------------|------|
| **Coroutine** | `async def` function ka **execution object** | `coro = my_func()` |
| **Task** | Coroutine ko **schedule** karna | `task = create_task(coro)` |
| **Future** | Future result ka **container** | `future = loop.create_future()` |

---

# 1️⃣ Coroutine — Foundation

## 🤔 Kya Hai?

**Coroutine** = Ek special function jo **pause** aur **resume** ho sakta hai

### 📝 Snippet

```python
async def fetch_data():    # Coroutine function
    await asyncio.sleep(1)  # Pause here
    return "data"           # Resume later

# 📦 Coroutine object (abhi run nahi hua)
coro = fetch_data()
print(type(coro))  # <class 'coroutine'>
```

### 🔄 Visual Flow

```mermaid
graph LR
    A[async def] -->|Call| B[Coroutine Object]
    B -->|await| C[Pause ⏸️]
    C -->|Resume| D[Result 🎯]
    
    style A fill:#f9f,stroke:#333
    style B fill:#bbf,stroke:#333
    style C fill:#fdb,stroke:#333
```

---

# 2️⃣ Task — Execution Manager

## 🤔 Kya Hai?

**Task** = Coroutine ko **event loop** mein schedule karna

### 📝 Snippet

```python
async def work(name, delay):
    await asyncio.sleep(delay)
    print(f"{name} done")

async def main():
    # 🎯 Tasks create karo
    task1 = asyncio.create_task(work("Task1", 2))
    task2 = asyncio.create_task(work("Task2", 1))
    
    # ⏳ Dono ka wait karo
    await task1
    await task2
```

### 🔄 Visual Flow

```mermaid
graph TD
    subgraph "Event Loop"
        direction LR
        T1[Task 1 🔴] -->|await sleep| P1[Paused]
        T2[Task 2 🟢] -->|running| R2[Complete]
        P1 -->|2s later| R1[Complete]
    end
    
    style T1 fill:#f66,stroke:#333
    style T2 fill:#6f6,stroke:#333
```

---

# 3️⃣ Future — Promise of Result

## 🤔 Kya Hai?

**Future** = Ek **container** jisme **result baad mein ayega**

### 📝 Snippet

```python
async def future_example():
    # 🎁 Empty future
    loop = asyncio.get_running_loop()
    future = loop.create_future()
    
    # ⏰ 2 sec baad result set
    loop.call_later(2, future.set_result, "Done!")
    
    # 🔓 Wait for result
    result = await future  # Yahan pause
    print(result)  # "Done!"
```

### 🔄 Visual Flow

```mermaid
stateDiagram-v2
    [*] --> Pending: Future()
    
    Pending --> Done: set_result()
    Pending --> Cancelled: cancel()
    
    Done --> [*]: result = await future
    Cancelled --> [*]: raise CancelledError
```

---

# 4️⃣ Relationship — Teenon Ka Connection

## 🔗 Coroutine → Task → Future

### 📝 Snippet

```python
import asyncio

async def cook():
    await asyncio.sleep(1)
    return "🍲 Food"

async def main():
    # 1️⃣ Coroutine object
    coro = cook()
    print(f"1. {type(coro)}")  # coroutine
    
    # 2️⃣ Task (Coroutine + Future)
    task = asyncio.create_task(coro)
    print(f"2. {type(task)}")  # Task
    
    # 3️⃣ Task is Future
    print(f"3. Is Task Future? {isinstance(task, asyncio.Future)}")
    
    # 4️⃣ Result from Future
    result = await task
    print(f"4. {result}")

asyncio.run(main())
```

### 🔄 Visual Flow

```mermaid
graph LR
    subgraph Hierarchy
        A[Coroutine] -->|create_task| B[Task]
        B -->|is a| C[Future]
    end
    
    subgraph Flow
        D[async def] -->|call| E[Coroutine Obj]
        E -->|schedule| F[Task]
        F -->|await| G[Result]
    end
```

---

# 5️⃣ Real Restaurant Analogy 🍽️

## 📝 Snippets with Story

```python
# 🎯 Coroutine = Order
async def make_pizza():
    await asyncio.sleep(2)  # Oven mein pak raha
    return "🍕 Pizza ready"

# 🎯 Task = Kitchen mein order lagana
async def restaurant():
    # Multiple orders ek saath
    order1 = asyncio.create_task(make_pizza())  # 👨‍🍳 Chef 1
    order2 = asyncio.create_task(make_pizza())  # 👩‍🍳 Chef 2
    
    # 🎁 Future = Jab order ready hoga
    pizza1 = await order1  # Future se result
    pizza2 = await order2
```

### 🔄 Visual Flow

```mermaid
graph TD
    subgraph Restaurant
        C1[Customer 1] -->|Order Pizza| K[Kitchen 👨‍🍳]
        C2[Customer 2] -->|Order Pizza| K
        
        K -->|Task 1| Chef1[Chef 1]
        K -->|Task 2| Chef2[Chef 2]
        
        Chef1 -->|2 min| O1[Oven 1]
        Chef2 -->|2 min| O2[Oven 2]
        
        O1 -->|Future 1| R1[🍕 Ready]
        O2 -->|Future 2| R2[🍕 Ready]
    end
```

---

# 6️⃣ Important Observations

## 📝 Key Points with Code

```python
# 1️⃣ Task = Future + Coroutine
task = asyncio.create_task(some_coro())
print(isinstance(task, asyncio.Future))  # True

# 2️⃣ Future manually complete kar sakte ho
future = asyncio.Future()
future.set_result("Manual result")
print(await future)  # "Manual result"

# 3️⃣ Task automatically complete hota hai
task = asyncio.create_task(async_func())
# No need to set_result manually

# 4️⃣ Await = Future se result lena
result = await task  # task ek Future hai
```

---

# 7️⃣ Quick Comparison Table

| Feature | Coroutine | Task | Future |
|--------|-----------|------|--------|
| **Creation** | `func()` | `create_task()` | `Future()` |
| **Auto-run** | ❌ | ✅ | ❌ |
| **Set result** | N/A | Auto | `set_result()` |
| **Cancel** | ❌ | ✅ | ✅ |
| **Awaitable** | ✅ | ✅ | ✅ |

---

# 8️⃣ Mini Cheat Sheet

```python
# 📝 1. Coroutine banana
async def my_func():
    return 42

# 📦 2. Coroutine object
coro = my_func()

# 🎯 3. Task banana
task = asyncio.create_task(my_func())

# 🔓 4. Result lena
result = await my_func()   # Direct
# ya
result = await task         # Through task

# 🚀 5. Multiple ek saath
results = await asyncio.gather(
    task1, task2, task3
)

# 🎁 6. Future manually
future = asyncio.Future()
future.set_result("done")
result = await future
```

---

## ✅ Summary — Ek Line Mein

| Concept | Ek Line |
|--------|---------|
| **Coroutine** | "Main kaam kar sakta hoon, bulao mujhe" |
| **Task** | "Coroutine ko bula diya, result la raha hoon" |
| **Future** | "Result yahan store hoga, baad mein lena" |

---
