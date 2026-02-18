# Solidity: Structs, Mappings & Arrays — Storage Guide

---

##  Where Are They Stored?

| Type | Default Location | Notes |
|------|-----------------|-------|
| **Struct** (state variable) | `storage` | Persists on-chain |
| **Array** (state variable) | `storage` | Persists on-chain |
| **Mapping** (state variable) | `storage` | Always storage — no exceptions |
| **Struct** (function param/local) | `memory` | Must be explicitly declared |
| **Array** (function param/local) | `memory` | Must be explicitly declared |

---

##  How They Behave When Called / Executed

### Structs
- In **storage** → you get a **reference**. Modifying it changes the actual state.
- In **memory** → you get a **copy**. Changes don't persist.

```solidity
struct User { uint age; }
mapping(address => User) public users;

function birthday() external {
    User storage u = users[msg.sender]; // reference → saves gas, modifies state
    u.age += 1;
}

function peek() external view returns (uint) {
    User memory u = users[msg.sender]; // copy → read-only use
    return u.age;
}
```

### Arrays
- **Storage arrays** are dynamic; you can `.push()` and `.pop()`.
- **Memory arrays** must have a fixed size at creation and **cannot** `.push()`.

```solidity
uint[] public nums; // storage — persists

function example() external {
    uint[] memory temp = new uint[](3); // memory — temporary, fixed size
    temp[0] = 1;
}
```

### Mappings
- Always live in **storage**.
- Accessed by key → value lookup at runtime via keccak256 slot calculation.
- Non-existent keys return the **default value** (0, false, address(0), etc.).

```solidity
mapping(address => uint) public balances;

function get(address a) external view returns (uint) {
    return balances[a]; // returns 0 if key never set
}
```

---

## Why Don't Mappings Need `memory` or `storage` Keywords?

Because **mappings can ONLY exist in storage** — period.

- They have **no defined size** at compile time (infinite key space).
- They **cannot be copied** to memory (EVM has no mechanism for it).
- They **cannot be passed** as function arguments or returned from functions directly.
- Their values are computed on-chain via slot hashing — this only works in persistent storage.

> Since there's no choice, Solidity doesn't make you specify it.

---

