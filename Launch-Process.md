This is what happens when `spinup` is asked to launch a new VM:

 1. Look through available VMs and see if there is one with metadata matching to current directory.
 2. If the VM already exists, check if it's properties are the same as the one we've been asked to create. If not, re-create it using the existing disk image. Relaunch the VM if necessary. Quit.
 3. Create the VM image based on the base image. Remove existing, if any, after a prompt.
 4. Create the config-drive image. Remove existing, if any, after a prompt.
 5. Create networks if necessary.
 6. Create the VM, storing metadata in its XML description.
 7. Wait until a DHCP lease appears for the VM mac address (received back from libvirt XML description of the created VM).
 8. Announce success.
