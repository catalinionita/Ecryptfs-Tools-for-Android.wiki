Follow these steps in order to build libefs for Nexus7:

1 Go to the AOSP Downloading page: http://source.android.com/source/downloading.html[AOSP] and follow the first two steps from there to install and initialize the Google Repo Client:

1.1 Make sure you have a +bin/+ directory in your home directory and that it is included in your path:
[source,bash]
----
$ mkdir ~/bin
$ PATH=~/bin:$PATH
----

1.2 Download the Repo tool and ensure that it is executable:
[source,bash]
----
$ curl http://commondatastorage.googleapis.com/git-repo-downloads/repo > ~/bin/grepo
$ chmod a+x ~/bin/grepo
----

2 Create a folder called +nexus7_kernel+ and clone inside it the kernel project for Nexus 7. After the kernel has been cloned, checkout to +android-tegra3-grouper-3.1-kitkat-mr0+.
[source,bash]
----
$ git clone https://android.googlesource.com/kernel/tegra.git nexus7_kernel
$ git checkout android-tegra3-grouper-3.1-kitkat-mr0
----
3 Create a folder called +AOSP_TREE+:
[source,bash]
----
$ mkdir AOSP_TREE
$ cd AOSP_TREE
----
4 Initialize the repository inside +AOSP_TREE+ folder and sync it: 
[source,bash]
----
$ grepo init -u https://android.googlesource.com/platform/manifest -b android-4.4_r1.2
$ grepo sync -j8
----
5 After the AOSP tree has been synced, download inside it the following drivers for Nexus 7 (https://developers.google.com/android/nexus/drivers#tilapiakrt16s[tilapiakrt16s]), unzip and run them:

Tilapia:
[source,bash]
----
$ wget https://dl.google.com/dl/android/aosp/asus-tilapia-krt16s-e0d601b8.tgz
$ wget https://dl.google.com/dl/android/aosp/broadcom-tilapia-krt16s-da848a3d.tgz
$ wget https://dl.google.com/dl/android/aosp/elan-tilapia-krt16s-b7b013e8.tgz
$ wget https://dl.google.com/dl/android/aosp/invensense-tilapia-krt16s-e34caaf5.tgz
$ wget https://dl.google.com/dl/android/aosp/nvidia-tilapia-krt16s-49431491.tgz
$ wget https://dl.google.com/dl/android/aosp/nxp-tilapia-krt16s-338abeba.tgz
$ wget https://dl.google.com/dl/android/aosp/widevine-tilapia-krt16s-0d925939.tgz
$ tar -xvf asus-tilapia-krt16s-e0d601b8.tgz && tar -xvf broadcom-tilapia-krt16s-da848a3d.tgz && tar -xvf elan-tilapia-krt16s-b7b013e8.tgz && tar -xvf invensense-tilapia-krt16s-e34caaf5.tgz && tar -xvf nvidia-tilapia-krt16s-49431491.tgz && tar -xvf nxp-tilapia-krt16s-338abeba.tgz && tar -xvf widevine-tilapia-krt16s-0d925939.tgz
$ chmod a+x extract-*
$ ./extract-asus-tilapia.sh && ./extract-broadcom-tilapia.sh && ./extract-elan-tilapia.sh && ./extract-invensense-tilapia.sh && ./extract-nvidia-tilapia.sh && ./extract-nxp-tilapia.sh && ./extract-widevine-tilapia.sh
----

6 After all the drivers have been copied inside the +/vendor/+ folder, source the tree, lunch +full_mako-eng+ or +full_tilapia-eng+ and build it:

Tilapia:
[source,bash]
----
$ source build/envsetup.sh
$ lunch full_tilapia-eng
$ make -j8
----

There could be an issue for +Tilapia+ which ends with the failing of +make -j8+:
----
In file included from vendor/nvidia/tilapia/keymaster/keymaster_grouper.cpp:39:0:libnativehelper/include/nativehelper/UniquePtr.h:20:38: fatal error: algorithm: No such file or directory+
----
Fix:

----
Change LOCAL_C_INCLUDES and LOCAL_SHARED_LIBRARIES of vendor/nvidia/tilapia/keymaster/Android.mk to the following:

# Note that "bionic" is needed because of stlport
LOCAL_C_INCLUDES := \
        bionic \
        libcore/include \
        external/openssl/include \
        external/stlport/stlport \
        $(LOCAL_PATH)/../security/tf_sdk/include

LOCAL_SHARED_LIBRARIES := libcutils liblog libcrypto libstlport \
        libtf_crypto_sst
----

If this is the case, apply the fix and rerun +$ make -j8+ command.

7 Enable the Nexus 7 tablet for your Linux machine:

7.1 Connect the tablet using an USB cable and issue the following commands:
[source,bash]
----
$ adb reboot bootloader
----
Wait for the tablet to reboot in bootloader then issue the following command:
[source,bash]
----
$ lsusb
----
7.2 You will see a list of USB devices. Among them, find: the +Google Inc.+ device and save the ID: (e.g +18d1:4ee2+)

7.3 Edit the +udev+ by adding the proper rules:
[source,bash]
----
$ sudo gedit /etc/udev/rules.d/70-persistent-net.rules
#ASUS - Nexus 7 18d1:4ee2
SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="0666"
----
7.4 Restart +udev+:
[source,bash]
----
$ sudo service udev restart
----
7.5 Unplug and plug again the tablet and run the following command:
[source,bash]
----
$ fastboot devices
----
You should be able to see the List of devices attached, containing the Nexus 7 tablet's serial number.

8 Flash the image on the device
[source,bash]
----
$ cd $OUT
----
You should be entered in: +/AOSP_TREE/out/target/product/tilapia+
[source,bash]
----
$ fastboot -w flashall
----
The tablet should be flashed properly and rebooted. At this point you have installed a vanilla KitKat image on a Nexus 7 tablet.
	
9 Get +efs-tools+

9.1 Log in to github.com and search for https://github.com/catalinionita/Ecryptfs-Tools-for-Android[Ecryptfs-Tools-for-Android] project

9.2  Create a folder outside +AOSP_TREE+ (e.g. +git_efstools+) and clone the efs_tools project inside it.
[source,bash]
----
$ git clone https://github.com/catalinionita/Ecryptfs-Tools-for-Android.git git_efstools
----
9.3 Move the folder to +/AOSP_TREE/external/efs-tools+ and build +efs-tools+
[source,bash]
----
$ mv Ecryptfs-Tools-for-Android ../AOSP_TREE/external/efs-tools
$ cd ../AOSP_TREE
$ make efs-tools
----
10 Build +ecryptfs+ inside the kernel and write it on the device

10.1 Do the following changes inside the +nexus7_kernel+ folder (created at step 2)

[source,bash]
----
$ export CROSS_COMPILE=/AOSP_TREE/prebuilts/gcc/linux-x86/arm/arm-linux-androideabi-4.7/bin/arm-linux-androideabi- 
$ export ARCH=arm
$ make tegra3_android_defconfig
----

At this point the +.config+ will be created. Add the following files at the end of the +.config+ file:
----
CONFIG_KEYS=y
CONFIG_CRYPTO=y
CONFIG_CRYPTO_ALGAPI=y
CONFIG_CRYPTO_BLKCIPHER=y
CONFIG_CRYPTO_HASH=y
CONFIG_CRYPTO_MANAGER=y
CONFIG_CRYPTO_MD5=y
CONFIG_CRYPTO_ECB=y
CONFIG_CRYPTO_CBC=y
CONFIG_CRYPTO_AES=y
CONFIG_ECRYPT_FS=y
----

And edit the +fs/ecryptfs/keystore.c+ file as follows: inside the +decrypt_pki_encrypted_session_key+ function, initialize the +payload_len+ variable with 0.

----
size_t payload_len = 0;
----

Afterwards:
----
$ make -j8
----
Output: +/nexus7_kernel/arch/arm/boot/zImage+

10.2 Copy this +zImage+ over the Nexus7 kernel

Tilapia:
[source,bash]
----
$ cp /nexus7_kernel/arch/arm/boot/zImage /AOSP_TREE/out/target/product/tilapia/kernel
$ cd /AOSP_TREE
$ make -j8
----
10.3 After the build has been finished successfully, rewrite the image on the device:
[source,bash]
----
$ adb reboot bootloader
$ cd $OUT
$ fastboot -w flashall
----
10.4 After the rebooting process has finished enter the device with adb shell and issue the following command:
[source,bash]
----
$ adb shell
$ cat proc/kalsyms | grep ecryptfs
$ exit
----
You should see output containing +ecryptfs_+.
	
10.5 Run the efs-tools tests in order to verify if everything works fine.
[source,bash]
----
$ cd /AOSP_TREE/external/efs-tools/test
$ ./testsuite.sh
$ ./vdc_tests.sh
----		
11 Add the UI patches for efs-tools

11.1 Go to the efs-tools folder inside the +/AOSP_TREE+ folder and get all the patches
[source,bash]
----
$ cd /AOSP_TREE/external/efs-tools/
$ git pull
$ croot
----
11.2 Apply the patches
[source,bash]
----
$ external/efs-tools/integration/apply_patches.sh
$ make -j8
----
11.3 Write the latest image on the device
[source,bash]
----
$ adb reboot bootloader
$ cd $OUT
$ fastboot -w flashall
----
12 In order to UPDATE the EFS-TOOLS tree

Go to the +/AOSP_TREE/external/efs-tools+ folder and run the following commands:
[source,bash]
----
$ git pull
$ grepo forall -c git reset --hard
$ grepo forall -c git clean -df
$ croot
$ external/efs-tools/integration/apply_patches.sh
----