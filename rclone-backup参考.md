## VPS内で鍵の生成
- 鍵生成
   - cd ~/.ssh/
   - ssh-keygen -t rsa
   - Enter file in which to save the key (/root/.ssh/id_rsa): >enter(skip)
   - Enter passphrase (empty for no passphrase): [パスワード入力]
   - Enter same passphrase again: [パスワード入力]  
   rcloneを使用するためには秘密鍵にパスフレーズが無いとダメみたいなので入力。
- FTPで秘密鍵の取り出し
- もし公開鍵がダブるようなら
   - cat id_rsa.pub >> authorized_keys  
で公開鍵の合成。

## rclone config 作成

- Enter name for new remote.  
name> hoge-vps
   - 設定名入力
- Option Storage.  
Type of storage to configure.  
Choose a number from below, or type in your own value.  
 1 / 1Fichier  
   \ (fichier)  
 2 / Akamai NetStorage  
   \ (netstorage)  
     (...略...)  
Storage> sftp
   - サービス選択
- Option host.  
SSH host to connect to.  
E.g. "example.com".  
Enter a value.  
host> hoge.info
   - バックアップ対象とするサーバーのドメイン
- Option user.  
SSH username.  
Enter a string value. Press Enter for the default (HogePC\hogename).
user> root
   - SSHユーザー名
- Option port.  
SSH port number.  
Enter a signed integer. Press Enter for the default (22)  .
port>  
   - ポート番号。デフォルトで22なので空欄省略
- Option pass.  
SSH password, leave blank to use ssh-agent.  
Choose an alternative below. Press Enter for the default (n).  
y) Yes, type in my own password  
g) Generate random password  
n) No, leave this optional password blank (default)  
y/g/n> y  
Enter the password:  
password:  
Confirm the password:  
password:  
   - SSHパスワード入力
- Option key_pem.  
Raw PEM-encoded private key.  
If specified, will override key_file parameter.  
Enter a value. Press Enter to leave empty.  
key_pem>  
   - 秘密鍵入力。多分べた書きしたい時に使う。ファイルで指定するので省略
- Option key_file.  
Path to PEM-encoded private key file.  
Leave blank or set key-use-agent to use ssh-agent.  
Leading `~` will be expanded in the file name as will environment variables such as `${RCLONE_CONFIG_DIR}`.  
Enter a value. Press Enter to leave empty.  
key_file> C:\Users\hogename\Desktop\hogedir\hogedir\id_rsa  
   - 秘密鍵のパス指定。
- Option key_file_pass.  
The passphrase to decrypt the PEM-encoded private key file.  
Only PEM encrypted key files (old OpenSSH format) are supported. Encrypted keys  
in the new OpenSSH format can't be used.  
Choose an alternative below. Press Enter for the default (n).  
y) Yes, type in my own password  
g) Generate random password  
n) No, leave this optional password blank (default)  
y/g/n> y  
Enter the password:  
password:  
Confirm the password:  
password:  
   - 秘密鍵のパスフレーズ入力。SSHパスワードを入力してるので多分必要ないが、一応入力。
- Option pubkey_file.
Optional path to public key file.  
Set this if you have a signed certificate you want to use for authentication.  
Leading `~` will be expanded in the file name as will environment variables such as `${RCLONE_CONFIG_DIR}`.  
Enter a value. Press Enter to leave empty.  
pubkey_file>  
   - 公開鍵のパス指定。ローカルPCには公開鍵は無いので省略。
- Option key_use_agent.  
When set forces the usage of the ssh-agent.  
When key-file is also set, the ".pub" file of the specified key-file is read and only the associated key is  
requested from the ssh-agent. This allows to avoid `Too many authentication failures for *username*` errors  
when the ssh-agent contains many keys.  
Enter a boolean value (true or false). Press Enter for the default (false).  
key_use_agent>  
   - 省略。
- Option use_insecure_cipher.  
Enable the use of insecure ciphers and key exchange methods.  
This enables the use of the following insecure ciphers and key exchange methods:  
-aes128-cbc  
-aes192-cbc  
-aes256-cbc  
-3des-cbc  
-diffie-hellman-group-exchange-sha256  
-diffie-hellman-group-exchange-sha1  
Those algorithms are insecure and may allow plaintext data to be recovered by an attacker.  
Choose a number from below, or type in your own boolean value (true or false).  
Press Enter for the default (false).  
 1 / Use default Cipher list.  
   \ (false)  
 2 / Enables the use of the aes128-cbc cipher and diffie-hellman-group-exchange-sha256, diffie-hellman-group-exchange-sha1 key exchange.  
   \ (true)  
use_insecure_cipher>  
   - 省略。
- Option disable_hashcheck.  
Disable the execution of SSH commands to determine if remote file hashing is available.  
Leave blank or set to false to enable hashing (recommended), set to true to disable hashing.  
Enter a boolean value (true or false). Press Enter for the default (false).  
disable_hashcheck>  
   - 省略
- Edit advanced config?  
y) Yes  
n) No (default)  
y/n>  
   - 省略
- Configuration complete.  
Options:  
-type: sftp  
-host: test.sohocaddie.info  
-user: root  
-pass: *** ENCRYPTED ***  
-key_file: C:\Users\m-ono\Desktop\KAGOYA\test.sohocaddie\id_rsa  
-key_file_pass: *** ENCRYPTED ***  
Keep this "hoge-vps" remote?  
y) Yes this is OK (default)  
e) Edit this remote  
d) Delete this remote  
y/e/d>
   - 省略（省略で確定）  

Current remotes:  
  
Name                 Type  
  
hoge-vps             sftp  
test-vps             sftp  
e Edit existing remote  
n New remote  
d Delete remote  
r Rename remote  
c Copy remote  
s Set configuration password  
q Quit config  
e/n/d/r/c/s/q> q  
---

## リモート中身確認

C:\Users\m-ono>rclone lsd hoge-vps:/root/  
          -1 2022-05-06 13:55:02        -1 .ansible  
          -1 2020-08-19 14:34:51        -1 .cache  
          -1 2022-07-25 10:31:40        -1 .config  
          -1 2022-05-06 14:15:26        -1 .docker  
          -1 2022-07-25 10:18:24        -1 .ssh  
          -1 2022-05-06 14:09:47        -1 hogedir  
---

## バックアップコマンド

- rclone sync [rclone設定名]:[backup対象path] [backup先ローカルpath] --progress --create-empty-src-dirs  
 (例) rclone sync test-vps:/root/soho-caddie C:\Users\hogename\Desktop\Caddie-BackUp --progress --create-empty-src-dirs