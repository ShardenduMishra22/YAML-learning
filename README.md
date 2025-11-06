# YAML Learning Guide 📚

## What is YAML?

**YAML** (YAML Ain't Markup Language) is a human-readable data serialization language. It's commonly used for:
- **Configuration files** (Docker, Kubernetes, CI/CD pipelines)
- **Data exchange** between applications
- **Storing structured data**

> **Important Note**: At the top of YAML configuration files, you typically specify the **version of the tool/application**, not the YAML version. For example:
> - Docker Compose: `version: '3.8'`
> - Kubernetes: `apiVersion: v1`
> - GitHub Actions: (no version needed, uses workflow syntax)

---

## 📝 Basic Syntax Rules

### Indentation
- Use **spaces only** (NOT tabs)
- Typically 2 or 4 spaces per level
- Indentation defines structure and hierarchy

### Comments
```yaml
# This is a single-line comment
name: John  # Inline comment
```

---

## 🔤 Data Types

### 1. Strings

```yaml
# Without quotes (simple strings)
name: John Doe

# Double quotes (allows escape sequences)
message: "Hello\nWorld"
path: "C:\\Users\\Documents"

# Single quotes (literal strings)
quote: 'He said: "Hello"'
```

### 2. Multi-line Strings

```yaml
# Literal Block Scalar (|) - Preserves line breaks
instructions: |
  Line 1
  Line 2
  Line 3

# Folded Block Scalar (>) - Converts line breaks to spaces
description: >
  This is a long text
  that will be folded
  into a single line.
```

### 3. Numbers

```yaml
# Integer
age: 25
negative: -10

# Float
price: 99.99

# Scientific notation
large_number: 3.4e+2

# Hexadecimal
hex_value: 0x3f

# Octal
octal_value: 0o755
```

### 4. Booleans

```yaml
# Standard
is_active: true
is_deleted: false

# Alternative syntax
has_access: yes
is_disabled: no

# Also valid
is_enabled: on
is_hidden: off
```

### 5. Null Values

```yaml
# Null representations
middle_name: null
nickname: ~
empty_field:
```

### 6. Dates and Times

```yaml
# Date
birth_date: 2025-01-12

# Time
local_time: 14:30:00
start_time: 09:01:02

# Timestamp (ISO 8601)
created_at: 2025-01-12T14:30:00Z
updated_at: 2025-01-12T14:30:00+05:30
```

---

## 📋 Collections

### Arrays/Lists

```yaml
# Block style (recommended)
fruits:
  - apple
  - banana
  - orange

# Inline style
spices: [cardamom, cinnamon, cloves, pepper, turmeric]

# Nested arrays
matrix:
  - [1, 2, 3]
  - [4, 5, 6]
  - [7, 8, 9]
```

### Objects/Dictionaries

```yaml
# Block style
person:
  name: John Doe
  age: 30
  city: New York

# Inline style
address: {street: "123 Main St", city: "Boston", zip: "02101"}

# Nested objects
user:
  profile:
    name: Alice
    email: alice@example.com
  settings:
    theme: dark
    notifications: true
```

---

## 🔗 Advanced Features

### List of Dictionaries

```yaml
products:
  - name: Laptop
    brand: Dell
    price: 50000
  
  - name: Mouse
    brand: Logitech
    price: 1500
  
  - name: Keyboard
    brand: Mechanical
    price: 3000
```

### Anchors and Aliases (Reusability)

```yaml
# Define an anchor with &
default_config: &default_base
  host: localhost
  port: 8080
  timeout: 30

# Reuse with alias * and merge with <<
development:
  <<: *default_base
  debug: true
  log_level: verbose

production:
  <<: *default_base
  ssl_enabled: true
  workers: 4
```

### Explicit Type Tags

Use `!!` to explicitly specify data types:

```yaml
# Force string type
zip_code: !!str 12345

# Force integer type
code: !!int "00123"

# Force float type
pi_value: !!float 3.14159

# Force boolean type
is_valid: !!bool yes

# Set (unique items)
unique_ids: !!set
  ? item1
  ? item2
  ? item3
```

---

## 🎯 Real-World Examples

### Docker Compose Style
```yaml
version: '3.8'

services:
  web:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./html:/usr/share/nginx/html
```

### Kubernetes Style
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
    - name: nginx
      image: nginx:1.14.2
      ports:
        - containerPort: 80
```

### CI/CD Pipeline Style
```yaml
name: Build and Test

on:
  push:
    branches: [main, develop]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run tests
        run: npm test
```

---

## ✅ Best Practices

1. ✨ **Use consistent indentation** (2 or 4 spaces)
2. 🚫 **Never use tabs** - always use spaces
3. 💬 **Add comments** to explain complex sections
4. 🔤 **Quote strings** with special characters or numbers
5. 🎯 **Use anchors** to avoid repetition
6. 📝 **Keep it readable** - YAML's strength is human readability
7. ✔️ **Validate your YAML** before using it

---

## 🛠️ Common Mistakes to Avoid

| ❌ Wrong | ✅ Correct |
|----------|-----------|
| Using tabs for indentation | Use spaces only |
| Inconsistent spacing | Keep spacing consistent |
| `key:value` (no space) | `key: value` (space after colon) |
| Unquoted special chars | Quote strings with `:`, `#`, `@`, etc. |
| Mixing list styles | Be consistent with style |

---

## 🔧 Tools and Validation

### Online Validators
- [YAML Lint](http://www.yamllint.com/)
- [YAML Validator](https://codebeautify.org/yaml-validator)
- [Code Beautify](https://codebeautify.org/yaml-parser-online)

### CLI Tools
```bash
# Install yamllint
pip install yamllint

# Validate a file
yamllint myfile.yaml

# With custom config
yamllint -c .yamllint myfile.yaml
```

### Converters
- **JSON to YAML**: [json2yaml.com](https://www.json2yaml.com/)
- **YAML to JSON**: [onlineyamltools.com](https://onlineyamltools.com/convert-yaml-to-json)

---

## 📚 Practice Files

1. **example.yaml** - Comprehensive examples with 6 different documents
2. **learn.yaml** - Interactive learning file with detailed comments

---

## 🎓 Learning Path

1. ✅ Read this README
2. ✅ Open `learn.yaml` and follow along
3. ✅ Try modifying examples in `example.yaml`
4. ✅ Create your own YAML files
5. ✅ Validate using online tools
6. ✅ Explore real-world YAML files in projects you use

---

## 📖 Quick Reference Cheat Sheet

```yaml
# Scalars
string: Hello World
number: 42
float: 3.14
boolean: true
null_value: null

# Collections
list:
  - item1
  - item2

dictionary:
  key1: value1
  key2: value2

# Multiline
literal: |
  Preserves
  line breaks
  
folded: >
  Converts line
  breaks to spaces

# Anchors
defaults: &base
  timeout: 30

config:
  <<: *base
  host: localhost
```

---

## 🚀 Next Steps

- Explore YAML in Docker Compose
- Learn Kubernetes manifests
- Try GitHub Actions workflows
- Build Ansible playbooks
- Create application config files

**Happy Learning!** 🎉
