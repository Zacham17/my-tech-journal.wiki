# Guide to Hashcat
## Unshadow /etc/shadow Entries
- The unshadow utility can be used to create a file usable by Hashcat to crack the unshadowed hashes.
- To use the unshadow utility, you need /etc/passwd entries and /etc/shadow entries.
- If you wanted to unshadow the entire /etc/shadow file, you would use the command, ```sudo unshadow /etc/passwd /etc/shadow > unshadowed.txt```
  - This command also puts the command results into the unshadowed.txt file

## Using Hashcat