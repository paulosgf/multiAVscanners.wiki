# Instalação de AVs no Linux (Ubuntu)

## Instalando ClamAV
$ sudo apt-get install python-pyclamd clamav-daemon 

$ sudo freshclam					(baixa assinaturas) 

$ sudo /etc/init.d/clamav-daemon start 

$ wget http://www.eicar.org/download/eicar.com.txt 

$ clamscan eicar.com.txt				(testa EICAR - not a virus) 

$ python 

>>> import pyclamd					(testa a importação dos Python bindings) 

## Instalando Avast
Solicitar uma licença trial em: 

https://www.avast.com/linux-server-antivirus 

http://deb.avast.com/lin/repo				(repositório Deb) 

http://rpm.avast.com/lin/repo/dists/rhel/release	(repositório Rpm RH) 

http://files.avast.com/files/resellers/linux/avast.gpg	(chave publica Avast) 

sudo echo "deb http://deb.avast.com/lin/repo debian release" \ >> /etc/apt/sources.list 

sudo apt key add /path/to/avast.gpg 

sudo apt-get update 

sudo apt-get install avast 

### Config: 
/etc/avast/license.avastlic				(licença enviada por email) 

/etc/avast/avast.conf 

SOCKET = "/var/run/avast/scan.sock"			(descomentar) 

sudo /etc/init.d/avast restart				(reinicia daemon) 

$ scan eicar.com.txt					(testa EICAR - not a virus) 

## Instalando AVG
Baixar binário deb 32 bits: 

wget -O avg.deb http://download.avgfree.com/filedir/inst/avg2013flx-r3118-a6926.i386.deb 

sudo dpkg -i avg.deb 

Caso se fosse configurar para varredura ao acessar arquivo ou para mail SMTP, executar: 

sudo /opt/avg/av/bin/avgsetup 

sudo avgupdate						(baixa assinaturas) 

sudo avgscan -aPcijk -r /tmp/avgscan.log		/dir	OU 

sudo avgscan eicar.com.txt				(testa EICAR - not a virus) 

## Instalando F-Prot
Baixar binário deb 32 bits de: 

http://www.f-prot.com/download/home_user/download_fplinux.html 

tar zxvf fp-Linux.x86.32-ws.tar.gz 

sudo cp -R f-prot/ /opt/ 

cd /opt/f-prot/ 

sudo perl install-f-prot.pl					(instala F-Prot) 

$ /opt/f-prot/fpscan -r eicar.com.txt			(testa EICAR - not a virus) 

## Instalando Comodo
Baixar de: 

https://www.comodo.com/home/internet-security/antivirus-for-linux.php 

sudo dpkg -i cav-linux_x64.deb 				(Instala Comodo) 

sudo apt-get install -f 

sudo /opt/COMODO/post_setup.sh				(Configura Comodo) 

$ /opt/COMODO/cav					(GUI para atualizar AV. Clicar em Never Updated link) 

$ /opt/COMODO/cmdscan -v -s /home/paulosgf/AV/malware/eicar.com.txt (testa EICAR - not a virus. USA CAMINHO ABSOLUTO) 

Em caso de erro do módulo redirfs, vide: 

https://twistedlinux.wordpress.com/2016/02/03/install-free-antivirus-on-linux/ 

sudo /etc/init.d/cmdavd restart				(reinicia daemon) 

## Instalando Zoner Antivirus
Baixar de: 

http://www.zonerantivirus.com/stahnout?os=linux 

sudo dpkg -i zav-1.3.0-ubuntu-amd64.deb			(Instala Zoner) 

Registrar com email em: 

http://www.zonerantivirus.com/aktivace-produktu 

Colocar a chave de ativação em /etc/zav/zavd.conf 

UPDATE_KEY 

sudo /etc/init.d/zavd update				(baixa assinaturas) 

sudo /etc/init.d/zavd restart				(reinicia daemon) 

$ zavcli eicar.com.txt					(testa EICAR - not a virus) 

## Instalando Sophos
Baixar de: 

http://www.sophos.com/en-us/products/free-tools.aspx 

tar -xzvf sav-linux-free-9.tgz 

sudo sophos-av/install.sh 

Where do you want to install Sophos Anti-Virus? [/opt/sophos-av]	(configuração) 

Do you want to enable on-access scanning? Yes(Y)/No(N) [Y]> No 

Which type of auto-updating do you want? From Sophos(s)/From own server(o)/None(n) [s] 

Do you wish to install the Free (f) or Supported (s) version of SAV for Linux? [s]> f 

sudo /etc/init.d/sav-protect start			(inicia daemon) 

sudo /opt/sophos-av/bin/savscan -sc -f -rec eicar.com.txt (testa EICAR - not a virus) 

## Instalando Kaspersky
Baixar de: 

https://www.kaspersky.com.br/small-to-medium-business-security/downloads/file-server-free-trial 

Receber código de ativação por e-mail e resgatar arquivo com a chave de ativação em: 

https://activation.kaspersky.com/en/ 

sudo dpkg -i kav4fs_8.0.3-297_i386.deb			(instala Kaspersky) 

sudo /opt/kaspersky/kav4fs/bin/kav4fs-setup.pl		(configura Kaspersky) 

You need to specify a locale the Anti-Virus Service will use when applying the protection settings. pt_BR.utf8 

Installing the license 

To install it now, enter the path to your key file (or enter an empty string to continue without installing the key file): 

To install a key file as an active key later, execute the following command: 

/opt/kaspersky/kav4fs/bin/kav4fs-control --install-active-key <key filename> 

To install a key file as a supplementary key, execute the command: 

/opt/kaspersky/kav4fs/bin/kav4fs-control --install-suppl-key <key filename> 

Would you like to download the latest databases now? 

(If you answer 'yes', make sure you are connected to the Internet): [yes]: 

Would you like to enable scheduled updates? [N]:Y 

Would you like to compile the kernel-level real-time protection module? [yes]:no 

Would you like to disable the real-time protection? [no]:yes 

Would you like to set password for Kaspersky Web Management Console? [no]:yes 

Changing the password for accessing Web Management Console. 

Enter new password: 

To open the Kaspersky Anti-Virus web console enter the following address in the address line of the web browser: 

http://<ip-address-or-domain-name-of-the-protected-server>:9080 

You can change password for Kaspersky Web Management Console by executing 

/opt/kaspersky/kav4fs/bin/kav4fs-wmconsole-passwd 

Caso a key for instalada depois, reiniciar serviço: 

sudo /etc/init.d/kav4fs-supervisor restart 

sudo /opt/kaspersky/kav4fs/bin/kav4fs-control --scan-file eicar.com.txt (testa EICAR - not a virus) 

## Instalando BitDefender
Adquirir licença Bitdefender Antivirus Scanner for Unices em: 

https://www.bitdefender.com/site/Products/ScannerLicense/ 

Achar a chave de ativação e substituir pela adquirida: 

grep Key /opt/BitDefender-scanner/etc/bdscan.conf.dist 

Key =  F127FE30A0E2E1A18EC7 

e renomear arquivo para /opt/BitDefender-scanner/etc/bdscan.conf 

wget http://download.bitdefender.com/repos/deb/bd.key.asc 

sudo apt-key add bd.key.asc 

Editar  /etc/apt/sources.list: 

deb http://download.bitdefender.com/repos/deb/ bitdefender non-free 

sudo apt-get update 

sudo apt-get install bitdefender-common bitdefender-scanner (instala BitDefender)

sudo /opt/BitDefender/bin/bd setup			(configura BitDefender) 

sudo /opt/BitDefender/bin/bdconsole -f  eicar.com.txt	(testa EICAR - not a virus) 

sudo /opt/BitDefender-scanner/bin/bdscan --action=quarantine --verbose eicar.com.txt	(testa EICAR - not a virus) 

sudo /opt/BitDefender-scanner/bin/bdscan --update	(atualiza BitDefender) 

sudo /opt/BitDefender-scanner/bin/bdscan --info		(mostra a chave de registro) 

## Instalando Avira
1º) Instalar módulo Dazuko para scan on access: 

sudo apt-get install module-assistant 

wget http://www.dazuko.org/files/dazuko-source_2.3.3-1_all.deb 

sudo dpkg -i dazuko-source_2.3.3-1_all.deb 

sudo module-assistant prepare 

sudo m-a a-i dazuko 

Baixar pacote antivir_workstation-pers.tar.gz 

tar zxvf antivir_workstation-pers.tar.gz 

cd antivir-workstation-pers-3.1.3.5-0 

sudo ./install							(instala Avira) 

sudo /usr/lib/AntiVir/guard/avupdate-guard --product=Guard	(atualiza Avira) 

sudo /usr/lib/AntiVir/guard/avscan --quarantine-dir=/tmp --heur-level=3 -V  eicar.com.txt  (testa EICAR - not a virus)