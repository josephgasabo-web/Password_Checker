# 🔐 Password Strength Checker

A Python command-line tool that rates password strength using the current federal standard, checks whether a password has appeared in real data breaches, and generates secure passwords and passphrases.

Built to follow **NIST SP 800-63B-4**, finalized in July 2025, which puts length first and stops requiring complexity rules.

## ✨ Features

- **Length-first scoring.** Flags anything under 15 characters, NIST's minimum when a password is the only login factor
- **Substitution-aware blocklist.** Recognizes that `P@ssw0rd` is still just `password`
- **Weak pattern detection.** Catches repeated characters, keyboard runs like `qwer`, number runs like `123` or `321`, and years like `2024`
- **Passphrase support.** `correct-horse-battery-staple` scores well, as it should
- **Have I Been Pwned breach check.** Uses k-anonymity, so your password never leaves your computer
- **Generator.** 20-character random passwords, 5-word passphrases, or 6-digit PINs, using Python's cryptographically secure `secrets` module

## ⚡ Try it in 2 minutes

**In your browser (no install):** click the green **Code** button → **Codespaces** → **Create codespace on main**. When the terminal opens, run:

```bash
python password_checker.py
```

**On your computer (Python 3.8+, no extra libraries needed):**

```bash
git clone https://github.com/josephgasabo-web/Password_Checker.git
cd Password_Checker
python password_checker.py
```

**Things to try** (what you type stays hidden):
- `P@ssw0rd123!` looks complex, but it's rated weak and shows up in real data breaches
- `correct-horse-battery-staple` is long and simple, and it's rated strong
- Type `generate` and choose `2` for a memorable passphrase
- Type `quit` to exit

> Your password is never sent anywhere. The breach check shares only the first 5 characters of a hash.


## 🧠 How Scoring Works (out of 7)

| Check | Points |
|---|---|
| Length: 8, 12, 15 and 20+ characters | up to 4 |
| Mix of 3+ character types (a bonus, not a requirement) | 1 |
| Not built on a common password word | 1 |
| No predictable patterns | 1 |

A password built on a common word can never rate above **Weak**, and any password found in a breach is rated **Very Weak**, whatever its score.

### Why some "complex" passwords score low

| Password | Old-style checkers | This tool |
|---|---|---|
| `P@ssw0rd123!` | Very Strong | 🟠 Weak |
| `Summer2024!` | Very Strong | 🔴 Very Weak |
| `correct-horse-battery-staple` | Weak (no symbols) | 🔵 Strong |

### The breach check (k-anonymity)

```
1. Your password is hashed with SHA-1 on your computer
2. Only the first 5 characters of the hash are sent to Have I Been Pwned
3. The API returns hundreds of hashes that start the same way
4. The match is checked on your computer
```

## 🚀 How to Run

Requires Python 3.8+ and nothing else; it uses only built-in modules.

```bash
git clone https://github.com/josephgasabo-web/Password_Checker.git
cd Password_Checker
python password_checker.py
```

Type a password to check it (it stays hidden while you type), `generate` to create one, or `quit` to exit.

## 💻 Example Output

```
==========================================================
  🔐 PASSWORD STRENGTH CHECKER v2.1
==========================================================
  Input    : ************
  Strength : 🔴 VERY WEAK (found in breaches)
  Score    : 3/7
  [███░░░░]
----------------------------------------------------------
  🌐 Breach check: 🚨 Seen 2,341 times in data breaches!   (example count)
----------------------------------------------------------

  How to improve:
    ❌ Only 12 characters. NIST requires 15+ when a password is your only login factor
    ❌ Built on the common word 'password'. Swapping letters for symbols
       (like @ for a) does not fool attackers
    ❌ Contains a number sequence ('123')
==========================================================
```

## 🛠️ Technologies

Python 3 (`hashlib`, `secrets`, `urllib`, `re`), the Have I Been Pwned Pwned Passwords API, and NIST SP 800-63B-4.

## 👤 Author

**Joseph Coclet Gasabo**
Cybersecurity & AI Student, Central Piedmont Community College, Charlotte, NC
