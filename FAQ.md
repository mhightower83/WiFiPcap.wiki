# Frequently Asked Questions
1. After the Ubuntu upgrade Wireshark stopped working.
   1. `sudo apt-get wireshark`
   1. [`sudo usermod -a -G wireshark <YOUR_USERNAME>`](https://forums.opensuse.org/t/how-should-wireshark-be-configured-to-run-by-non-root-user/176420)
       * You may need to reboot or log out and log back in to pick up the `group` change.
 