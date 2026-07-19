# Smart Door Access System — UMaT

## Overview

This repository contains a solution to the **OOP Case Study Activity: Smart Door Access System for UMaT**, assigned in Dr. Cobbinah's OOP class (Week 1).

The Dean of ORIC, UMaT, requested a smart door access system for admin staff. Each staff member is issued an access code that must be protected from direct/unauthorized modification. The solution demonstrates **encapsulation** in Object-Oriented Programming using Python.

## Task Requirements

Create a `Staff` class with:

- **Public attribute:** `s_name`
- **Private attribute:** `__access_code`
- **Methods to:**
  - View the access code (authorized users only)
  - Update the access code after validating its length
  - Display staff information
- Use the **`@property`** decorator to manage the access code instead of traditional getter/setter methods

## Implementation Summary

| Requirement | How it's implemented |
|---|---|
| Public attribute `s_name` | Set directly in `__init__`; freely readable and writable |
| Private attribute `__access_code` | Double-underscore prefix triggers Python name mangling (`_Staff__access_code`), preventing direct external access |
| View access code (authorized only) | `view_access_code(requester_name)` checks the requester against an authorized-users list before revealing the code |
| Update code after validation | `_validate_code()` enforces a numeric format and a minimum length (4 digits) before any update is accepted |
| `@property` decorator | `access_code` getter and `@access_code.setter` allow natural attribute syntax (`staff.access_code = "1234"`) while still validating input, replacing traditional `get_access_code()` / `set_access_code()` calls |
| Display staff info | `display_staff_info()` prints staff details while masking the actual code (e.g. `****`) |

## Files

| File | Description |
|---|---|
| `Smart_Door_Access_System.ipynb` | Jupyter notebook containing the full `Staff` class implementation, along with demo/test cells showing object creation, public vs. private attribute access, authorized/unauthorized code viewing, valid/invalid code updates, and staff info display |

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/abakahjayy/encapsulation-smart-door-system.git
   cd encapsulation-smart-door-system
   ```
2. Open the notebook:
   ```bash
   jupyter notebook Smart_Door_Access_System.ipynb
   ```
3. Run all cells from top to bottom.

## Key OOP Concept Demonstrated

**Encapsulation** — bundling data (`__access_code`) with the methods that operate on it (`view_access_code`, the `access_code` property), while restricting direct outside access to that data. This ensures the access code can never be read without authorization or overwritten with an invalid value.

## Author

Jay Abakah ([@abakahjayy](https://github.com/abakahjayy))
Department of Electrical and Electronic Engineering, University of Mines and Technology (UMaT)

## Course

OOP with Dr. Cobbinah — Week 1
