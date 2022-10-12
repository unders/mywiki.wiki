### Passkey
* [passkey-form-autofill](https://web.dev/passkey-form-autofill/)
* [web.dev/identity/](https://web.dev/identity/)

### Webauth
* [white-paper-multi-device-fido-credentials/](https://fidoalliance.org/white-paper-multi-device-fido-credentials/)
* [FIDO authentication with passkeys](https://developers.google.com/identity/fido/)
* [w3 webauthn 2](https://www.w3.org/TR/webauthn-2/)

### V1
* Pure function: https://blog.lesspass.com/2016-10-19/how-does-it-work
* Website + CLI;

### Build my own
* Web Service & Local storage
* 1 vault; but use tags for filtering; gmail #personal, #work, #client
* Sync via web or sync valut to machine...
* CLI, Mobile, Desktop,
* password: sign In (securing metatdata); lesspass masterpassword for creating a password
* Directory: Encrypted with a password
* Password is generated with lesspass masterpassword
* Fetures: Passwords, Logins; Notes, Credit cards, Identities,  
* [Alternatives to 1Password](https://news.ycombinator.com/item?id=30658936)

Web:
- Login with email link to get to your vault (a 30 day cookie)
- Decrypt vault with a master password: file.enc is decrypted with an 18 hours cookie
- lesspass password to decrypt `logins` and `passwords`  

```
shared
    uuid-<vault-name>
        vault_version.txt       
        emailaccesslist.txt
        <file-name>.enc
    uuid-<vault-name>
        vault_version.txt       
        emailaccesslist.txt
        <file-name>.enc

private
 vault_version.txt
 passwords.enc
 logins.enc
 creditcards.enc
 identities.enc
 <file-name-1>.enc
 <file-name-2>.enc
```
Enc is unlocked with


Tools
* https://webinstall.dev/serviceman/
* [xbarapp.com](https://xbarapp.com)
* [wails.io](https://wails.io)
* [Price](https://tech.co/password-managers/1password-pricing-cost)


## 1Password
* [command-line-getting-started](https://support.1password.com/command-line-getting-started/)
* [integrate_ansible_vault_with_1password_commandline](https://beberlei.de/2019/01/05/integrate_ansible_vault_with_1password_commandline.html)

### gopass
* [gopass](https://www.gopass.pw/)
* [why-i-love-password-managers](https://medium.com/@shehackspurple/why-i-love-password-managers-14dad739ea79)

### Enpass
* [enpass](https://www.enpass.io/features/)

### lesspass
* [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2)
* [lesspass-how-it-works](https://blog.lesspass.com/lesspass-how-it-works-dde742dd18a4)
* [Dart - packages/pbkdf2](https://pub.dartlang.org/packages/pbkdf2)
* [Golang - pbkdf2 ](https://godoc.org/golang.org/x/crypto/pbkdf2)
* [Golang - argon2](https://godoc.org/golang.org/x/crypto/argon2)
* [Argon2](https://en.wikipedia.org/wiki/Argon2)

### spectre
* [spectre.app](https://spectre.app)

### OTP
* [TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238)
* [HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226)
* [GOTP - The Golang One-Time Password Library](https://github.com/xlzd/gotp)
* [golang-2-factor-authentication](https://jrstupkadev.medium.com/golang-2-factor-authentication-ce39da4420dd)

### Security
* [Golang gtank/cryptopasta](https://github.com/gtank/cryptopasta)
* [What-is-the-most-reliable-safe-and-efficient-password-hashing-algorithm-as-of-2018](https://www.quora.com/What-is-the-most-reliable-safe-and-efficient-password-hashing-algorithm-as-of-2018)
* [hashing-security.htm](https://crackstation.net/hashing-security.htm)