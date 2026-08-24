## Tworzy parę kluczy bez hasła
```sh
ssh-keygen -t ed25519 -C "nauczyciel-admin" -f ~/.ssh/id_ed25519_szkola -N ""
```

## Uruchomienie usługi SSH server
```sh
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```
