# R-Studio oder R-Server installieren

## R-Studio Windows

Zum installieren von R-Studio in Windows kannst du folgenden Link verwenden: [https://posit.co/download/rstudio-desktop/](https://posit.co/download/rstudio-desktop/).

## R-Studio Server für Ubuntu 22.04 und WSL2

1. Aktualisiere Packete

```shell
sudo apt-get update
sudo apt-get upgrade -y
```

2. Füge Repository-Key hinzu

```shell
wget -qO- https://cloud.r-project.org/bin/linux/ubuntu/marutter_pubkey.asc | sudo tee -a /etc/apt/trusted.gpg.d/cran_ubuntu_key.asc
sudo add-apt-repository "deb https://cloud.r-project.org/bin/linux/ubuntu $(lsb_release -cs)-cran40/"
```

Hier kannst du prüfen, ob es neue Versionen gibt: [Ubuntu Packages For R](https://cran.r-project.org/bin/linux/ubuntu/)

3. Installiere R und erforderliche Tools

```shell
sudo apt install -y r-base r-base-core r-recommended r-base-dev gdebi-core build-essential libcurl4-gnutls-dev libxml2-dev libssl-dev
sudo apt-get install gdebi-core
```

4. Installiere R-Studio Server

```shell
wget https://download2.rstudio.org/server/jammy/amd64/rstudio-server-2023.03.0-386-amd64.deb
sudo gdebi rstudio-server-2023.03.0-386-amd64.deb
```

Hier kannst du prüfen, ob es eine neue Version gibt: [Install RStudio Server](https://posit.co/download/rstudio-server/)

5. Starte den Server

```shell
sudo rstudio-server start
```

Anschließend kann der Server unter dieser URL aufgerufen werden: [http://localhost:8787](http://localhost:8787/)


5.1. Zum stoppen:

```shell
sudo rstudio-server stop
```

Quellen:
[Ubuntu Packages For R](https://cran.r-project.org/bin/linux/ubuntu/)
[Using RStudio Server in Windows WSL2](https://support.posit.co/hc/en-us/articles/360049776974-Using-RStudio-Server-in-Windows-WSL2)
[Install RStudio Server](https://posit.co/download/rstudio-server/)