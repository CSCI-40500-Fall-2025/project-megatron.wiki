### example 1: Email Validation

` const emailIsValid = useMemo(() => /^\S+@\S+\.\S+$/.test(email), [email]); `

permalink: https://github.com/CSCI-40500-Fall-2025/project-megatron/blob/f79542bb60cbaf4bd4ecc8c83462f9b768a5ee65/client/src/components/SignUp.jsx#L14

code description: using regular expressions, we check the email to see if it is in a valid format of "blahblah@blah.blah". 

### example 2: Password Validation and Check Password Requirements

```
const passwordLengthValid = password.length >= 12;
const passwordHasNumber = /\d/.test(password);
const passwordHasSpecial = /[^A-Za-z0-9]/.test(password);
const passwordIsValid = passwordLengthValid && passwordHasNumber && passwordHasSpecial;
const passwordsMatch = password === confirm && confirm.length > 0;
const canSubmit = emailIsValid && passwordIsValid && passwordsMatch && !submitting; 
```

permalink: https://github.com/CSCI-40500-Fall-2025/project-megatron/blob/f79542bb60cbaf4bd4ecc8c83462f9b768a5ee65/client/src/components/SignUp.jsx#L16-L22

code description: validating password by checking the requirements: length by using length method, has a number by using regex, and has a special character by using regex. Also checking if password and confirm password matches. If all the requirements are met, then we can submit this create account request. 