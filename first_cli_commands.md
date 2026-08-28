### Tworzy parę kluczy bez hasła
```sh
ssh-keygen -t ed25519 -C "nauczyciel-admin" -f ~/.ssh/id_ed25519_szkola -N ""
```
### Tworzy konto uczen bez hasła
```sh
sudo adduser --disabled-password --gecos "" uczen
sudo passwd -d uczen
```
### Blokada zmiany hasła ucznia
```sh
sudo passwd -l uczen
```
### Ustawienie nazwy komputera ucznia (zmień XX na numer) i uruchomienie avahi
```sh
sudo hostnamectl set-hostname uczenXX
sudo apt update
sudo apt install -y openssh-server avahi-daemon
sudo systemctl enable --now ssh avahi-daemon
```
### Instalacja Avahi u Nauczyciela
```sh
sudo apt install -y avahi-utils
```
### Kopiuje klucze publiczne Nauczyciela na komputery uczniów (z listy z pliku uczniowie.txt)
```sh
while read host; do
  ssh-copy-id -i ~/.ssh/id_ed25519_szkola.pub -o ConnectTimeout=5 nauczyciel@"$host"
done < ~/uczniowie.txt
```
### ANSIBLE - Sprawdza widoczność komputerów uczniów (z listy w inventory.ini)
```sh
ansible uczniowie -i inventory.ini -m ping
```
### Instaluje Chrome na komputerach z listy (wg. pliku YAML) z podaniem hasła sudo
```sh
ansible-playbook -i inventory.ini install_chrome.yml -f 18
```
### Ustawia bezpieczne polityki w Chrome
```sh
ansible-playbook -i inventory.ini chrome_policy.yml -f 19
```
### Wyłącz wszystkie komputery uczniów NATYCHMIAST
```sh
ansible uczniowie -i inventory.ini -m ansible.builtin.command -a "shutdown -h now" --become
```
```sh
~/ansible-szkola/wylacz_wszystkie.sh
```
### Usunięcie Firefox z komputerów uczniów
```sh
ansible-playbook -i inventory.ini firefox_remove.yml -f 18
```
### Dodanie pliku domenta.txt
```sh
ansible-playbook -i inventory.ini domena_txt.yml -f 18
```
