## SOW REST (FileDrop) OVA Import

## Starting the VM

* Access esxi server with valid credentials

* Create a new Linux, Ubuntu (64-bit) VM with minimal hardware specs
    * 1 CPU
    * 1 GB RAM
    * 16 GB of Harddisk (remember to make disk Provisioning to be thin provisioned)) 

  ![image](https://user-images.githubusercontent.com/58347752/100459771-b0a60a80-30ce-11eb-959e-018d88a8cf2b.png)

* Set CD/DVD drive is connected at power on and choose the ISO to boot from

  ![image](https://user-images.githubusercontent.com/58347752/100460151-66715900-30cf-11eb-914e-2f802acb5052.png)

* Finish installation and boot the machine with default configuration

* Once you "Power ON" your Machine start with setup. Pay attention to the steps below. 

* In the network configuration, under ens160, edit the IPV4 method to be manual and add the network configuration. Example on image below. This IP addresses are ESXi related and can be obtained from corresponding channel.

  ![Networkconnection](https://user-images.githubusercontent.com/70108899/100768735-82d90280-33fb-11eb-8e1d-f60164fad167.PNG)

* Set the username to be glasswall and set password to agreed password (you can also use `user/secret` in testing purposes)

Once installation is done restart the VM and press enter when it asks to remove the CD

Creating VM on ESXi, video instructions: **https://www.loom.com/share/1b81bef51ea341938bb8dd04a2d62ee9**

## Importing OVA to ESXI

- Download all files from **s3://glasswall-sow-ova/vms/SOW-REST/** (AWS s3 bucket)

- Login to VMware ESXi with a privliged user (i.e: **root**)

- From sidebase choose **Virtual machines**

- Click **Create / Register VM**

- Choose **Deploy a virtual machine from OVF or  OVA file**

- Click **Click to select files or drag/drop** and select the **.ovf**, **.vmdk**, **.nvram** and the **.mf** files downloaded from the S3 bucket 

- Select desired storage and *optionally* tweak VM configuration

- Wait for the import to finish

- login as **`user`** using the password **`secret`**
* Unless your environment does **not** use DHCP for network configuration,  you should have everything running
  
  If DHCP isn't used or for some reason the VM could not fetch automatic network configuration (this is the case for ESXi VM), you will have to:
  
  - Configure network manually, this can be done by modifying `/etc/netplan/01-netcfg.yaml` , for reference, you can use this example:
    
    ```yaml
    network:
      version: 2
        renderer: networkd
        ethernets:
          eth0:
            addresses:
              - 192.168.0.3/24 # Replace this with desired IP address in CIDR format
            gateway4: 192.168.0.1 # Replace this with desired gateway
              nameservers:
                addresses: [8.8.8.8, 1.1.1.1] # Replace DNS servers if needed
    ```
  
  - run: `sudo netplan apply`
  - Restart k3s service by executing `sudo systemctl restart k3s`
## SOW REST (FileDrop) OVA Usage

* From a web browser, navigate to the VM IP address over HTTPS 
    (i.e: `https://<VM IP>/`) 
    and access the project UI
* Login (no pass is needed at the moment)
## GovUK Offline OVA Import

## Starting the VM

* Access ESXi server with valid credentials 

* Create a new Linux, Ubuntu (64-bit) VM with the follwing hardware specs:
    * 1 CPU,
    * 1 GB RAM
    * 80 GB of Harddisk (set disk Provisioning to be thin provisioned) 


* Set CD/DVD drive is connected at power on and choose the ISO to boot from (live ubuntu server iso)

  ![image](https://user-images.githubusercontent.com/58347752/100460151-66715900-30cf-11eb-914e-2f802acb5052.png)
  
* Finish installation and reboot the VM.

## Importing OVA to ESXI

- Download **s3://glasswall-sow-ova/vms/gov-uk/GovUK.ova** (AWS S3 bucket), you can download it [here](https://glasswall-sow-ova.s3-eu-west-1.amazonaws.com/vms/gov-uk/GovUK.ova)

- Login to VMware ESXi with a privliged user (i.e: **root**)

- From sidebase choose **Virtual machines**

- Click **Create / Register VM**

- Choose **Deploy a virtual machine from OVF or  OVA file**

- Click **Click to select files or drag/drop** and select the **.ova** file downloaded from the S3 bucket 

- Select desired storage and *optionally* tweak VM configuration

- Wait for the import to finish

- Start the VM and wait until it's fully booted

- login as **`glasswall`** using the password **`Gl@$$wall`**

* Unless your environment does **not** use DHCP for network configuration,  you should have everything running, you can get your VM ip by running `ip addr show`
  
  If DHCP isn't used or for some reason the VM could not fetch automatic network configuration, you will have to:
  
  - Configure network manually, this can be done by modifying `/etc/netplan/network.yaml` , for reference, you can use this example:
    
    ```yaml
    network:
      version: 2
        ethernets:
          eth0:
            addresses:
              - 192.168.0.3/24 # Replace this with desired IP address in CIDR format
            gateway4: 192.168.0.1 # Replace this with desired gateway
            nameservers:
              addresses: [8.8.8.8, 1.1.1.1] # Replace DNS servers if needed
    ```

- Run `sudo netplan apply` to apply new network configuration

- Edit the local computer hosts file (C:\Windows\System32\drivers\etc\hosts on WIN, /etc/hosts on MAC and Linux), append the following to the end of the file, replace the placeholder with the VM ip address
  
  ```
  <VM IP ADDRESS> www.gov.uk assets.publishing.service.gov.uk www.gov.uk.local assets.publishing.service.gov.uk.local
  ```
## GovUK offline OVA Usage

### GovUK OVA (OVF + VMDK) is hosting a clone of `www.gov.uk` website.
### This hosting clone has the html of www.gov.uk recursively scraped + all files linked in www.gov.uk in assets.publishing.service.gov.uk.
### This is all packed inside gov_uk.zip.


* Download ca.pem from the VM home folder, this can be done by running `scp`  from your client computer as in the following example, replace the placeholder IP with the VM IP
  
  ```bash
  scp glasswall@<VM IP ADDRESS>:/home/glasswall/ca.pem .
  ```

* Open firefox, From the menu choose ***Preferences*** and search for ***certificates*** and press of ***View certificates*** 

* From the ***Authorities*** tab, Import the created file on your desktop ***ca.pem*** and make sure to trust it

![image](https://user-images.githubusercontent.com/58347752/101023030-de7dca00-357a-11eb-8335-78de7f89aee1.png)

![image](https://user-images.githubusercontent.com/58347752/101023218-21d83880-357b-11eb-9059-1911dd0b410d.png)

* Try to access gov uk website: **https://www.gov.uk**
## Linux Desktop OVA Import

## Starting the VM

* Access ESXi server with valid credentials 

* Create a new Ubuntu linux (64-bit) VM with:
  * 2 CPU
  * 4 GB ram 
  * 32 GB of Harddisk (set disk Provisioning to be thin provisioned) 

  ![image](https://user-images.githubusercontent.com/58347752/101004090-23006a00-3569-11eb-9052-1f5a9d3dbb99.png)

* Also CD/DVD drive is connected at power on and choose ***UBUNTU DESKTOP ISO*** to boot from

  ![image](https://user-images.githubusercontent.com/58347752/101005217-74a8f480-3569-11eb-8e7d-2fa83835c179.png)

* Finish installation and reboot the VM.

## Importing OVA to ESXI

* From the controller (or from whatever the machine you have exported the OVA file to), access the esxi server
* Register a new VM and choose to be deployed from OVA or OVF file option
* Upload the OVA file and then finish the installation with default configuration
* Wait the upload to be done
* Linux Desktop VM is now ready to be used
## LinuxDesktop OVA Usage

* Login into the VM that has Linux Desktop OVA imported: (`glasswall/Gl@$$wall`)
* Open Firefox and verify home page is set to: https://github.com/k8-proxy/ESXI-setup-server/wiki
* Run `ip a` to check VM ip and use it in case you want to ssh or connect to remote Desktop
## Shared Storage (TrueNas) OVA Import

## Starting the VM

* Download TrueNas .iso file 

        Link - https://truenas.com/download 

* Upload downloaded .iso file to datastore of ESXi

    * Open and login to ESXI server in browser
    * Go to Storage-->datastore1-->Datastore browser-->Upload
    * Upload the .iso file downloaded in above step.


1. Click on Create / Register VM
   
2. Select create new virtual machine and click Next

3. Give some name to VM 
   Select 
       - Guest OS - other
       - Guest OS Version - FreeBSD 12 or later versions (64-bit)

4. Select proper Storage in next screen and click next

5. Customize settings specifications
    - CPU - 2
    - RAM - 8gb ( select checkbox "Reserve all guest memory (All locked)" )
    - Hard disk - Create 3 hard discs , 
      1. HardDisc 1 - 8 gb and thin provisioned.
      2. HardDisc 2 - 16 gb and thin provisioned.
      3. HardDisc 3 - 16 gb and thin provisioned.
    
    - Click on add another device and select SCSI Controller , select LSI Logic Parallel from dropdown.
    - Expand CD/DVD Media ,Select Datastore ISO file and select TrueNas ISO which was uploaded in earlier step. 

        ![pp](https://user-images.githubusercontent.com/70108899/101371990-b27c8480-38ab-11eb-85eb-98f87b327966.PNG)
        Figure 1: TrueNAS VM Custom settings.
6. Select Next and click finish.

## Importing OVA to ESXI

* From the controller (or from whatever the machine you have exported the OVA file to), access the esxi server
* Register a new VM and choose to be deployed from OVA or OVF file option
* Upload the OVA file and then finish the installation with default configuration
* Wait the upload to be done
* TrueNas VM is now ready to be used
## Shared Storage (TrueNas) OVA Usage

* Open the Network Interface IP in browser to open TrueNAS UI


     Open https://{Network Interface IPv4}
        
        username: root
        ( The password will be the one entered in step 4 )
        
   ![image](https://user-images.githubusercontent.com/64204445/101631967-35881100-3a4b-11eb-81f6-90304c9ecc78.png)
