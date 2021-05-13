
### What is gpg ?

GPG is the Gnu Privacy Guard and it is an implementation of OpenPGP (Open Pretty Good Privacy). It is an encryption technique that was originally developed for use in e-mail exchanges that is now used in a number of different applications such as code signing for Linux code repositories and source code repositories like github. OpenPGP is a hybrid of the two-key cryptography approach where the message to be exchanged (called plaintext) is first compressed and then a session key is created as a one-time use secret key. The compressed plaintext is then encrypted with the session key. The session key is then encrypted with the destination’s public key and bundled with the encrypted message (called ciphertext). The destination can decrypt the session key with their private key then then decompress it to recover the original plaintext.

There are several different ways to create a GPG key. The easiest is with the “gpg” or “gpg2” commands available on many major operating systems. Many commercial encryption programs also include a way to generate a GPG key. You can then store the public version on a public key server so folks can start sending you encrypted files/message traffic. Only you will be able to decrypt it because only you have the associated private key.

### What is PGP ?

Refering to [here](https://www.privex.io/articles/what-is-gpg#what-is-gpg-pgp)

### What is signing ? 

Refering to [here](https://www.privex.io/articles/what-is-gpg#signing-and-verifying-a-file-message-to-show-that-you-approve-a-message-or-verify-the-authenticity-of-a-file)

### What is Private Public key?

Refering to [here](https://www.privex.io/articles/what-is-gpg)

### How to Generate ?

see - [here](githubRepo#1-creating-a-gpg-key)

### How to backup gpg keys safely to transfer from one machine to another and make other machine as development machine?       

There is nothing special. Let's assume `your@id.here` is your gpgMailID :        


**Export keys and ownertrust:**
```bash
gpg --export --armor your@id.here > your@id.here.pub.asc
gpg --export-secret-keys --armor your@id.here > your@id.here.priv.asc
gpg --export-secret-subkeys --armor your@id.here > your@id.here.sub_priv.asc
gpg --export-ownertrust > ownertrust.txt
```
**Import keys and ownertrust:**

```bash
gpg --import your@id.here.pub.asc
gpg --import your@id.here.priv.asc
gpg --import your@id.here.sub_priv.asc
gpg --import-ownertrust ownertrust.txt
```
**Ultimately trust the imported key:**
```bash
gpg --edit-key your@id.here
gpg> trust
Your decision? 5 (Ultimate trust)
```

### How to backup openssh keys safely to transfer from one machine to another and make other machine as development machine?         

**Backup openssh keys**       
1. To backup you just need to make a tar ball of your `~/.ssh` directory.   
2. Additionally make another tar ball of `/etc/ssh/` directory for safe purpose.            
3. Keep these tar balls in a secure and safe place.       

**Restoring Backuped openssh keys**       
1. `extract the tar ball at your `~/` director (that is created at 1st step)       
2. `cd` into `~/.ssh` directory       
3. Change file permissions and ownership of below files.       
```bash       
chown USER:USER ~/.ssh/id_rsa*       
chmod 600 ~/.ssh/id_rsa       
chmod 600 ~/.ssh/known_hosts       
chmod 600 ~/.ssh/authorized_keys
chmod 644 ~/.ssh/id_rsa.pub       
```       
4. Start the ssh-agent.       
```bash       
exec ssh-agent bash       
```       
5. Add your SSH private key to the ssh-agent.       
```bash       
ssh-add ~/.ssh/id_rsa       
```       



## Debian package Releated  
### HOWTO: GPG sign and verify deb packages and APT repositories  
  
**I think its better to refer you somewhre Instead the same thing rewrite here**  
  
Refering to - [here](https://blog.packagecloud.io/eng/2014/10/28/howto-gpg-sign-verify-deb-packages-apt-repositories/)  
  
-  contents  
    - Debian package GPG signatures  
    - GPG signing Debian source packages (.dsc files) and changes files  
    - GPG signing Debian package files (.deb files)  
    - Verifying GPG signatures of .deb package files  
    - dpkg support for debsig-verify  
    - Another Debian package signing tool: dpkg-sig  
    - dpkg support for dpkg-sig  
    - GPG signatures for APT repository metadata  
    - Conclusion  
  



### Other Sources - 

[GnuPG - ArchWiki](https://www.gnupg.org/documentation/manuals/gnupg/)  
[GnuPrivacyGuardHowto - Community Help Wiki](https://help.ubuntu.com/community/GnuPrivacyGuardHowto)  
[Top (Using the GNU Privacy Guard)](https://www.gnupg.org/documentation/manuals/gnupg/)  
[Ubuntu Manpage: gpg - OpenPGP encryption and signing tool](https://manpages.ubuntu.com/manpages/impish/en/man1/gpg.1.html)  
[How Do I Use GPG? | Liquid Web](https://www.liquidweb.com/kb/how-do-i-use-gpg/)  
[(6) What is a GPG key, and how do I create it? - Quora](https://www.quora.com/What-is-a-GPG-key-and-how-do-I-create-it)  
[(6) What are GPG keys? How are they used in Linux? - Quora](https://www.quora.com/What-are-GPG-keys-How-are-they-used-in-Linux)  
[(6) What is a GPG key ID? - Quora](https://www.quora.com/What-is-a-GPG-key-ID)  
[(6) How does PGP/GPG encryption work? - Quora](https://www.quora.com/How-does-PGP-GPG-encryption-work)  
[How To Use GPG to Encrypt and Sign Messages | DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-use-gpg-to-encrypt-and-sign-messages)  
[What is GPG / PGP and how do I use it?](https://www.privex.io/articles/what-is-gpg)  
[How to Use GPG Keys to Send Encrypted Messages | Linode](https://www.linode.com/docs/guides/gpg-keys-to-send-encrypted-messages/)  
[What's the Difference: PGP vs.GPG vs. Open PGP vs. GnuPG](https://www.goanywhere.com/blog/2019/03/28/pgp-vs-gpg-whats-the-difference)  
  
  
  
[gpg: what do I need to backup? - Server Fault](https://serverfault.com/questions/86048/gpg-what-do-i-need-to-backup)  
[Instructions for exporting/importing (backup/restore) GPG keys](https://gist.github.com/chrisroos/1205934)  
[How to Backup and Restore Your GPG Key | Risan Bagja Pradana](https://risanb.com/code/backup-restore-gpg-key/)  
[Phil's PGP Docs](https://www.phildev.net/pgp/gpg_moving_keys.html)    


#### Multiple SSh   

[SSH Keys with Multiple GitHub Accounts](https://medium.com/@trionkidnapper/ssh-keys-with-multiple-github-accounts-c67db56f191e)          
[Backup & restore openssh keys on antoher machine1](https://medium.com/@mattdark/backup-restore-github-gpg-ssh-keys-a335db22b953)      
[Backup & restore openssh keys on antoher machine2](https://askubuntu.com/questions/88712/how-do-i-backup-ssh-keys)      



