# Python Match-Case: बिल्कुल आसान भाषा में समझें! 🐍

## Match-Case क्या है?
Match-Case Python 3.10 में आया एक नया feature है जो कई conditions को check करने का आसान तरीका देता है। इसे "switch-case" का advanced version समझ सकते हैं।

---

## 🌟 TOP 100 EXAMPLES से कॉन्सेप्ट क्लियर

### Level 1: बेसिक मैचिंग (सबसे आसान)

```python
# Example 1: सिंपल नंबर मैचिंग
def day_type(day):
    match day:
        case 1 | 2 | 3 | 4 | 5:
            return "Weekday"
        case 6 | 7:
            return "Weekend"
        case _:
            return "Invalid day"

print(day_type(3))  # Weekday
```

```python
# Example 2: स्ट्रिंग मैचिंग
def greet(name):
    match name.lower():
        case "ram":
            return "Ram Ram ji!"
        case "shyam":
            return "Shyam Shyam!"
        case "mohan":
            return "Mohan bhai!"
        case _:
            return f"Namaste {name}!"

print(greet("ram"))  # Ram Ram ji!
```

### Level 2: वेरिएबल्स के साथ मैचिंग

```python
# Example 3: वेरिएबल कैप्चर करना
def process_command(command):
    match command.split():
        case ["quit"]:
            return "Exiting..."
        case ["hello", name]:
            return f"Hello {name}!"
        case ["add", x, y]:
            return int(x) + int(y)
        case _:
            return "Command not recognized"

print(process_command("hello Raj"))  # Hello Raj!
```

```python
# Example 4: गार्ड क्लॉज (if कंडीशन)
def grade_score(score):
    match score:
        case x if x >= 90:
            return "A grade"
        case x if x >= 80:
            return "B grade"
        case x if x >= 70:
            return "C grade"
        case _:
            return "Fail"

print(grade_score(85))  # B grade
```

### Level 3: लिस्ट/टपल मैचिंग

```python
# Example 5: लिस्ट पैटर्न
def analyze_point(point):
    match point:
        case [0, 0]:
            return "Origin"
        case [0, y]:
            return f"On Y-axis at {y}"
        case [x, 0]:
            return f"On X-axis at {x}"
        case [x, y]:
            return f"Point at ({x}, {y})"
        case _:
            return "Invalid point"

print(analyze_point([5, 0]))  # On X-axis at 5
```

```python
# Example 6: वेरिएबल लेंथ लिस्ट
def process_list(items):
    match items:
        case []:
            return "Empty list"
        case [x]:
            return f"Single item: {x}"
        case [x, y]:
            return f"Two items: {x} and {y}"
        case [x, y, z]:
            return f"Three items: {x}, {y}, {z}"
        case [first, *rest]:
            return f"First: {first}, Rest: {rest}"

print(process_list([1, 2, 3, 4]))  # First: 1, Rest: [2, 3, 4]
```

### Level 4: डिक्शनरी मैचिंग

```python
# Example 7: डिक्शनरी पैटर्न
def process_person(person):
    match person:
        case {"name": name, "age": age}:
            return f"{name} is {age} years old"
        case {"name": name}:
            return f"{name} (age unknown)"
        case {"age": age}:
            return f"Someone is {age} years old"
        case _:
            return "No info"

print(process_person({"name": "Riya", "age": 25}))  # Riya is 25 years old
```

```python
# Example 8: नेस्टेड डिक्शनरी
def analyze_response(response):
    match response:
        case {"status": 200, "data": data}:
            return f"Success: {data}"
        case {"status": 404, "error": error}:
            return f"Not Found: {error}"
        case {"status": 500}:
            return "Server Error"
        case _:
            return "Unknown response"

print(analyze_response({"status": 200, "data": "User data"}))  # Success: User data
```

### Level 5: क्लास पैटर्न

```python
# Example 9: क्लास मैचिंग
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

def describe_point(point):
    match point:
        case Point(x=0, y=0):
            return "Origin"
        case Point(x=0, y=y):
            return f"On Y-axis at {y}"
        case Point(x=x, y=0):
            return f"On X-axis at {x}"
        case Point(x=x, y=y):
            return f"Point at ({x}, {y})"

p = Point(3, 4)
print(describe_point(p))  # Point at (3, 4)
```

```python
# Example 10: एनम के साथ मैचिंग
from enum import Enum

class Color(Enum):
    RED = 1
    GREEN = 2
    BLUE = 3

def get_color_name(color):
    match color:
        case Color.RED:
            return "लाल"
        case Color.GREEN:
            return "हरा"
        case Color.BLUE:
            return "नीला"
        case _:
            return "Unknown"

print(get_color_name(Color.RED))  # लाल
```

### Level 6: एडवांस्ड पैटर्न

```python
# Example 11: ऑर पैटर्न (|)
def check_vowel(char):
    match char.lower():
        case "a" | "e" | "i" | "o" | "u":
            return "Vowel"
        case _:
            return "Consonant"

print(check_vowel("a"))  # Vowel
```

```python
# Example 12: अस पैटर्न (as)
def process_data(data):
    match data:
        case [first, second] as whole:
            print(f"Whole list: {whole}")
            return f"First: {first}, Second: {second}"
        case _:
            return "Not a 2-element list"

print(process_data([1, 2]))  # Whole list: [1, 2]
```

### Level 7: प्रैक्टिकल उदाहरण

```python
# Example 13: कैलकुलेटर
def calculator(op, a, b):
    match op:
        case "+":
            return a + b
        case "-":
            return a - b
        case "*":
            return a * b
        case "/" if b != 0:
            return a / b
        case "/":
            return "Division by zero!"
        case _:
            return "Invalid operator"

print(calculator("+", 10, 5))  # 15
```

```python
# Example 14: फाइल एक्सटेंशन चेकर
def check_file(filename):
    match filename.split('.'):
        case [name, "txt"]:
            return "Text file"
        case [name, "jpg" | "jpeg" | "png"]:
            return "Image file"
        case [name, "py"]:
            return "Python file"
        case [name, ext]:
            return f"{ext} file"
        case _:
            return "No extension"

print(check_file("script.py"))  # Python file
```

```python
# Example 15: HTTP रिस्पॉन्स हैंडलर
def handle_http(status_code):
    match status_code:
        case 200 | 201:
            return "Success"
        case 400:
            return "Bad Request"
        case 401 | 403:
            return "Authentication Error"
        case 404:
            return "Not Found"
        case 500 | 502 | 503:
            return "Server Error"
        case _:
            return "Unknown Status"

print(handle_http(404))  # Not Found
```

## 🎯 और 85 उदाहरण (कॉन्सेप्ट वाइज)

### नंबर मैचिंग (16-25)
```python
# 16. पॉजिटिव/नेगेटिव चेक
def sign_check(n):
    match n:
        case 0: return "Zero"
        case n if n > 0: return "Positive"
        case n if n < 0: return "Negative"

# 17. इवन/ऑड चेक
def even_odd(n):
    match n % 2:
        case 0: return "Even"
        case 1: return "Odd"

# 18. रेंज चेक
def age_group(age):
    match age:
        case age if 0 <= age <= 12: return "Child"
        case age if 13 <= age <= 19: return "Teen"
        case age if 20 <= age <= 59: return "Adult"
        case age if age >= 60: return "Senior"
```

### स्ट्रिंग मैचिंग (26-35)
```python
# 26. पैलिंड्रोम चेक
def check_palindrome(text):
    match text == text[::-1]:
        case True: return "Palindrome"
        case False: return "Not Palindrome"

# 27. स्ट्रिंग लेंथ चेक
def string_length_check(s):
    match len(s):
        case 0: return "Empty"
        case 1: return "Single char"
        case 2 | 3: return "Short"
        case n if n < 10: return "Medium"
        case _: return "Long"
```

### लिस्ट ऑपरेशंस (36-50)
```python
# 36. लिस्ट सॉर्टेड चेक
def check_sorted(lst):
    match lst == sorted(lst):
        case True: return "Sorted"
        case False: return "Not sorted"

# 37. लिस्ट में डुप्लीकेट
def has_duplicates(lst):
    match len(lst) == len(set(lst)):
        case True: return "No duplicates"
        case False: return "Has duplicates"
```

### डिक्शनरी ऑपरेशंस (51-65)
```python
# 51. डिक्शनरी की चेक
def check_keys(data):
    match data.keys():
        case {"name", "age"} if len(data) == 2:
            return "Has name and age"
        case {"id"}:
            return "Has only id"
        case _:
            return "Other keys"

# 52. नेस्टेड डेटा प्रोसेसिंग
def process_config(config):
    match config:
        case {"database": {"host": host, "port": port}}:
            return f"DB at {host}:{port}"
```

### क्लास/ऑब्जेक्ट मैचिंग (66-80)
```python
# 66. शेप एनालिसिस
class Circle: pass
class Square: pass
class Rectangle: pass

def shape_area(shape):
    match shape:
        case Circle(radius=r):
            return 3.14 * r * r
        case Square(side=s):
            return s * s
        case Rectangle(length=l, width=w):
            return l * w
```

### एडवांस्ड पैटर्न (81-100)
```python
# 81. कॉम्बिनेशन पैटर्न
def complex_match(data):
    match data:
        case [x, y] if x == y:
            return "Equal pair"
        case [x, y] if x > y:
            return "First bigger"
        case {"data": [first, *rest], "count": len(rest)}:
            return "Matched pattern"
        case _:
            return "No match"

# 82. टाइप चेकिंग
def type_checker(obj):
    match obj:
        case int():
            return "Integer"
        case float():
            return "Float"
        case str():
            return "String"
        case list():
            return "List"
        case dict():
            return "Dictionary"
```

---

## 💼 10 रियल वर्ल्ड यूसेज

### 1. **ई-कॉमर्स ऑर्डर प्रोसेसिंग** 🛒

```python
def process_order(order):
    match order:
        case {"type": "physical", "items": items, "address": address}:
            return f"Ship {len(items)} items to {address}"
        
        case {"type": "digital", "items": items, "email": email}:
            return f"Email download links for {len(items)} items to {email}"
        
        case {"type": "subscription", "plan": plan, "duration": months}:
            return f"Activate {plan} plan for {months} months"
        
        case {"type": "gift", "to": recipient, "from": sender, "message": msg}:
            return f"Send gift from {sender} to {recipient} with message: {msg}"
        
        case _:
            return "Invalid order format"

# Usage
order1 = {"type": "physical", "items": ["book", "pen"], "address": "Delhi"}
order2 = {"type": "digital", "items": ["ebook"], "email": "user@email.com"}

print(process_order(order1))
print(process_order(order2))
```

### 2. **चैटबॉट कमांड हैंडलर** 🤖

```python
def chatbot_response(user_input):
    match user_input.lower().split():
        case ["नमस्ते" | "hello" | "hi", *rest]:
            return "नमस्ते! कैसे हैं आप?"
        
        case ["मौसम", city] if city:
            return f"{city} का मौसम पूछ रहे हैं? कृपया थोड़ा इंतज़ार करें..."
        
        case ["बुक", "टिकट", "से", source, "को", dest]:
            return f"{source} से {dest} के लिए टिकट बुक कर रहे हैं?"
        
        case ["धन्यवाद" | "thanks"]:
            return "आपका दिन शुभ हो!"
        
        case ["बाय" | "bye" | "अलविदा"]:
            return "जल्दी फिर मिलेंगे!"
        
        case _:
            return "माफ़ करें, मैं समझ नहीं पाया। कृपया फिर से कहें।"

# Testing
print(chatbot_response("नमस्ते रोहित"))
print(chatbot_response("बुक टिकट से दिल्ली को मुंबई"))
```

### 3. **पेमेंट गेटवी इंटीग्रेशन** 💳

```python
def process_payment(payment_data):
    match payment_data:
        case {"method": "credit_card", "number": cc_num, "expiry": exp, "cvv": cvv}:
            if len(cc_num) == 16 and len(cvv) == 3:
                return f"Processing credit card payment ending in {cc_num[-4:]}"
            return "Invalid credit card details"
        
        case {"method": "upi", "id": upi_id, "provider": provider}:
            match provider:
                case "gpay" | "phonepe" | "paytm":
                    return f"Processing UPI payment for {upi_id}"
                case _:
                    return "Unsupported UPI provider"
        
        case {"method": "netbanking", "bank": bank, "account": acc_no}:
            return f"Redirecting to {bank} netbanking"
        
        case {"method": "cod", "amount": amt} if amt <= 5000:
            return f"Cash on delivery confirmed for ₹{amt}"
        
        case {"method": "cod"}:
            return "COD not available for orders above ₹5000"
        
        case _:
            return "Invalid payment method"

# Usage
payment = {"method": "credit_card", "number": "1234567890123456", 
           "expiry": "12/25", "cvv": "123"}
print(process_payment(payment))
```

### 4. **API रिस्पॉन्स हैंडलर** 🌐

```python
import json

def handle_api_response(response):
    match response:
        case {"status": 200, "data": data, "message": msg}:
            return f"Success: {msg}\nData: {json.dumps(data, indent=2)}"
        
        case {"status": 201, "data": {"id": id, "created": time}}:
            return f"Resource created with ID: {id} at {time}"
        
        case {"status": 400, "errors": errors}:
            error_list = "\n".join([f"- {e}" for e in errors])
            return f"Validation errors:\n{error_list}"
        
        case {"status": 401}:
            return "Authentication required. Please login."
        
        case {"status": 403}:
            return "Access denied. Insufficient permissions."
        
        case {"status": 404, "resource": resource}:
            return f"{resource} not found"
        
        case {"status": 429, "retry_after": seconds}:
            return f"Rate limited. Try again after {seconds} seconds"
        
        case {"status": 500 | 502 | 503 as code}:
            return f"Server error (HTTP {code}). Please try later."
        
        case _:
            return "Unexpected API response format"

# Testing
api_response = {
    "status": 200,
    "data": {"user": "rahul", "email": "rahul@email.com"},
    "message": "User fetched successfully"
}
print(handle_api_response(api_response))
```

### 5. **लॉग फाइल एनालाइजर** 📊

```python
def analyze_log_entry(log):
    match log.split():
        case ["ERROR", timestamp, module, *message]:
            return {
                "level": "ERROR",
                "time": timestamp,
                "module": module,
                "message": " ".join(message),
                "priority": "HIGH"
            }
        
        case ["WARNING", timestamp, module, *message]:
            return {
                "level": "WARNING",
                "time": timestamp,
                "module": module,
                "message": " ".join(message),
                "priority": "MEDIUM"
            }
        
        case ["INFO", timestamp, module, *message]:
            return {
                "level": "INFO",
                "time": timestamp,
                "module": module,
                "message": " ".join(message),
                "priority": "LOW"
            }
        
        case ["DEBUG", timestamp, module, *message]:
            return {
                "level": "DEBUG",
                "time": timestamp,
                "module": module,
                "message": " ".join(message),
                "priority": "VERY_LOW"
            }
        
        case _:
            return {"level": "UNKNOWN", "raw": log}

# Usage
log_entry = "ERROR 2024-01-15T10:30:45 database Connection timeout"
print(analyze_log_entry(log_entry))
```

### 6. **फाइल प्रोसेसिंग पाइपलाइन** 📁

```python
import os

def process_file(filepath):
    filename = os.path.basename(filepath)
    ext = filename.split('.')[-1] if '.' in filename else ''
    
    match (ext, os.path.getsize(filepath) if os.path.exists(filepath) else 0):
        case ('txt', size) if size < 1024*1024:  # < 1MB
            return f"Reading small text file: {filename}"
        
        case ('txt', size):
            return f"Large text file ({size//1024//1024}MB), streaming..."
        
        case ('jpg' | 'jpeg' | 'png' | 'gif', size):
            return f"Processing image: {filename}, size: {size//1024}KB"
        
        case ('mp4' | 'avi' | 'mov', size) if size > 1024*1024*100:  # > 100MB
            return f"Large video file: {filename}, compressing..."
        
        case ('pdf', size):
            return f"Extracting text from PDF: {filename}"
        
        case ('csv' | 'xlsx', size):
            return f"Analyzing spreadsheet: {filename}"
        
        case ('py' | 'js' | 'html' | 'css', size):
            return f"Code file: {filename}, {size} bytes"
        
        case ('', _):
            return f"File with no extension: {filename}"
        
        case _:
            return f"Unknown file type: {filename}"

# Testing
print(process_file("document.txt"))
print(process_file("photo.jpg"))
```

### 7. **गेम इवेंट हैंडलर** 🎮

```python
def handle_game_event(event, player_state):
    match event:
        case {"type": "collision", "object1": obj1, "object2": obj2}:
            if obj1 == "player" and obj2 == "enemy":
                player_state["health"] -= 10
                return f"Player hit! Health: {player_state['health']}"
            elif obj1 == "player" and obj2 == "powerup":
                player_state["score"] += 50
                return "Powerup collected! +50 points"
        
        case {"type": "input", "key": key, "action": "press"}:
            match key:
                case "space":
                    return "Player jumps!"
                case "arrow_left":
                    return "Moving left"
                case "arrow_right":
                    return "Moving right"
                case "escape":
                    return "Pausing game"
                case _:
                    return f"Unknown key: {key}"
        
        case {"type": "level_complete", "score": score, "time": time}:
            bonus = 1000 if time < 60 else 0
            player_state["score"] += score + bonus
            return f"Level complete! Score: {score}, Bonus: {bonus}"
        
        case {"type": "purchase", "item": item, "cost": cost}:
            if player_state["coins"] >= cost:
                player_state["coins"] -= cost
                player_state["inventory"].append(item)
                return f"Purchased {item} for {cost} coins"
            return "Insufficient coins!"
        
        case _:
            return "Unknown game event"

# Usage
player = {"health": 100, "score": 0, "coins": 500, "inventory": []}
print(handle_game_event({"type": "collision", "object1": "player", 
                         "object2": "enemy"}, player))
```

### 8. **डेटा वैलिडेशन फ्रेमवर्क** ✅

```python
def validate_input(data, rules):
    match data, rules:
        case [str() as s], {"type": "string", "min_len": min_l, "max_len": max_l}:
            if len(s) < min_l:
                return f"Too short: minimum {min_l} chars"
            if len(s) > max_l:
                return f"Too long: maximum {max_l} chars"
            return "Valid string"
        
        case [int() | float() as n], {"type": "number", "min": mn, "max": mx}:
            if n < mn:
                return f"Too small: minimum {mn}"
            if n > mx:
                return f"Too large: maximum {mx}"
            return "Valid number"
        
        case [str() as email], {"type": "email"}:
            if "@" not in email or "." not in email.split("@")[1]:
                return "Invalid email format"
            return "Valid email"
        
        case [list() as lst], {"type": "list", "unique": True}:
            if len(lst) != len(set(lst)):
                return "Duplicate values found"
            return "All values unique"
        
        case [dict() as d], {"type": "dict", "required_keys": keys}:
            missing = [k for k in keys if k not in d]
            if missing:
                return f"Missing keys: {missing}"
            return "All required keys present"
        
        case _:
            return "Validation rule mismatch"

# Testing
print(validate_input("hello", {"type": "string", "min_len": 3, "max_len": 10}))
print(validate_input("test@email.com", {"type": "email"}))
```

### 9. **नेटवर्क प्रोटोकॉल हैंडलर** 🌐

```python
def parse_network_packet(packet):
    match packet:
        case {"protocol": "TCP", "src_port": sp, "dst_port": dp, 
              "flags": flags, "payload": payload}:
            match flags:
                case "SYN":
                    return f"TCP connection request from port {sp} to {dp}"
                case "ACK":
                    return f"TCP acknowledgment from port {sp}"
                case "FIN":
                    return f"TCP connection closing from port {sp}"
                case _:
                    return f"TCP packet from {sp} to {dp}"
        
        case {"protocol": "UDP", "src_port": sp, "dst_port": dp, 
              "payload": payload} if dp == 53:
            return f"DNS query from port {sp}"
        
        case {"protocol": "HTTP", "method": m, "path": p, "version": v}:
            return f"HTTP {m} request for {p}"
        
        case {"protocol": "ICMP", "type": "echo_request"}:
            return "Ping request"
        
        case {"protocol": "ICMP", "type": "echo_reply"}:
            return "Ping reply"
        
        case _:
            return "Unknown packet type"

# Testing
packet = {"protocol": "TCP", "src_port": 54321, "dst_port": 80, 
          "flags": "SYN", "payload": b""}
print(parse_network_packet(packet))
```

### 10. **कॉन्फिग्यूरेशन मैनेजर** ⚙️

```python
def load_config(config_dict):
    match config_dict:
        case {"app_name": name, "version": v, "environment": env}:
            print(f"Loading {name} v{v} in {env} mode")
            
            match env:
                case "development":
                    return {
                        **config_dict,
                        "debug": True,
                        "log_level": "DEBUG",
                        "reload_on_change": True
                    }
                
                case "staging":
                    return {
                        **config_dict,
                        "debug": True,
                        "log_level": "INFO",
                        "reload_on_change": False
                    }
                
                case "production":
                    return {
                        **config_dict,
                        "debug": False,
                        "log_level": "WARNING",
                        "reload_on_change": False,
                        "cache_enabled": True
                    }
                
                case _:
                    raise ValueError(f"Unknown environment: {env}")
        
        case {"database": {"host": h, "port": p, "name": db}}:
            return f"Database config: {db} at {h}:{p}"
        
        case {"features": features}:
            enabled = [f for f, enabled in features.items() if enabled]
            return f"Enabled features: {', '.join(enabled)}"
        
        case {"logging": {"handlers": handlers, "level": level}}:
            return f"Logging at {level} level using {handlers}"
        
        case _:
            return "Invalid config format"

# Usage
config = {
    "app_name": "MyApp",
    "version": "1.0.0",
    "environment": "production",
    "database": {"host": "localhost", "port": 5432, "name": "mydb"}
}
print(load_config(config))
```

---

## 📊 Match-Case फ्लो डायग्राम

```mermaid
graph TD
    A[Start: match value] --> B{Check Case 1}
    B -->|Match| C[Execute Case 1 Block]
    B -->|No Match| D{Check Case 2}
    D -->|Match| E[Execute Case 2 Block]
    D -->|No Match| F{Check Case 3}
    F -->|Match| G[Execute Case 3 Block]
    F -->|No Match| H{More Cases?}
    H -->|Yes| I[Check Next Case]
    I --> B
    H -->|No| J[Execute Default Case _]
    C --> K[End]
    E --> K
    G --> K
    J --> K
```

## 🎯 पैटर्न टाइप्स का माइंड मैप

```mermaid
mindmap
  root((Match-Case<br/>Patterns))
    Literal Patterns
      Numbers
      Strings
      Booleans
      None
    Variable Patterns
      Capture values
      Use in block
    Sequence Patterns
      Lists
      Tuples
      With *rest
    Mapping Patterns
      Dictionaries
      Specific keys
      Nested dicts
    Class Patterns
      Custom classes
      Dataclasses
      Enums
    OR Patterns
      Multiple options
      Using |
    AS Patterns
      Capture whole
      Using as
    Guard Patterns
      If conditions
      Complex checks
```

---

## 🔥 प्रो टिप्स

1. **हमेशा डिफॉल्ट केस (_)** रखें
2. **ऑर पैटर्न (|)** का इस्तेमाल करें same action के लिए
3. **गार्ड क्लॉज** use करें complex conditions के लिए
4. **नेस्टेड पैटर्न** से बचें अगर ज्यादा deep हो
5. **वेरिएबल नाम** meaningful रखें

## ⚡ कब Use करें?
- Multiple if-elif chains को replace करने के लिए
- Complex data structures को unpack करने के लिए
- Command patterns implement करने के लिए
- State machines बनाने के लिए
- Data validation के लिए

## 🚫 कब Avoid करें?
- सिर्फ 1-2 conditions हों तो if-else बेहतर
- Performance critical code में (थोड़ा slower हो सकता है)
- Very simple conditions के लिए

---

याद रखें: **Match-Case आपका कोड को ज्यादा readable और maintainable बनाता है!** 🚀