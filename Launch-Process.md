This is what happens when `spinup` is asked to launch a new VM:

 1. Create the VM UUID based on the location of the current directory.
 2. If the VM already exists, check if its properties is the same as the one we've asked to create. If not, re-create it using the existing disk image. (Re)Launch the VM if necessary. Quit.
 3. Create the VM image based on the base image. Remove existing, if any, after a prompt.
 4. Create the config-drive image. Remove existing, if any, after a prompt.
 5. Have networks to be created if necessary.
 5. Create the VM (possibly store metadata in the XML).
 6. Wait until a DHCP lease appears for the VM mac address (received back from libvirt XML description of the created VM).
 7. Announce success.