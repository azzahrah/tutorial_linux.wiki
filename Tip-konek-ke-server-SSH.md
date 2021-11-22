saat menjalan putty untuk konek ke server ssh kita, pastikan lakukan pengecekan  public key ecdsa terlebih dahulu,
lokasi file ada di /etc/ssh, kemudian ketikkan perintah seperti dibawah ini:

```
ssh-keygen -l -E sha256 -f ssh_host_ecdsa_key.pub
```