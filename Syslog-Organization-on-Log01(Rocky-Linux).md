# Using mgmt01 to Manage VMs
- Network Configuration:
  - IP Address:
  - 
- I installed Chrome remote Desktop on mgmt01 to remotely access it.

# Changing the Vyos Password
- To change a Vyos Password, even when forgotten, you can reboot the system, and when the GRUB menu appears, select the "Lost Password(KVM)" option.
- You can then follow the prompts to set a new password for your chosen user.
- Alternatively, in configuration mode, the command ```set system login user [username] authentication plaintext-password [password]``` can be used to set a user password
