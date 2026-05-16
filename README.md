# Portfolio5
#### ===============================================================
## Portfolio 5: Strings
### Jabez Dan Lloyd O. Llanera - BSChE 1A
### Polybius Cipher Detective Decoder System
#### ===============================================================
```python
print("===== POLYBIUS CIPHER DETECTIVE SYSTEM =====\n")
```
### POLYBIUS SQUARE
```python
polybius_square = {"A": "11", "B": "12", "C": "13", "D": "14", "E": "15",
    "F": "21", "G": "22", "H": "23", "I": "24", "J": "24",
    "K": "25", "L": "31", "M": "32", "N": "33", "O": "34",
    "P": "35", "Q": "41", "R": "42", "S": "43", "T": "44",
    "U": "45", "V": "51", "W": "52", "X": "53", "Y": "54",
    "Z": "55"}
```
### USER INPUT
```python
detective_name = input("Enter detective name: ").strip().title()
secret_message = input("Enter intercepted message: ").strip().upper()
```
### STRING ANALYSIS
```python
message_length = len(secret_message)

first_character = secret_message[0]

last_character = secret_message[-1]

message_slice = secret_message[0:5]

formatted_message = secret_message.replace(" ", "")
```
### ENCRYPTION PROCESS
```python
encrypted_message = ""

for character in formatted_message:

    if character in polybius_square:

        encrypted_message = encrypted_message + polybius_square[character] + " "
```
### DETECTIVE ANALYSIS
```python 
vowel_count = 0

for letter in formatted_message:

    if letter in "AEIOU":

        vowel_count += 1
```
# SUSPICIOUS KEYWORD DETECTION
```python
if "KILL" in secret_message:

    threat_level = "CRITICAL THREAT DETECTED"

elif "BOMB" in secret_message:

    threat_level = "EXPLOSIVE MESSAGE DETECTED"

elif "ATTACK" in secret_message:

    threat_level = "POSSIBLE ATTACK DETECTED"

else:

    threat_level = "NO DANGEROUS KEYWORDS FOUND"
``` 
### CHARACTER-BY-CHARACTER INVESTIGATION
```python
position = 0

print("\n========== CHARACTER INVESTIGATION ==========")

while position < len(secret_message):

    print("Character", position, ":", secret_message[position])

    position += 1
```
### FINAL DETECTIVE REPORT
```python
print("\n=============== DETECTIVE REPORT ===============")

print("Detective Name           :", detective_name)

print("Original Message         :", secret_message)

print("Formatted Message        :", formatted_message)

print("Encrypted Polybius Code  :", encrypted_message)

print("Message Length           :", message_length)

print("First Character          :", first_character)

print("Last Character           :", last_character)

print("Message Slice            :", message_slice)

print("Total Vowels Detected    :", vowel_count)

print("Threat Analysis          :", threat_level)

print("================================================")
```
