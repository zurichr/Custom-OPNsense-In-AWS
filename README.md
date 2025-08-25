## Deploying a custom OPNsense image to AWS EC2
Recently, I was tasked with deploying a custom [**OPNsense**](https://opnsense.org) image to **AWS EC2** for testing purposes. Motivated by the lack of up-to-date and detailed documentation on how to deploy a custom OPNsense (FreeBSD-based) image to AWS, I decided to share my experience and steps with the community.

> ⚠️ **Disclaimer:**  
This guide is intended for **testing and educational purposes**. It is **not a replacement** for the official OPNsense® Firewall/Router/VPN/IDPS offering available on the AWS Marketplace.  
While it is theoretically possible to use this setup in production, please be aware that AWS won't support you on this - if something breaks, you're on your own 😉

---

### High-level overview

To successfully deploy a custom OPNsense image to AWS EC2, follow these steps:

[1. **Prepare the image using Hyper-V**](#1-prepare-the-image-using-hyper-v)  
[2. **Modify the local installation to meet AWS requirements**](#2-modify-the-local-installation-to-meet-aws-requirements)  
[3. **Upload the virtual hard disk (VHDX) to an S3 bucket**](#3-upload-the-virtual-hard-disk-vhdx-to-an-s3-bucket)  
[4. **Import a snapshot from the VHDX stored in S3**](#4-import-a-snapshot-from-the-vhdx-stored-in-s3)  
[5. **Create a private AMI from the snapshot**](#5-create-a-private-ami-from-the-snapshot)    
[6. **Launch an EC2 instance using the private AMI**](#6-launch-an-ec2-instance-using-the-private-ami)  

Ready to saddle up and deploy? Let’s dive in!

---

### 1. Prepare the image using Hyper-V

- Download and unzip the ISO image from the official site: https://opnsense.org  
  <img src="screenshots/website.png" width="600">

- Start Hyper-V. Assume you've already configured your virtual switch to allow your future VM to access the network.

- Start the VM creation wizard and specify the name and location.  
  <img src="screenshots/wizz-1.png" width="600">

- Pick **Generation 2** for the VM (UEFI).  
  <img src="screenshots/wizz-2.png" width="600">

- Leave the startup memory as-is. It might complain later, but you won't use it in Hyper-V for long anyway.  
  <img src="screenshots/wizz-3.png" width="600">

- Connect the default NIC to the virtual switch (I used the default one running in bridge mode with my physical NIC).  
  <img src="screenshots/wizz-4.png" width="600">

- Create a virtual hard disk. A minimum of 8 GB is recommended.  
  <img src="screenshots/wizz-5.png" width="600">

- Attach the ISO image you downloaded earlier.  
  <img src="screenshots/wizz-6.png" width="600">

- Make sure your summary looks like this before proceeding.  
  <img src="screenshots/wizz-7.png" width="600">

- Go to the new VM settings and ensure your virtual DVD drive (ISO image) is the first boot device.  
  <img src="screenshots/wizz-8.png" width="600">

- Disable **Secure Boot**.  
  <img src="screenshots/wizz-9.png" width="600">

- Disable **Checkpoints** (otherwise you'll end up with a VHDX + delta file with all the changes).  
  <img src="screenshots/wizz-10.png" width="600">

- Add an additional network adapter (we need both WAN and LAN NICs, right?) and attach it to the same switch accessible from your host machine.  
  <img src="screenshots/wizz-11.png" width="600">

- Start the VM.  
  <img src="screenshots/wizz-12.png" width="600">

If you get something like this at the end of the boot process, that's a good sign. Log in with:

- **Username:** `installer`  
- **Password:** `opnsense`  
  <img src="screenshots/terminal-1.png" width="600">

- Choose your desired keymap.  
  <img src="screenshots/terminal-2.png" width="600">

- Choose **Other Modes** → **Auto (ZFS)** in the submenu.  
  <img src="screenshots/terminal-3.png" width="600">  
  <img src="screenshots/terminal-4.png" width="600">

- Proceed with the installation.  
  <img src="screenshots/terminal-5.png" width="600">

- Choose **Stripe** - you have only one disk.  
  <img src="screenshots/terminal-6.png" width="600">

- Pick the only disk available (use space bar).  
  <img src="screenshots/terminal-7.png" width="600">

- Confirm destruction of current content (even if it's empty, it's required).  
  <img src="screenshots/terminal-8.png" width="600">

- Grab a coffee or beer while this finishes 😉  
  <img src="screenshots/terminal-9.png" width="600">

- Confirm and exit. You can change your password later - or right away if you're paranoid 😉  
  <img src="screenshots/terminal-10.png" width="600">

- Power down the system (don't reboot yet - remember, the ISO is still the first boot device).  
  <img src="screenshots/terminal-11.png" width="600">

- Detach the ISO image and make sure your VHDX is now the first boot device.  
  <img src="screenshots/detach-iso.png" width="600">

- In the OPNsense menu, choose option `2` and set your LAN interface to get its IP from the DHCP server.  
  <img src="screenshots/assign-if-dhcp.png" width="600">


##### [Back to High-level overview](#high-level-overview)
---

### 2. Modify the local installation to meet AWS requirements

- Log in to `https://<LAN IP>`

- **Username:** `root`  
- **Password:** `opnsense` (or the password you’ve set)

- Go to **System → Administration** and configure the following:

  - Disable **HTTP_REFERER enforcement check**  
    *(Leaving this unchecked would prevent you from logging in once the image is deployed to AWS and you assign an Elastic IP.)*
  - Enable **Secure Shell**  
    *(You might want to access your OPNsense instance via SSH.)*
  - Permit **root user login**
  - Permit **password login**
  - Check the **Console driver**
  - Set **Primary console** to **Serial console**  
    *(The EC2 Serial Console is a feature provided by AWS for troubleshooting EC2 instances, especially when network access is unavailable. It connects to the instance's low-level system console, similar to a physical serial port. This is extremely useful because you can later access your VM from the serial console to assign interfaces and complete setup.)*
  - Set **Secondary console** to **VGA console**
  - Uncheck the **Password protect the console menu**

  <img src="screenshots/web-console-1.png" width="600">

- Go to **Firewall → Rules → WAN** and enable **SSH** and **HTTPS** access from the internet.  
  *(This allows you to access the instance using Elastic IP once it's up and running. Be sure to disable this rule after configuration. In production, access should only be allowed via LAN or VPN.)*

  <img src="screenshots/web-console-2.png" width="600">


##### [Back to High-level overview](#high-level-overview)
---

### 3. Upload the virtual hard disk (VHDX) to an S3 bucket

- Shut down your VM in Hyper-V. **Don't forget this step!**
- Upload the VHDX file to an AWS S3 bucket.  
  *(Make sure the bucket is in the same region where you plan to run your EC2 instance.)*

  <img src="screenshots/s3.png" width="600">


##### [Back to High-level overview](#high-level-overview)
---

### 4. Import a snapshot from the VHDX stored in S3

- Open **AWS CloudShell** in the AWS web console and start importing your VHDX from S3:

```bash
aws ec2 import-snapshot \
    --description "OPNsense VHDX import" \
    --disk-container "Format=vhdx,UserBucket={S3Bucket=<bucket-name>,S3Key=<disk-name>.vhdx}" \
    --region <your-region>
```

You’ll get a JSON response like:

```json
{
    "ImportTaskId": "import-snap-abcdef1234567890"
}
```

<img src="screenshots/s3-cloudshell.png" width="600">

- Check the import status:

```bash
aws ec2 describe-import-snapshot-tasks \
    --import-task-ids import-snap-abcdef1234567890 \  # use your import-snap ID from the previous step
    --region <your-region>
```

**Status values:**

- `active` → importing/converting  
- `completed` → ready  
- `deleted` → failed  

Wait until `Status = completed`.


##### [Back to High-level overview](#high-level-overview)
---

### 5. Create a private AMI from the snapshot

Since you used a Generation 2 VM, make sure the boot mode is **UEFI** and [**ENA (Elastic Network Adapter)**](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/enhanced-networking-ena.html) is enabled.  
Unlike pfSense CE, OPNsense has a prebuilt [`if_ena.ko`](https://github.com/amzn/amzn-drivers/blob/master/kernel/fbsd/ena/README.rst) kernel module required to load ENA.

```bash
aws ec2 register-image \
  --name "OPNsense" \
  --architecture x86_64 \
  --root-device-name /dev/sda1 \
  --block-device-mappings DeviceName=/dev/sda1,Ebs={SnapshotId=snap-abcdef1234567890} \  # use your snapshot ID
  --virtualization-type hvm \
  --boot-mode uefi \
  --ena-support \
  --region <your-region> \
  --description "OPNsense"
```

You should now see your custom AMI under **EC2 → Images → AMIs** in the AWS web console.

<img src="screenshots/ami-menu.png" width="600">


##### [Back to High-level overview](#high-level-overview)
---

### 6. Launch an EC2 instance using the private AMI

- Click on the AMI ID in the AWS web console and select **"Launch instance from AMI"** in the upper-right corner.

> 💡 *Assuming you've already set up your VPC, public/private subnets, and network security groups.*

- Give the EC2 instance a descriptive name and choose at least `t3.small` as the instance type.

  <img src="screenshots/ec2-launch-1.png" width="600">

- Choose the correct VPC, subnet, and network security group.

  <img src="screenshots/ec2-launch-2.png" width="600">

- Add another NIC (we need two NICs, remember?) and allocate at least 8 GB of storage.

  <img src="screenshots/ec2-launch-3.png" width="600">

- Launch the instance and connect using the **serial console** that we previously enabled.

  <img src="screenshots/ec2-connect-serial.png" width="600">

- Assign the ENA interfaces (if not done automatically) using the OPNsense interactive menu.

  <img src="screenshots/ec2-connect-serial-1.png" width="600">

- Assign the **Elastic IP** to the WAN NIC.  
  *(You can find the correct interface ID in the EC2 "Networking" tab.)*

At this point, you should be able to access your OPNsense EC2 instance from your browser at:

```
https://<WAN IP>
```

> ⚠️ **Reminder:**  
Don't forget to revert the WAN firewall rules described in step #2 once you're done with setup. OPNsense should only be accessible from a trusted LAN subnet or via VPN.


##### [Back to High-level overview](#high-level-overview)
---

🎉 **Congratulations! You made it!** 😄

---
