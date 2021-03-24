In the context of this project, we decided to be able to remotely control and maintain the computing unit installed in the car wirelessly. This has several reasons:


///// BILD des Aufbaus/////

1. Fast access to the IO ports of the computing unit cannot be guaranteed in the installed state.
2. Easy and fast access to the system of the computing unit at the race track and on test stands 
3. No additional cables needed for connection 

As a cost-effective and reliable solution, we have chosen to connect via the SSH protocol using a WIFI access point placed on the computing unit. 
A laptop with Windows 10 operating system was selected as the client, since it was quickly available and we could also realize direct data visualizations via Tableau on it.
The Jetson AGX Xavier was logically the server.

## Install OpenSSH on client and server

On the client side, the opennssh server package was installed: 


`Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0`

on the server side the openssh server packet was installed accordingly

`sudo apt-get install openssh-server`

after the installation the status was checked and the service was configured to start automatically after every boot process:

`check status sudo service ssh status`

`sudo update-rc.d ssh defaults`

## Create and store the SSH keys

In order to simplify a later connection setup, a passwordless SSH key was created. Since the AccessPoint will only be active when the car is in test or race mode, a password protected SSH key seemed unnecessary.
to create the key, a wired network connection was established once.then a connection via opennssh was established. As soon as the connection was established, the SSH key could be created. for this purpose the ssh-key generator on the server was used.

`ssh-keygen -t rsa`

The key was created in the default directory and as already mentioned without password. The public key was copied into the corresponding directory. 

`cat /home/bfft-agx-1/.ssh/id_rsa.pub >> /home/bfft-agx-1/.ssh/authorized_keys`
 
After that we made sure that the key has the correct permission:

`chmod 644 /home/bfft-agx-1/.ssh/authorized_keys`
`ls -la /home/bfft-agx-1/.ssh/authorized_keys`

Afterwards the content of the private key file was copied`vi /home/bfft-agx-1/.ssh/id_rsa` and stored on the client machine as .txt file in the directory C:\Users\Administrator\.ssh with the name id_rsa.txt. 

