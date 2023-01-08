https://www.linuxuprising.com/2019/06/how-to-backup-google-photos-to-your.html

https://github.com/gilesknap/gphotos-sync


```
sudo apt install python3-pip
```


Export ~/.local/bin in PATH:

```
echo "export PATH=\"\$PATH:\$HOME/.local/bin\"" >> ~/.bashrc
```

Install gphotos-sync
```
python3 -m pip install pipenv
mkdir ~/gphotos-sync
cd ~/gphotos-sync
pipenv install gphotos-sync
```


