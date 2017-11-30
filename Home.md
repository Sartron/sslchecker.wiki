## Overview
SSL Checker is a script that uses the following functions of the OpenSSL binary in order to interpret basic SSL certificate information:
* `openssl s_client`
* `openssl x509`  

This script was originally designed for a [cPanel bug (CPANEL-9214)](https://forums.cpanel.net/threads/576801/), but evolved into a general SSL checking script.

## Requirements/Dependencies
This script has been tested on CentOS 5-7 servers and based on testing the following requirements must be met for successful execution:
* **OpenSSL**
    * < 0.9.8f: SNI support disabled
    * \>= 0.9.8f: SNI support enabled
* **Bash**