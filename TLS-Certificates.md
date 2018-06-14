## TLS Certificates
### **`WARNING: You should generate your own TLS certificates and replace the default certificates that ship with Merlin`**

To facilitate ease of use, a TLS X.509 private and public certificate is distributed with Merlin. This allows a user to start using Merlin right away. However, this key is widely distributed and is considered public knowledge. You should generate your own certificates and replace the default certificates that ship with Merlin. The default location for the certificates is the `data/x509` directory. The `openssl` command can be used from a Linux system to generate a key pair.

The following message is presented to alert the user that the distributed testing public key is in use:

`Merlin» [!]Insecure publicly distributed Merlin x.509 testing certificate in use`