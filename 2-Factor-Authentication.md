# 2FA

It's based on the following three factors
1) Something you have (OTP, your phone, smart key fob)
2) Something you know (secret question, pin, username, password)
3) Something you are (your identity)

# HOTP

# TOTP

# Three critical component of 2 Factor Authentication
- Shared secret
- Input Time
- Signing Function
- Strip few characters of the hash, pass on the few character string to alphanumeric to number conversion function
the resulting number is your OTP  